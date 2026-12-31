# Stride: plan for the new first release

31 December 2026. Status: proposal, nothing built yet.

## 1. The short version

**What to build.** Stride becomes the tool that proves AI-written code does what its spec says. Every requirement gets a permanent ID. Every ID links to tests that ran and to a human approval. A gate in CI blocks the merge when a link is missing, failing or out of date.

**Why this.** Planning documents are now a crowded, free category: Spec Kit, OpenSpec, BMAD and Superpowers all do it well. What is still weak is what happens after planning:

- Specs go stale. In 257 OpenSpec repositories, about 70% of the scenario and test contradictions that were followed over time never had the scenario updated [R1].
- The agent marks its own homework. A study of one gated workflow noted that almost every control was an instruction carried out by the same model it was meant to constrain [R2].

**Stride has no AI of its own.** It works inside the coding agent people already use. The agent thinks and writes; skills tell it how; the `stride` command line checks the result.

**The core idea: specs and code are integrated, and source files stay untouched.** Every requirement is tied to the lines that carry it out, through test names, test runs and Git history. When the agent opens code, its requirement arrives with it. When the agent opens a requirement, its code arrives with it. That removes most of the searching.

**The principle.** *Done is computed, never claimed.* An agent can write specs, code and tests. It cannot tick a box that makes something count as finished.

**What happens to today's Stride.** It is replaced outright, as you asked. No migration path. Section 3 shows why: today it reports a sprint as complete when the repository contains no code.

**Order of work.** Clean slate, trace kernel, specs integrated with code, merge gate, skills, brownfield adoption and benchmark, controlled profile, launch. Each phase has an exit test, and the launch depends on benchmark results.

**Three decisions I need from you** are in section 12: the version number, the first compliance profile and the benchmark budget.

## 2. How far to trust this research

- **I could not read full video transcripts.** YouTube, ai.engineer and arXiv were all blocked by this session's network. For talks and papers I worked from search excerpts and third-party write-ups. Treat the talk points as leads and check the wording before quoting anyone publicly.
- **I did read competitor material directly**: the README files of Spec Kit, OpenSpec, Superpowers, BMAD, Beads and Agent OS; Spec Kit's command files, changelog and extension catalogue; and the Agent Skills specification.
- **I ran the current Stride** and reproduced the problems in section 3.
- Vendor benchmarks are marked as such. No independent study I found settles whether spec-driven development works.

## 3. Where Stride is today

| Finding | Evidence |
|---|---|
| **Status can be false.** Four files in a folder make a sprint `COMPLETED`, even when they are empty. | Reproduced. With one ticked task and no code in the repository, `stride list` showed COMPLETED, 1/1 tasks. The cause is `_determine_status` in `stride/core/sprint_manager.py`, which only checks that files exist. |
| **Commands disagree.** `stride list` showed that sprint; `stride metrics` said "No sprint data found". | Reproduced. There are two separate parsers, `sprint_manager.py` and `sprint_parser.py`. |
| **Quality gates are a prompt.** `/stride:validate` asks the agent to run checks and report. The `stride validate` command checks only document headings. | `stride/core/validator.py`, `agent_commands/validate.md` |
| **No tests exist**, although `pyproject.toml` and `CLAUDE.md` describe a test suite. | There is no `tests/` folder. |
| **Heavy instructions.** 12 agent commands total 11,045 words, plus a 3,518-word agent guide. | Word count of the templates |
| **An account system with no purpose.** 812 lines of Supabase login code, and two extra dependencies, for a local tool. | `stride/core/auth.py` |
| **A custom converter for 20 agents and 9 formats**, now that most major tools read one shared skill format. | `template_converter.py`, `agent_registry.py` |

**Worth keeping:** the name, the domain, the idea that files in git are the record, and the word "stride" for a small finished slice of work. Everything else is easier to rewrite than repair.

## 4. What the research says

### 4.1 Evidence on spec-driven development

| Finding | Source and strength | What it means for Stride |
|---|---|---|
| Later test edits contradicted the scenario in 10.1% of 2,258 pairs. Code contradicted it in 7.7% of 981 re-run scenarios. Manual checks confirmed only 61% and 53% of those flags. | [R1], paper, via summaries | Treat a linked test edited without its requirement as a warning sign. Expect false alarms, so make resolving one quick. |
| Practitioners report more reliable agents but higher planning and review cost. Implementation detail helps agents but makes specs go stale faster. | [R3], 21 interviews and 266 repositories | Specs hold behaviour only. Implementation notes live with the change and are archived with it. |
| Spec artifacts did not reduce defects across 88,052 pull requests. | [R4], peer reviewed. Most "artifacts" were ticket links, not output from these tools. | A document alone buys nothing. Do not claim that it does. |
| With no spec, 36 of 50 tickets merged. With frameworks, 40 to 42. Defects per merged ticket were 0.86 against 0.46. Small tickets gained little. | [R5], vendor test, noise of ±10 points | Encouraging, not proof. Small changes must skip the ceremony. |
| On one CRM brief run three times, OpenSpec met 11 of 26 checks, Spec Kit 10 and Superpowers 7. | [R6], vendor test, no plain-agent baseline | There is plenty of room to be better, and a public benchmark is itself a gap. |
| Curated skills raised pass rates by 16.2 points on average. Self-generated skills gave no benefit. | [R7], SkillsBench | Write few skills, by hand, and test them. Do not auto-generate them. |
| Agents follow instructions in context files, but repository overviews do not help. | [R8] | Keep the `AGENTS.md` entry to a few lines. |
| A code graph used about 36k tokens against 268k for grep, with equal accuracy (28 of 29). Grep still won 5 questions. | [R9], self-reported by the tool's author | Graphs help with structural questions. They do not replace search. |

