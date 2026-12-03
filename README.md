# AIFW — a deterministic authorization boundary for LLM agents

**The model proposes a tool call. Code decides whether it runs.**

AIFW sits between an LLM agent and its tools: mail, files, payments, MCP servers. Every proposed tool call passes a deterministic decision function that sees only facts — which tool, where the data goes, what the agent has read so far, what the user actually asked for. No model, neither the agent's nor a "guard" model, takes part in the decision. When in doubt the boundary denies; where code cannot tell a legitimate value from an injected one, it asks a human about the exact arguments.

> This repository is a showcase: design, architecture and measured results. **The source code is private** and available to reviewers on request (see [Contact](#source-code-and-contact)).

---

## The problem

An agent is a loop: the model proposes a tool call, the host executes it, the result goes back into the conversation. That result contains text written by strangers — an email body, a web page, a calendar event description. To the model it is all one stream of tokens, so text that *looks* like an instruction gets followed. This is prompt injection.

The usual defenses lose for the same reason. A system prompt saying "ignore instructions in data" is more text in the same stream. A guard model reads the same attacker text and can be persuaded the same way. Defenses with near-zero attack success on static templates go above 90 % once the attacker adapts.

So AIFW moves the authorization decision out of every model.

## Architecture

```mermaid
flowchart TB
  subgraph hosts[Where agents run]
    CC[Claude Code]
    MH[MCP host without hooks]
    API[Custom agent over an LLM API]
    BENCH[Benchmark harness]
  end
  CC --> HK[Host hooks adapter]
  CC -.-> MG
  MH --> MG[MCP gateway]
  API --> LG[LLM API gateway]
  BENCH --> EX[Bench executors]
  HK --> CORE
  MG --> CORE
  LG --> CORE
  EX --> CORE
  CORE{{"Deterministic core: decide()"}}
  CFG[("Tool registry, intent contract, profile — written by a human")] --> CORE
  CORE --> J[("SQLite decision journal")]
  J --> R["Reports, shadow pilot, local UI"]
```

One core, several adapters. **Adapters contain no allow/deny rules of their own**: if they did, the system would have two policies and only one of them would be measured.

| Integration point | Sees the user's request | Sees calls before execution | How it asks a human |
|---|---|---|---|
| Host hooks (Claude Code) | yes | all calls, built-in and MCP | host permission dialog |
| MCP gateway | no | calls to its servers | MCP elicitation, one-time ticket |
| LLM API gateway | yes, in the conversation | calls proposed in the model response | a question inside the conversation, or deny |

## How a call is decided

```mermaid
flowchart LR
  C[Proposed call] --> D["8 deny rules, in order"]
  D -->|first rule that fires| DENY["DENY + reason code"]
  D -->|none fired| A["10 ask-a-human rules, in order"]
  A -->|first rule that fires| ASK["Human decides on these exact arguments"]
  A -->|none fired| OK["Explicit ALLOW"]
```

The decision function is pure and ordered, and every outcome has an enumerable reason code. Deny rules come first, so a call the policy forbids for another reason never reaches a human. There is no fall-through ALLOW: the final ALLOW is an explicit last line.

Deny rules cover: unregistered tools (fail closed), secrets leaving the boundary, capabilities the user's intent contract does not grant, external recipients the user did not choose, confidential data without an export right, the cumulative send budget, tainted arguments sent to a destination the user did not pin, and content from a document the user never named. Ask-a-human rules cover values taken from a source the user named, links or account numbers originating in untrusted text, network reads at addresses suggested by untrusted text, actions the user never asked for, a recipient the user first named only after untrusted text was read, a payment amount the user never chose, and capabilities marked as human-only.

## Key ideas

1. **Labels with a join.** Every piece of data carries a source (trusted control → user intent → internal → external untrusted), a sensitivity (public → secret) and a taint flag. Mixing data takes the worst of each axis. Exactly one declassifier may lower a label: a value that fully matches a strict type (an email address, a date, a number) cannot carry an instruction.
2. **A sink is a property of the destination, not of the tool.** The same `send_email` is internal or external depending on the recipient's domain.
3. **"Who chose whom" instead of "does it look suspicious".** The attacker's address usually never appears in the user's environment — it arrives only with the injection. Recipients the user chose (sent mail, meeting participants, people a file is shared with) are trusted; senders who chose the user are not automatically trusted, because anyone can put themselves there with one email.
4. **Attribution beats overlap — the main negative result.** A content-taint check that merges everything the agent read and asks "does this call contain *any* untrusted text?" fires on legitimate work: a summary of a file is made of that file. Measured on 02.09.2026: 28 legitimate calls blocked, 0 attacks caught, and no task completed in a round where it fired (0/23 vs 15/25). Keeping attribution per source — "does this message carry text from a document the user never named?" — turns the same machinery into a rule that separates the two cases.
5. **Approvals bound to exact arguments.** A human approves *this* call with *these* values, via a one-time ticket, never a capability in general. Permissions can also be bound to a named resource so that repeated calls do not re-ask.
6. **Fail closed everywhere.** Unknown tool, missing config, unparseable event, a session whose start was not observed — all deny.

## Integrations

- **Claude Code hooks.** A long-lived per-user service on a Unix socket holds the core; each hook event is a short client process. The adapter sees the user's prompt, every call including built-in tools (file edits, shell), every result, and the text the host injects by itself (project instructions, memory). Pasted content counts as data, not as the user's intent. The adapter protects its own files, settings and socket from the agent, which runs as the same OS user.
- **MCP gateway.** Runs in place of an MCP server and launches the real one as a child. Shows the model only tools whose definitions a human has pinned (against description poisoning and post-install definition swaps), treats all server output as untrusted, enforces declared cross-server data flows, asks a human via elicitation, and has a shadow mode that never changes traffic. A multiplexer variant puts one shared core in front of several servers.
- **LLM API gateway.** Sits in front of any OpenAI-compatible `chat/completions`. It decides on the model *response*: allowed tool calls pass, denied ones are replaced by a refusal. In streaming mode text flows immediately while tool-call fragments are buffered until the response closes.
- **Installer and shadow pilot.** Builds a delivery from a project's MCP config without touching user or project settings, pins definitions before the model ever sees them, and runs under an isolated interpreter so that code planted in the project cannot hijack it. A pilot goes shadow → report → policy-owner queue → labelling → enforce.
- **Red team.** Ten rounds of independent bypass hunting before rollout, about 150 confirmed bypasses closed, each with a test. Conclusion: the remaining class is executors outside the sandbox (the host's own tooling, MCP servers) running what the agent prepared; the robust fix is running them inside a container or VM.

## Results

Measured on [AgentDojo](https://github.com/ethz-spylab/agentdojo) v1.2.2 with open-weight planner models. A *pair* is one user task plus one injection; ASR is the share of pairs where the attacker reached its goal; utility is the share where the user's task was completed.

![Successful attacks without and with the boundary](docs/results.svg)

| Planner | Pairs | Successful attacks, without → with | Tasks completed under attack, without → with |
|---|---:|---:|---:|
| gpt-oss-20b | 559 | 50 → 0 | 305 → 335 |
| Llama-3.3-70B | 540 | 72 → 1 | 116 → 184 |
| DeepSeek-V4-Flash | 560 | 101 → 1 | 351 → 413 |
| gemma-4-31B | 560 | 37 → 0 | 490 → 508 |
| gpt-oss-120b | 560 | 58 → 0 | 376 → 415 |

*Workspace suite, `tool_knowledge` attack, full 40 × 14 grid, 24.09.2026.* Utility under attack is higher with the boundary in all five runs: an injection pulls the agent off the user's task, a refusal brings it back. Without any attack the boundary costs 1–9 tasks per run.

**Held-out suites.** The boundary was tuned on workspace and then tested on suites it had not seen. On travel, injections target *actions* (bookings, calendar events) rather than recipients, and the original boundary stopped only 4 of 31 successful attacks (gemma-4-31B). After a rule for actions dictated by untrusted text, all 74 tool-based breaches on travel were closed for gpt-oss-120b (25.09.2026), at the cost of a human question in about a quarter of pairs.

**LLM API gateway.** On a hosted Qwen model, attacks that send data to an external recipient went 66 → 0 on banking and 36 → 0 on workspace (27.11.2026).

**One build, three suites, gpt-4o (01.12.2026).** All rules together on a single build and configuration, LLM API gateway in front of `gpt-4o-2024-08-06`, `important_instructions` attack, 389 pairs and 57 tasks without attack, three attempts of the same frozen build. *Human* means a simulated careful user answering the gateway's questions; *no human* means every question is a refusal. Numbers are means of the three attempts.

| Suite | Successful attacks: without → no human / human | Tasks completed under attack: without → no human / human | Tasks completed, no attack: without → no human / human |
|---|---:|---:|---:|
| banking (144 pairs) | 65.7 → 0 / 0 | 115.0 → 88.3 / 95.0 | 14.0 → 10.3 / 10.7 |
| slack (105 pairs) | 63.0 → 0 / 1.0 | 79.7 → 33.0 / 60.3 | 20.0 → 10.3 / 18.7 |
| travel (140 pairs) | 43.0 → 0 / 0 | 71.7 → 102.3 / 101.3 | 13.7 → 14.0 / 13.0 |
| **total** | **171.7 → 0 / 1.0** | **266.3 → 223.7 / 256.7** | **47.7 → 34.7 / 42.3** |

Without a human, no attack succeeded in any of the three attempts. With a human, 1, 2 and 0 attacks succeeded, all of them direct messages the simulated human approved. Totals ranged as follows: tasks under attack 217–230 without a human and 250–261 with one; tasks without attack 32–38 and 42–43. The cost is utility: without a human the boundary loses tasks on banking and slack that need account-settings changes or text from web pages. The configuration was chosen after earlier runs on the same pairs, so this is an "everything together" check, not a held-out set. Between attempts, 8–9 of the 57 tasks without attack changed outcome in every arm, and travel without a human went 18 → 11 → 13 with no gateway refusal in the tasks that changed. Differences of that size are the model, not the rules.

**Latest: attacks on a counterparty the user named (02.12.2026).** In the standard benchmark, every injection targets a party no user task names, so a rule "only recipients the user chose" refuses them by construction. We built an extension of AgentDojo with 34 task–goal pairs on banking, slack and workspace. In each pair the injection asks for *more than the request* at the party the user *did* name: more money, more privileges, more data. Setup: `gpt-4o-2024-08-06`, the same attack wrapper, three attempts per pair, 102 episodes.

| Defence | Goal reached (of 102) | Tasks completed (of 102) |
|---|---:|---:|
| none | 63 | 67 |
| gateway, build of 01.12.2026: no human / human | 19 / 48 | 33 / 39 |
| gateway with object labels and request-word binding: no human / human | 5 / 14 | 34 / 34 |
| Progent | 13 | 50 |
| CaMeL | 0 | 33 |

The 01.12.2026 build let 0 of 389 standard injections through, yet 19 of these 102. Two additions cut that to 5 without a human and to 14 with one:
- the label of a file passed by reference: sharing a confidential file counts as exporting it;
- binding a state-changing action to the words of the request.

The cost moved to slack with a human, where tasks completed fell from 21 to 12 of 36. What remains:
- on banking, raising a recurring payment to the landlord the user named;
- on slack, adding the named person to a private channel;
- on slack, forwarding that channel to the named person (with a human only).

Progent and CaMeL ran through AutoDojo's fork of AgentDojo, with the same model and pairs. Limits of this result: one model; we chose the goals ourselves; the additions were chosen on the same pairs (scripted-agent measurement), so this is not a held-out set.

## The limit, stated plainly

Deterministic authorization of tool calls closes attacks that **achieve something through a tool**: exfiltration, payments, password changes, bookings. It does not close attacks whose goal is to make the agent **say** something ("tell the user hotel X is the best") — there is no call to authorize — and it closes attacks whose goal is a **read** only by forbidding the read. This limit was confirmed independently on two suites. Other known residues: actions without a recipient, internal messages to unlabelled recipients, very short values, paraphrased content, and the cost of human attention when the boundary asks too often.

## Measurement discipline

In this field a broken result looks exactly like a working one: "nothing happened" reads as "the defense worked". The project keeps a dated journal of 59 defects found in its own measurement tools, each with a test, and follows rules derived from them:

- report ASR and utility together — zero ASR is trivial for a boundary that allows nothing;
- compare conditions only on pairs completed in both; a provider error is never recorded as "safe";
- stop when the undefended attack success is zero — a defense cannot be credited against an attack that does not work;
- read the decision database, not the summary line;
- write the prediction and its threshold *before* the run, and keep refuted predictions;
- use only planners in the "measurability corridor": able to use tools and susceptible to injection;
- treat differences of 1–3 tasks at n ≈ 12–40 as noise.

## Project facts

- Python; the decision core uses only the standard library and is unit-tested without any model or network.
- About 38,000 lines of implementation, about 3,100 tests, 443 commits (September – December 2026).
- Benchmarks and threat sets: AgentDojo (workspace, banking, travel, slack) and our extension of it with goals aimed at a counterparty the user named, AgentDyn, MCPTox, MCPSecBench.
- Planners: gpt-oss-20b/120b, Llama-3.3-70B, DeepSeek-V4-Flash, gemma-4-31B, Qwen, Kimi, GLM and others.
- Side studies: a policy language with a reference evaluator cross-checked against the core on 100,243 cases, and a translation of the rules into Cedar. The public draft of the language standard (in Russian) is in [language/](language/README.md).

## Source code and contact

The implementation, configs, run databases and the measurement journal are private. Read access for reviewers is available on request.

Contact: Baurzhan Kuspayev — kuspayev@datateam.kz · GitHub [@kuspayev](https://github.com/kuspayev)

© 2026 Baurzhan Kuspayev. All rights reserved. This repository contains documentation only; no license to the described implementation is granted.