### 4.2 Talks

All from the AI Engineer channel unless noted, and all through excerpts or notes.

| Talk | Point | What Stride takes from it |
|---|---|---|
| Sean Grove, *The New Code* (2025) [T1] | The spec is the durable artifact. Specs should be testable, and conflicts between them should block publication the way a type error does. | Requirements with IDs, linked tests and a spec check |
| Rajath Kotyal, *Specs have bugs too* (2026) [T2] | Check the spec before handing it over. Translate a requirement several times; if the versions disagree logically, it is ambiguous. | An ambiguity check in `stride-specify`. Solver support comes later. |
| Dex Horthy, *No Vibes Allowed*, then his later corrections [T3] | Keep context small and work in vertical slices. He later withdrew the advice not to read the code: reading the plan is not enough. | Slices, short skills, and evidence that sits beside the diff instead of replacing it |
| Dex Horthy, *A software factory needs pressure in both directions* (2026) [T4] | Starting work needs matching pressure from tests, CI and review. Plan, but do not over-plan. Use deterministic tools against slop. | The gate is the product; the skills feed it |
| Barry Zhang and Mahesh Murag, *Don't Build Agents, Build Skills Instead* (2025) [T5] | Package expertise as folders of instructions and scripts. | Agent Skills as the only instruction format |
| Nikolay Petrov, *Your SKILL.md is 70% of Things the Model Already Knows* (2026) [T6] | Test each instruction with and without the skill. | Skill tests in CI; cut lines that change nothing |
| Philipp Schmid, *I deleted 90% of my harness*; Lydia Hallie, *Rethinking Claude Code Best Practices* (2026) [T7] | Scaffolding built for older models can hold newer ones back. | Put lasting value in checks, not in prompts |
| Stephen Chin and Cassandra Chin, *Give the PR writer an evidence packet* (2026) [T8] | A small connected record beats a larger context dump. | `stride pack` builds a one-page evidence summary for each PR |
| Kollegger and Zaim, *Context Graphs* (2026) [T9] | Logs say what happened. A context graph also keeps why, and who had authority. | Decisions, approvals and waivers are part of the graph |
| Chetas Joshi, *Who reviews the bots?* (2026) [T10] | Scripts check facts, a model handles judgement, humans keep sensitive changes. | The same split in the gate |
| Matt Pocock, on *The Pragmatic Engineer* and elsewhere [T11] | Regenerating code from a persistent spec made his code worse. Interview first and keep the codebase clean. | Stride never regenerates code from specs, and it starts with an interview |

### 4.3 Regulation

Stride can produce evidence for these. It cannot make anyone compliant, and the copy must never suggest it does.

| Regime | What matters here | Confidence |
|---|---|---|
| SOC 2, change management (CC8.1) | Who approved the change, what tested it, whether policy was followed | Secondary sources [G1] |
| IEC 62304, medical device software | Agent output goes through the same requirement, test and review chain as human code | Secondary source [G2] |
| EU Cyber Resilience Act | Vulnerability reporting has applied since 11 September 2026. Most other duties apply from December 2027, including technical documentation with a software bill of materials. | European Commission for reporting; secondary for the rest [G3] |
| NIST SSDF, FDA software assurance, ISO 42001 | Relevant, but not researched here | Read the source texts before building a profile |

## 5. Competitors

| Tool (version checked) | Strengths | Weaknesses | Take or avoid |
|---|---|---|---|
| **Spec Kit** 1.5.1 | GitHub's backing. Full flow, now with a `converge` step that compares code to spec. 219 community extensions. | Its core commands total 18,000 words. `converge` is the model's judgement, not a computed result. Trace and drift checks are scattered across many separate extensions. | Take converge's gap types: missing, partial, contradicts, unrequested |
| **OpenSpec** 2.5.0 | Light, good on existing code, keeps living specs plus a delta per change. | No fixed gates by design. Requirements lack stable IDs, according to artgraph's notes. This is where spec decay was measured. | Take the living spec and delta model |
| **BMAD** v7 (npm 7.3.0) | Broadest coverage. Sizes the process to the work. Its optional test module covers traceability and release gates, and BMad Loop is a deterministic runner. | Large surface: many agents and modules. Highest cost in the [R6] test. | Take process sizing; avoid personas |
| **Superpowers** | Skills trigger by themselves. Strong test-first habit and subagent work. | Plans are used up, with no living spec [C1]. Discipline lives in prompts. | Take automatic triggering; work alongside it |
| **Kiro** | Polished. Structured requirements that generate property-based tests. | Tied to its own product; paid tiers. | Take the property test idea later |
| **Tessl** | Skill registry with evaluations. | Reported to have paused its spec framework [C2]. | A distribution channel, not a rival |
| **Beads** 1.5.1 | Dependency graph of tasks; "what is ready next" works well across agents. | Tracks tasks, not requirements or proof. Runs on its own database. | Take the "ready" idea |
| **artgraph** 0.4.0 | **Closest to this plan.** Deterministic graph of requirements, docs, code and tests, with a CI gate and skills. | Early: 15 stars at the time read. Only TypeScript is documented. No approvals or recorded waivers, and pass/fail results are not mentioned. | Validates the idea and removes any claim to be first |

**The honest position.** Traceability alone is not a moat: artgraph has it, and dozens of Spec Kit extensions touch trace, drift or evidence. I did not find one tool that combines all six of these by default:

1. requirements with permanent IDs that outlive the change
2. links proven by test runs, not only by tags
3. approvals tied to the exact text that was approved
4. a gate that runs where the agent cannot edit the result
5. light handling for small changes
6. those same links delivered to the agent as it works, so it searches less

That combination is the product. It should be tested against these tools, not just asserted.

## 6. Who it is for

**First users:** teams of 3 to 50 already using coding agents, on existing codebases, who must answer "who approved this and what tested it?" for a SOC 2 auditor or an enterprise customer.

**Next:** medical, automotive and financial software teams. They need it more, but buy slowly and need a validated tool. Reach them once the evidence format is stable.

**Not for:** prototypes. The docs should say so.

**Tagline to test:** *Stride. Your agent says it's done. Stride checks.*

## 7. The product

### 7.1 Files

```text
stride.toml                      settings: test reports, path risk rules, profile
specs/product.md                 goals, users, what is out of scope
specs/auth.md                    living spec, one file per capability
.stride/changes/add-login/       one folder per change in progress
    change.md                    why, risk level, spec delta, slices
    review.md                    findings from the fresh-context review
.stride/adopt/                   notes from mapping existing code
.stride/local/                   current step and link index on this machine, not committed
.stride/decisions/D-0007.md      a choice, its reason, what it affects
.stride/waivers/W-0003.md        an exception, its owner and expiry date
.stride/archive/                 finished changes
```

A living spec:

```markdown
# Auth

## AUTH-003 Lock after repeated failures
After 5 failed logins within 10 minutes, the account MUST be locked for 15 minutes.

- Example: 5th failure at 09:09 after the first at 09:00 → locked until 09:24
- Example: 5th failure at 09:11 → not locked
```

Rules: behaviour only, one obligation per ID, at least one example, and IDs are never reused.

### 7.2 Specs integrated with code

Nothing is written into source files, and there is no separate map file to maintain. The links come from three things a project already has.

| Source | How it ties spec to code | Works for |
|---|---|---|
| **Test names** | `[AUTH-003] 5th failure at 9 min locks`. Each example in the spec has a test with its ID. | Any language |
| **Git history** | Each commit made in a slice ends with `Stride: AUTH-003`. Git already knows which commit wrote each line, so every line leads to its requirement. | Any language |
| **Test runs** | Coverage shows which functions the AUTH-003 tests really ran. | Python and TypeScript first |

Git history says who wrote the line and why. Test runs say whether it is really used for that. Agreement between the two is a strong link; disagreement is shown to the reviewer.

```mermaid
flowchart LR
  Requirement -->|example becomes| Test
  Test -->|runs| Function
  Commit -->|names| Requirement
  Commit -->|wrote lines of| Function
  Function -->|calls| Function
  Change -->|adds or edits| Requirement
  Approval -->|covers exact text of| Change
  Decision -->|explains| Requirement
  Waiver -->|excuses| Requirement
```

**How the agent meets both at once**

- **Opening code:** a hook runs `stride context src/auth/lock.ts` and hands the agent the requirement and examples behind those lines.
- **Opening a requirement:** `stride context AUTH-003` returns its functions with file and line, their callers, tests, past decisions, and other requirements sharing the code.
- **Changing one side:** the gate blocks until requirement, test and code agree again (rules 3 and 4).

**What this does to searching.** "Lock after 3 failures instead of 5" starts from the short list of requirement titles (`stride index`), leads to AUTH-003, and from there to `recordFailure()` and its tests. No search words to guess. If the links have no answer, the agent searches as usual, and the commit it then makes creates the missing link.

**Tested on a small repository.** With `git blame -w -M -C`, the ID stayed attached to a function's lines after a file rename, a move into another file, and a re-indent. Plain `git blame` lost it after the move, so those options are required.

**Known weak points, and the answer to each**

| Problem | Answer |
|---|---|
| A later clean-up commit rewrites the lines and has no ID | Before the commit, Stride reads which requirements the old lines belonged to and carries those IDs forward. |
| A squash merge puts several IDs on one commit | The links become broader. Test runs narrow them again. `stride doctor` recommends merge commits or rebase, and checks that squash messages keep the `Stride:` lines. |
| CI often fetches only recent history | The Stride action fetches full history. |
| Helpers such as `findUser()` serve many requirements | Marked *shared* and listed last, so specific code comes first. This ranking needs early testing. |
| Old code has no `Stride:` commits | Baseline tests link it by running it. In languages without per-test coverage, the link stops at the test. |
| An agent writes the wrong ID | The test run does not reach that code, and the reviewer sees the disagreement. |

**Where links are kept.** Stride rebuilds them from Git and the last test run and caches them in `.stride/local/`. Nothing is committed, so nothing goes stale in the repository or causes merge conflicts.

**Each link records how it is known.** This matters because an agent can put an ID on any test.

| Level | Meaning | Example |
|---|---|---|
| Declared | Someone wrote it down | A test named `[AUTH-003] locks after five failures` |
| Observed | A tool measured it | The test passed in CI and reached `recordFailure()` |
| Attested | An identified person confirmed it | A code owner approved this exact version |

**Code with no requirement is visible.** `stride unlinked` lists it. In a brownfield project that is nearly everything at first, and it shrinks with each area. It is a guide, never a target the gate enforces.

**Questions Stride answers**

| Command | Answer |
|---|---|
| `stride index` | All requirements, one line each |
| `stride context AUTH-003` | Everything needed to work on it |
| `stride context src/auth/login.ts` | Which requirements this file serves |
| `stride impact --diff` | Which requirements the current changes could break |
| `stride trace AUTH-003` | Its proof: tests, results, approvals |
| `stride unlinked` | Code that no requirement explains |
| `stride gaps` | Requirements with no passing test |

**Limits, stated plainly**

- Some searching remains: new features have no code yet, and unlinked areas need a first read.
- Agents without hooks do not get the requirement automatically. Their skill tells them to run `stride context` first.
- Whether a hook can add context at the moment a file is opened differs by agent and must be tested for each.
- Whether this beats plain search is unproven. Section 11 tests it directly.

**Not planned:** IDs or comments in source files, a committed map file, a graph database, embeddings or AI-written links.

### 7.3 The gate

`stride check` gives the same answer for the same inputs, uses no model, and runs locally or in CI.

| # | Rule | Result |
|---|---|---|
| 1 | A requirement in an accepted spec has no linked test | Block |
| 2 | A linked test failed, was skipped or did not run | Block |
| 3 | A requirement changed but its tests did not | Block until the test changes or a person reaffirms it |
| 4 | A linked test changed but its requirement did not | Same. This is the decay pattern measured in [R1]. |
| 5 | A test names an ID that does not exist | Block |
| 6 | The spec changed after it was approved | Approval is void |
| 7 | A waiver has expired or has no owner | Block |
| 8 | The PR edits gate settings, CI files or deletes linked tests | Needs a code owner |
| 9 | Changed code belongs to no requirement | Warn |
| 10 | A new test also passes on the old code | Warn; block at the controlled level |

**Why an agent cannot simply approve itself.** Anything run on the agent's machine is advisory. The result that counts comes from CI, using the gate settings from the target branch and not from the PR. Approval comes from the hosting platform's review by a named person, tied to a hash of the spec text. This needs branch protection turned on, and `stride doctor` checks that it is.

**What the gate cannot do.** It cannot tell that a test is meaningful, only that it ran, reached code and failed before the change. A human still reads the examples and the code. The docs should say this plainly.

### 7.4 Process sized to risk

| Level | When | What is needed |
|---|---|---|
| **Patch** | Typo, dependency bump, small fix | No change file. Gate only. |
| **Standard** | New or changed behaviour | Spec delta, one approval, slices |
| **Controlled** | Paths you mark, such as `auth/` or `billing/` | Also a recorded decision, independent review, rule 10, and a retained evidence pack |

Path rules set the minimum level. An agent may raise it but never lower it.

### 7.5 The lifecycle, step by step

The interactive version, with the exact files each step writes, is the [Stride project flow](https://claude.ai/artifact/Xjsh8LujXyvZXGH87vLjNN) page.

| Step | Skill | Colour | Writes | Finished when |
|---|---|---|---|---|
| Set up | `stride-setup` | Grey | `stride.toml`, skills, hooks, CI gate | The gate can read test results |
| Interview (greenfield) | `stride-discover` | Yellow | `specs/product.md`, decisions | Nothing is guessed; unknowns are listed |
| Scaffold (greenfield) | `stride-scaffold` | Amber | Minimal app, one test | The gate is live before any feature |
| Map one area (brownfield) | `stride-map` | Orange | `.stride/adopt/` | Behaviour and doubts are listed |
| Record today (brownfield) | `stride-baseline` | Rust | Inferred specs, tests | Tests pin current behaviour; no source changed |
| Confirm (brownfield) | `stride-brief` | White: you | Accepted specs | You answered for each one |
| Size the change | `stride-triage` | Rose | `change.md` | Level set; path rules give the minimum |
| Specify | `stride-specify` | Pink | Spec delta, decisions | Every requirement has an ID and example |
| Slice | `stride-slice` | Violet | Slices in `change.md` | Each slice can be tested alone |
| Approve the plan | `stride-brief` | White: you | Nothing; draft PR review | A named person approved this text |
| Build a slice | `stride-build` | Blue | Tests, code | New tests failed first and now pass |
| Review | `stride-review` | Sky | `review.md` | Every finding fixed or answered |
| Ship | `stride-ship` | Teal | Living spec, archive | Folded text matches the approved text |
| The gate | `stride-prove` | Green | Nothing; runs in CI | All rules pass |
| Read and merge | none, on purpose | White: you | Merge | You read the code too |
| Learn from use | `stride-fix` | Lime | New change, failing test | The bug is reproduced |

**How specs and code meet at each step**

| Step | What the agent is given | What gets linked |
|---|---|---|
| Set up | Nothing | Nothing yet; Stride lists the functions it can see |
| Interview | Nothing | Goals and decisions |
| Scaffold | Decisions | The first functions, as foundation |
| Map one area | Functions in that area and who calls them. The one step where broad reading is expected. | Behaviour found, open doubts |
| Record today | One function at a time | Inferred requirements, linked by test runs |
| Confirm | Each requirement beside its code | Your acceptance |
| Size the change | Requirement titles, then the code behind the closest ones | The paths at risk |
| Specify | Neighbouring requirements, so clashes show early | New requirements, with the code they are expected to touch |
| Slice | Shared code, to see where slices would collide | Order of work |
| Approve the plan | Existing requirements that share code with this change | Your approval |
| Build a slice | `stride context`: exact functions, callers and tests | New lines, through the commit's `Stride:` line, confirmed when the tests pass |
| Review | From requirement to code, then back from changed code to requirement | Code that no requirement explains |
| Ship | The links from this branch | Nothing new; the living spec is updated |
| The gate | Links rebuilt in CI from Git and the test run | The result |
| Learn from use | From the symptom to its requirement, then to the function | The missing example |

Three details that follow from how Git hosts work:

- **The spec folds before the gate, not after the merge.** CI has to check the final state of the branch, so `stride fold` runs on the branch first.
- **One pull request, two looks.** It opens as a draft holding only the change folder, for plan approval. Code is added to the same pull request afterwards.
- **Working alone is weaker.** You cannot approve your own pull request, and an agent using your login looks like you. Stride records a solo approval as declared, not attested, and the evidence page says so.

This replaces "sprints". A sprint is a period of time; what Stride tracks is a change.

### 7.6 Working inside coding agents

**What changed in the market.** Most agents now read the same skill format, and about 57 of them read one shared folder, `.agents/skills/` [A1]. The old converter for 20 agents and 9 formats is no longer needed. Two folders cover most users: `.agents/skills/` and, for Claude Code, `.claude/skills/`.

**Four layers keep the agent on the process.** Only the last is a guarantee.

| Layer | What it does | Limit |
|---|---|---|
| Skills | One per step, loaded only when needed | The agent can ignore them |
| CLI | `stride next` names the step and skill. `stride done` refuses to close a step and lists what is missing. | The agent can skip the command |
| Hooks | At start, load the current step. When a file is opened, hand over its requirement. Before an edit, `stride guard` refuses files outside the step. Before stopping, `stride check --fast` sends missing proof back to the agent. | Can be turned off on the machine |
| CI gate | Decides whether the change can merge | Needs branch protection |

**Support levels**

| Level | Agents |
|---|---|
| Skills and hooks, wiring confirmed in Spec Kit's source [A2] | Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, OpenCode, Devin (formerly Windsurf), Qwen Code, Mistral Vibe, Tabnine |
| Skills, with hooks reported in docs but still to be tested [A3] | Factory Droid, Kiro, Cline, Antigravity |
| Skills only, shared folder | Amp, Augment, Crush, Goose, Junie, Kilo Code, Kimi Code, OpenHands, Pi, Qoder, Roo Code, Rovo Dev, Warp, Zed and others |
| Skills only, own folder | CodeBuddy, Continue, IBM Bob, Lingma, Trae and others |
| No integration needed | Any agent that can run a command: `stride next` prints the same instructions |

"Confirmed" means another tool ships that wiring. Stride still has to test each one, including whether a stop hook really makes the agent continue. Test order follows use: Stack Overflow's 2026 survey has Claude Code at 65.5%, Copilot 58.7%, Codex 29.5%, Cursor 25.5% and Antigravity 16% [A4].

**`stride init` writes per agent:** the skills folder, a marked block in `AGENTS.md`, and the hook file where supported. Existing content is kept. Claude Code reads `AGENTS.md` only when there is no `CLAUDE.md` [A5], so where one exists Stride adds an `@AGENTS.md` line to it.

**Skill rules**

- **14 skills, under 350 words each, under 5,000 in total**, against 11,045 today. This is more than the five first proposed, because each step now has its own specialist. The cost is about 1,400 tokens of names and descriptions at startup, and a greater chance of the wrong one triggering. `stride next` naming the exact skill is the answer to that.
- **Logic goes in the CLI.** Skills call `stride ... --json` and do not describe rules in prose.
- **Every skill is tested with and without itself.** If a line changes nothing, delete it. If two skills are always used together, merge them.
- **Colours** appear in the terminal, the HTML evidence page and the docs. Agent chat windows may show plain text, so the step name always appears too.

### 7.7 Existing codebases

A brownfield project starts with every function known and none explained. Each adopted area links more code to requirements, and the agent searches less there from then on.

`stride-map` and `stride-baseline` draft requirements from existing tests and code, marked `inferred`. Inferred requirements never block. A person promotes them one at a time. The gate therefore applies only to accepted specs and new changes, so a large old repository can start on day one without hundreds of failures.

### 7.8 Evidence pack and profiles

`stride pack` produces one readable page plus JSON per change: what was asked, who approved it, which tests ran, the open waivers and the commit. In CI it can be signed with the platform's build attestation.

A **profile** is a file mapping an outside control to graph queries, for example "CC8.1: every merged change has an approval by someone other than its author". Ship one profile at launch and let domain experts review more.

## 8. Technical choices

| Choice | Recommendation | Reason |
|---|---|---|
| Language | **Rust** for the core and the CLI (decided) | One self-contained binary. It starts fast enough to run on every agent stop and commit. |
| Install | `pip install stridekit` or `uv tool install stridekit` (decided) | `maturin` packs the compiled `stride` binary into a normal wheel. Users need no Rust. |
| Python API | None at launch | The package installs only a command, so it cannot clash with the unrelated `stride` package on PyPI. Bindings can be added later with PyO3 if someone needs them. |
| Core | A pure library crate: files in, graph and findings out | Easy to test, and the CLI and CI action stay thin |
| Crates | `clap`, `serde`, `pulldown-cmark`, `quick-xml`, `tree-sitter` for reading code; call the user's own `git` | Small, common dependencies. Supabase, keyring, pyfiglet, questionary and the 9-format converter all go. |
| Network | None. No account, no telemetry. | Regulated teams will ask first |
| MCP server | Not at launch | Agents can already call a CLI that returns JSON |
| Interop | Read OpenSpec and Spec Kit folders after launch | Lets their users add the gate without switching |

```text
Cargo.toml            workspace
pyproject.toml        maturin settings: wheel name, binary
crates/
  stride-core/        library, no terminal output
    model.rs          requirements, changes, links, findings
    parse/            specs, changes, JUnit, coverage
    code/             functions, imports and calls, one grammar per language
    link.rs           join requirements to lines, rank shared code
    graph.rs          build and query
    rules/            one file per gate rule
    git.rs            compare branches, trace lines to commits
  stride-cli/         the `stride` command
skills/               the 14 skills and their tests
agents/               one small file per agent: folders, hook format
action/               GitHub Action
bench/                public benchmark (Python scripts are fine here)
```

**This is a new core, not a line-by-line port.** The Python code holds the faults in section 3, so translating it would carry them over. The Rust core is written from the specs instead.

**Packaging was tested.** A small trial with these crates built a 0.5 MB Linux wheel in 19 seconds, installed with plain `pip`, read a requirement ID from a Markdown file and started in about 2 ms. Today's Python CLI takes about 540 ms to show its help.

**Release build matrix:** Linux x86-64 and ARM (glibc and musl), macOS Apple silicon and Intel, Windows x86-64. Two things to get right:

- Linux wheels must be built against an old glibc (`manylinux2014`). The trial wheel, built on this machine, needs glibc 2.34 or newer and would not install on older servers.
- On a platform without a wheel, `pip` tries to compile from source and needs Rust. The install page must say so.

The same binaries go on GitHub Releases, for CI systems without Python.

### Flow for new and existing projects

```mermaid
flowchart TD
  subgraph Greenfield
    G1[Set up] --> G2[Interview] --> G3[Scaffold]
  end
  subgraph Brownfield
    B1[Set up] --> B2[Map one area] --> B3[Record today] --> B4[You confirm]
  end
  G3 --> S[Size the change]
  B4 --> S
  S -->|standard or controlled| P[Specify] --> L[Slice] --> A[You approve the plan] --> D[Build a slice]
  S -->|patch| D
  D --> R[Review] --> H[Ship] --> K{Gate in CI}
  K -->|proof missing| D
  K -->|spec was wrong| P
  K -->|proof complete| M[You read and merge] --> O[Learn from use]
  O -->|bug or new need| S
  O -->|next unlinked area| B2
```

## 9. Removing the old version

There is nothing to migrate, but do this in order:

1. Tag the current state `legacy-1.0.1` so the history stays findable.
2. Delete the old package, templates, docs and `FEATURES.md`. Rewrite `README.md`, `CLAUDE.md`, `AGENTS.md` and `CONTRIBUTING.md`.
3. **Pause the docs deployment first.** `.github/workflows/docs.yml` publishes on every push to `main`, so a half-finished site would go live at stride.saranmahadev.in.
4. Yank `stridekit` 1.0.1 on PyPI when the new version ships. Yanking hides it from new installs without breaking pinned ones.
5. Check the Supabase project for real user accounts, then shut it down. Deleting it is permanent, so that step is yours.

## 10. Build phases

Each phase ends on a test, not a date. I left out calendar estimates because they depend on your hours and on pilot users.

**Phase 0. Clean slate**
- Section 9, steps 1 to 3. CI, linting and tests from the first commit.
- A Rust workspace, plus wheel builds for every platform in section 8.
- *Exit:* CI is green, and `pip install` of the built wheel runs `stride --version` on Linux, macOS and Windows. Nothing from the old version remains.

**Phase 1. Trace kernel**
- Spec format, IDs, change files, JUnit reading, the graph, and `trace`, `gaps`, `next` and `status`.
- *Exit:* the section 3 failure is a regression test: a folder of empty or ticked files can never show as done. Stride's own requirements are written in `specs/` and traced.

**Phase 2. Specs integrated with code**
- Links from Git history in any language, and from test runs in TypeScript and Python. Shared-code ranking, ID carry-forward, and `index`, `context`, `impact` and `unlinked`.
- Built before the gate and skills, because both depend on it and it is the riskiest idea.
- *Exit:* on three real repositories, the right function is in the first five that `stride context` lists for at least 80% of a hand-checked set of requirements. Links survive renames, moves, re-indents, a clean-up commit and a squash merge. If ranking misses this after a serious attempt, stop at requirement-to-test links and rethink.

**Phase 3. Merge gate**
- Rules 1 to 9, approvals tied to text, waivers, GitHub Action, `doctor`.
- *Exit:* an adversarial suite in which an agent tries to cheat (self-approval, skipped tests, fake tags, edited settings, deleted tests). Every attempt is blocked or explicitly documented as a limit. Stride's own PRs must pass the gate from here on.

**Phase 4. Skills**
- The skills, hooks, `next`, `done` and `guard`. Full tests on Claude Code, Copilot, Codex and Cursor first, then the rest of the hooks group.
- *Exit:* each skill beats no skill on its own test set, inside the word budget. A new user gets from install to a first gated change in under 15 minutes.

**Phase 5. Existing code and benchmark**
- `stride-map`, `stride-baseline`, rule 10, and the benchmark in section 11.
- *Exit:* three real open-source repositories adopted. Benchmark results reviewed against the kill criteria.

**Phase 6. Controlled profile**
- Evidence pack, signing, one compliance profile.
- *Exit:* someone who works with that standard for a living reviews a sample pack. Do not launch the claim without this.

**Phase 7. Launch**
- *Exit criteria before going public:* five outside teams used it for real changes, at least three kept it on after two weeks, no open bug that lets a bad merge through, and docs tested by a stranger.

**If you want the smallest useful release,** phases 0 to 4 are a credible public beta. Phases 5 and 6 are what justify the word "better".

## 11. Proving it is better

"Better than all existing solutions" has to be measured. A public benchmark is also the best launch material available, since I found no rigorous independent one.

**Compare:** plain agent, OpenSpec, Spec Kit, Superpowers and Stride. Same model, same tasks, several runs each.

**Tasks:** *sequences* of changes to the same repository, not single features. Decay only shows up later, and one-shot tests miss it.

| Measure | How |
|---|---|
| Correctness | Hidden acceptance tests the agent never sees |
| Regressions | Earlier behaviour still working after later changes |
| Drift caught | Contradictions planted on purpose: how many are found, how many false alarms |
| Navigation | Searches and files opened before the first correct edit. Run Stride twice, with and without the spec links, to isolate their effect. |
| Cost | Tokens and time per accepted change |
| Human effort | Minutes to review, and whether reviewers spot planted faults |

**Rules:** publish the method before running it, publish raw logs, and include results where Stride loses.

**Targets, set before seeing any data:** catches at least 80% of planted contradictions, under 10% false alarms, and no more than 1.3 times the cost of a plain agent on standard changes.

**Kill criteria:** if the spec links do not cut searches and files opened by at least 30% without hurting correctness, stop claiming less searching and keep them for impact and proof. If Stride does not beat a plain agent on regressions or drift, do not launch it as a better way to build. Reposition it as an evidence tool for audits, or stop.

## 12. Decisions for you

1. **Version number.** I recommend **2.0.0**. PyPI already has 1.0.1 and never allows a version to be reused, so "1.0.0" would need a new package name. You can still present it publicly as the first release.
2. **First compliance profile.** I recommend **SOC 2 change management**. More teams need it, and it is simpler than medical software. Choose IEC 62304 only if you have a medical contact who will review it.
3. **Benchmark budget.** Five tools across repeated multi-step tasks costs real API money. I would run a small pilot first, then price the full run from its actual usage.

A naming risk to accept knowingly: security teams already use STRIDE for threat modelling, which will confuse searches among exactly these buyers. I would keep the name and always write "Stride for spec-verified development" in titles.

## 13. Launch

**Prepare**
- A 90-second demo: an agent claims it is finished, Stride blocks the merge and shows the missing proof.
- A live example repository with real gated PRs.
- The benchmark write-up, including losses.
- Docs with four pages: start, concepts, gate rules, limits.
- Listings in the Claude Code, Codex and Cursor plugin directories, and on the Skills CLI.

**Sequence**
1. Private pilots with five teams.
2. Public beta: repository, docs and one post, "Your agent says it's done".
3. Fix what beta users hit.
4. Launch 2.0.0: benchmark article, Hacker News, Product Hunt, relevant subreddits and Discords.
5. Submit a talk to AI Engineer on what the benchmark found about spec decay.

**Watch:** repositories where the gate still runs after 30 days (opt-in or public repositories only, since there is no telemetry), bad merges blocked in public PRs, and waivers per change. Rising waivers mean the gate is annoying people. Stars are not a goal.

## 14. Risks

| Risk | Response |
|---|---|
| Spec Kit or OpenSpec ships the same gate | Likely. Move quickly on phases 1 to 3, support their formats, and stay neutral across tools. |
| It feels like bureaucracy | Patch level by default for small changes; inferred specs never block |
| Agents write empty tests to satisfy the gate | Rules 9 and 10, planted-fault tests, and honest documentation |
| Better models make process unnecessary | Skills are disposable. Approval and proof are still needed when models improve. |
| Links are too noisy to navigate by | Rank shared code last, test the ranking in phase 2, and always allow search as the fallback |
| False alarms from rules 3 and 4 | Reaffirming takes one command; measure the rate in the benchmark |
| Compliance claims go too far | Say "produces evidence for", never "compliant". Expert review before release. |
| One maintainer | Small core, no hosted service. Agents are described in data files, so adding one needs no Rust. |
| Agents change their hook formats | Test each supported agent on a schedule. If hooks break, skills and the CI gate still work. |
| Rust slows early changes and narrows who can contribute | Keep rules small and separate. Skills, templates and the benchmark need no Rust. |

## 15. Not in the first release

Hosted dashboard, accounts, agent personas, multi-agent orchestration, spec-to-code regeneration, project metrics, slide generation, Jira sync, a graph database, and any claim to support an agent we have not tested.

## 16. First pull requests

1. Pause docs deployment and tag `legacy-1.0.1`.
2. Remove the old package; add the Rust workspace, `maturin` packaging and CI wheel builds.
3. Write `specs/` for Stride itself: spec format, graph and gate rules.
4. Spec parser and ID rules, with tests.
5. JUnit reader, graph, `stride trace` and `stride gaps`.
6. Regression test: ticked boxes and empty files never count as done.

## Sources

"Excerpt" means I saw search extracts or third-party summaries, not the original.

**Research**
- [R1] Mehboob and Noller, [Spec Decay in OpenSpec](https://arxiv.org/abs/2612.40537), 2026. Excerpt. Summaries differ slightly on the rates.
- [R2] Abdo and Brom, [A Gated Spec-Driven Workflow](https://arxiv.org/pdf/2611.05094), 2026. Excerpt. Nine features, run by the authors, no control group.
- [R3] Agarwal et al., [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/abs/2608.25202), 2026. Excerpt.
- [R4] Hill, [Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84), ESEM 2026. Excerpt.
- [R5] Uvik, [Spec-Driven Development Benchmark 2026](https://uvik.net/blog/spec-driven-development-benchmark/). Excerpt. Vendor.
- [R6] CodeMySpec, [Best Spec-Driven Development Tools](https://codemyspec.com/blog/best-spec-driven-development-tools). Excerpt. Vendor.
- [R7] [SkillsBench](https://arxiv.org/abs/2602.12670), 2026. Excerpt.
- [R8] Gloaguen et al., [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988), 2026. Excerpt.
- [R9] [I benchmarked a code graph against grep across 37 repositories](https://dev.to/luqueee__/i-benchmarked-a-code-graph-against-grep-across-37-repositories-1n26). Excerpt. By the graph tool's author.

**Talks** (all excerpts or notes)
- [T1] [The New Code](https://ai.engineer/talks/8rABwKRsec4-specifications-are-the-new-code)
- [T2] [Specs have bugs too](https://ai.engineer/code/2026/talks/online-aws-specification-analyzer)
- [T3] [No Vibes Allowed](https://ai.engineer/talks/context-engineering-for-complex-codebases); [notes on the later correction](https://rajrajhans.com/bookmarks/300/)
- [T4] [A software factory needs pressure in both directions](https://ai.engineer/code/2026/talks/dexter-horthy); [third-party notes](https://gist.github.com/ilerik/e7826c7b1f73285e9c6d86edebfe334c)
- [T5] [Don't Build Agents, Build Skills Instead](https://ai.engineer/talks/CEvIs9y1uog-agent-skills)
- [T6] [Coverage of Petrov's talk](https://www.ai-redteam.com/insights/your-skill-md-is-70-stuff-the-model-already-knows-nikolay-petrov-intel/)
- [T7] [AI Engineer Code Summit 2026](https://ai.engineer/code/2026)
- [T8] [Give the PR writer an evidence packet](https://ai.engineer/code/2026/talks/online-stephen-cassandra)
- [T9] [Context Graphs for Explainable, Decision-Aware AI Agents](https://ai.engineer/talks/abvQEhvRI_c-context-graphs-explainable-decision-aware-ai)
- [T10] [Coverage of Joshi's talk](https://www.sean-weldon.com/blog/2026-11-11-60-of-our-data-prs-now-merge-with-no-human-review-chetas-joshi-robinhood)
- [T11] [AI Skills with Matt Pocock](https://newsletter.pragmaticengineer.com/p/ai-skills-with-matt-pocock)

**Tools**
- Read directly: [Spec Kit](https://github.com/github/spec-kit), [OpenSpec](https://github.com/Fission-AI/OpenSpec), [BMAD](https://github.com/bmad-code-org/BMAD-METHOD), [Superpowers](https://github.com/obra/superpowers), [Beads](https://github.com/gastownhall/beads), [Agent Skills specification](https://github.com/agentskills/agentskills)
- [artgraph](https://github.com/mori-shin-x/artgraph): README and changelog, read through a fetch summary
- Kiro: excerpts, including [this review](https://axonbuild.com/blog/kiro-ide-review/)
- [C1] [spec-compare](https://github.com/cameronsjo/spec-compare/blob/main/docs/comparison.md), through a fetch summary
- [C2] [Tessl profile](https://www.ai.engineer/orgs/tessl). Excerpt; another source still lists the framework as closed beta.

**Agent integration**
- [A1] [vercel-labs/skills agent table](https://github.com/vercel-labs/skills/blob/main/docs/agents.md), through a fetch summary. [OpenSpec's supported tools](https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md), read directly, still lists tool-specific folders for many of them.
- [A2] [Spec Kit integrations source](https://github.com/github/spec-kit/tree/main/src/specify_cli/integrations), read directly.
- [A3] Excerpts: [Factory hooks](https://docs.factory.ai/reference/hooks-reference), [Kiro hooks](https://kiro.dev/docs/hooks/types/), [Cline hooks](https://cline.bot/blog/cline-v3-36-hooks), [Antigravity, third party](https://www.prismor.dev/guides/cover-other-agents)
- [A4] [Stack Overflow 2026 survey](https://survey.stackoverflow.co/2026/ai/data/ai-code-agent). Excerpt.
- [A5] [Claude Code and AGENTS.md](https://max.nardit.com/articles/claude-code-reads-agents-md). Excerpt, third party.

**Regulation**
- [G1] [SOC 2 and AI-generated code](https://topdevz.com/blog/soc-2-and-ai-generated-code-what-auditors-ask-in-2026/). Excerpt.
- [G2] [IEC 62304 and AI-generated code](https://www.clint-johnson.com/articles/iec-62304-ai-generated-code-traceability). Excerpt.
- [G3] [European Commission, CRA reporting](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting). Excerpt.
