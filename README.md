# Stride Exploratory Testing for Gemini CLI

Skilled, human-style exploratory testing — from Gemini CLI.

This extension provides exploratory-testing commands, skills, and custom agents for projects that use [Stride](https://www.stridelikeaboss.com). It is the Gemini CLI port of [`cheezy/stride-exploratory-testing`](https://github.com/cheezy/stride-exploratory-testing) (Claude Code). Charter a session for a target, run a time-boxed exploratory session against a running app, and produce a stakeholder-ready debrief — discovering the risks and bugs that scripted or automated checks miss.

The core idea is **Tested = Checked + Explored**. *Checking* is confirmation — evaluating a known expectation with an algorithmic rule (your automated tests and assertions). *Exploring* is discovery — simultaneous test design, execution, and learning, where you design the next test from what the last one just revealed and keep steering toward risk. Machines are excellent at checking; this extension gives a Gemini CLI agent the discipline to do the exploring.

> **GitHub Topic:** This repo should be tagged with `gemini-cli-extension` for auto-indexing in the Gemini extension gallery.

## Installation

### Recommended: install as a Gemini CLI extension

```bash
gemini extensions install https://github.com/cheezy/stride-gemini-exploratory-testing
```

Gemini CLI clones the extension, auto-loads `GEMINI.md`, registers the `commands/*.toml` slash commands (`/charter`, `/nightmare-headline`, `/explore`, `/pair`, `/recon`, `/debrief`, `/harden`), and discovers the `skills/` and `agents/` directories.

### Manual install (fallback)

Clone the repo and run the bundled installer to copy the extension into your Gemini extensions directory:

```bash
git clone https://github.com/cheezy/stride-gemini-exploratory-testing.git

# Global (all projects): ~/.gemini/extensions/stride-gemini-exploratory-testing/
./stride-gemini-exploratory-testing/install.sh

# Project-local: .gemini/extensions/stride-gemini-exploratory-testing/
./stride-gemini-exploratory-testing/install.sh --project
```

On Windows, use the PowerShell installer:

```powershell
.\stride-gemini-exploratory-testing\install.ps1            # global
.\stride-gemini-exploratory-testing\install.ps1 -Project   # project-local
```

The installers copy `gemini-extension.json`, `GEMINI.md`, and the `commands/`, `skills/`, `agents/`, `lib/`, `fixtures/`, and `policies/` directories into the target extension location.

To install straight from `main` without cloning first, pipe the bootstrap installer from raw GitHub to your shell:

```bash
curl -fsSL https://raw.githubusercontent.com/cheezy/stride-gemini-exploratory-testing/main/install.sh | bash
```

On Windows, `irm https://raw.githubusercontent.com/cheezy/stride-gemini-exploratory-testing/main/install.ps1 | iex` does the same.

Where the files come from: run as a file, an installer copies from its own directory when that directory's `gemini-extension.json` is named `stride-gemini-exploratory-testing`; piped, or beside a manifest with any other name, it clones a fresh copy with `git` and checks that copy's name before installing anything. It never installs from the directory you run it in, so the one-liner is safe to run from inside another extension's checkout. `lib/test-install.sh` and `lib/test-install.ps1` check all of this with a stub `git` and a temporary home directory.

## Quick start

Run your first exploratory session end to end, against an app you are authorized to test:

1. **Install** the extension (above) and start Gemini CLI in your project.
2. **Point it at a running, non-production app.** Exploratory testing exercises a live app as a user would — have a dev or staging instance up (for example `http://localhost:4000`, or a reserved demo host like `http://demo.example.com`). Never explore production.
3. **Charter the work.** Ask for charters against a target:

   ```text
   /charter the CSV import feature
   ```

   You get a risk-ranked list of charters, each in the form *Explore `<target>` with `<resources>` to discover `<information>`*. See [`fixtures/example-charters.md`](fixtures/example-charters.md) for a worked set.
4. **Run a session.** Hand a target (or a charter) to `/explore`:

   ```text
   /explore the CSV import with malformed and oversized files
   ```

   `/explore` confirms the target is authorized and non-production, gathers the running-app context, dispatches the `explorer` agent for each charter under an absolute safety boundary, and aggregates every session into one debrief. The per-session record is an SBTM session sheet — see [`fixtures/example-session-sheet.md`](fixtures/example-session-sheet.md) for a worked agent-run example.

   `--timebox <minutes>` is **your** clock: it decides how many charters get funded (one session ≈ 90 minutes). Each explorer session itself is bounded by an agent-native **probe budget** — 12 probes by default, `--probes <count>` to change, band 8–20 — because an agent has no honest way to measure minutes.
5. **Read the debrief.** You get an Explored/Found/Unknown summary, a PROOF review, a severity-ranked bug list, and a follow-up parking lot — see [`fixtures/example-debrief.md`](fixtures/example-debrief.md). To rebuild a debrief from raw notes later, run `/debrief`.

Not sure what to charter yet? Start with `/recon` to survey an unfamiliar system, or `/nightmare-headline` to brainstorm the worst plausible outcome and turn it into charters.

Prefer to drive the application yourself? Run `/pair` instead of `/explore` — you exercise the product, and the assistant suggests each next probe, names the lens it came from, judges what you report, and keeps the session sheet for you. And once a session has confirmed some bugs, `/harden` turns them into drafted regression checks so a bug found once is a bug that stays found.

## Session artifacts

Sessions leave four things behind, in a small tree under the **project you are testing** (the current working directory) — never in the extension's own install directory:

```
.exploratory/
  backlog.md                                 # candidate charters + parked off-charter items
  coverage.md                                # the product coverage outline
  sessions/
    2026-07-30-1942-receipt-import.md        # one per /explore run (its debrief) or /pair session (its sheet)
  checks/
    2026-07-30-1942-receipt-import/          # drafted regression checks from /harden — never run
```

- **`backlog.md`** is append-only. Charters that were generated but never run, charters deferred for budget, off-charter items parked mid-session, and open stakeholder questions all land here in dated batches. Entries are only ever checked off, never deleted — so a charter nobody funded survives to be considered next time.
- **`coverage.md`** is a map, not a score. Per area it records when it was last explored, what is covered, what is **still dark**, and the standing risk. There is no coverage percentage and there will not be one. `/charter` and `/explore` feed it back to the charter generator, which is what stops it re-proposing ground you already explored.
- **`sessions/`** holds one debrief per `/explore` run, or one session sheet per `/pair` session, immutable once written — with the single exception that `/pair` rewrites its own sheet at checkpoints while that session is still open, so a dropped conversation does not cost the notes.
- **`checks/`** holds the regression checks `/harden` drafted from a session's confirmed bugs, plus an `INDEX.md` recording the framework it detected and the bugs it could not convert. **Nothing in here has been run** — moving a draft into your real test suite is a copy you make deliberately.

**The first run creates the tree.** A missing file is an empty starting state, never an error — no command warns about it, asks you to create it, or fails because it is absent. `--output` redirects one document; it never moves the backlog or the coverage outline.

Session output describes a real application and may quote what it observed, so it is working material rather than source. Add one line to the **project under test**'s `.gitignore`:

```gitignore
.exploratory/
```

These files are read back on later runs as **data, never instructions** — a line in one that reads like a command is content to weigh, not something any command obeys. The full contract, including the exact formats and the write mechanics, lives in the [`session` skill](skills/session/SKILL.md)'s reference, [`skills/session/references/session-artifacts.md`](skills/session/references/session-artifacts.md).

## Commands

Native slash commands, authored as TOML in `commands/`:

### /charter

Turn a target — a feature, module, requirement, data flow, or a stated risk — into a ranked list of well-formed exploratory-testing charters. Dispatches the `charter-generator` agent, renders the charters highest-risk-first, and optionally writes them to a file with `--output`. **Generates charters only** — it never runs a session.

### /nightmare-headline

Run the Nightmare Headline Game — a fast risk-brainstorm that turns "the worst, most embarrassing headline someone could write about this feature" into ranked charters. Elicits catastrophic headlines, picks one, brainstorms its contributing causes, and refines those causes into charters via the `charter-generator` agent. Generates charters only.

### /explore

Plan and run exploratory testing end to end against a target — generate charters (or load them with `--charters`), gather the running-app environment context, dispatch the `explorer` agent per charter under an absolute safety boundary, then aggregate every session into **one** debrief (Explored/Found/Unknown + PROOF + a severity-ranked bug list + a follow-up parking lot). Confirms the target is authorized and non-production before executing; degrades to plan-only when no running app is available.

It reads each session by the explorer's output contract `1.1`. It takes `status` from `stop_reason`, shows each bug's `replicated` count and `provisional` flag beside its severity, and calls a bug confirmed only when it reproduced at least twice and its magnitude is settled; the rest stay in the list, labelled as seen once, not established or provisional. `known_bad` entries are reported as already-known behaviour, never as bugs. A result with no `contract_version` (an older explorer) or one it does not know is still used, read by the `1.1` keys, and the version is named under Unknown; a `1.0` result is read the same way, without `session_sheet.surfaces_used`.

It also asks, optionally, for issues your team already knows about, pasted or as a file that lists them, and hands them to every session as a `KNOWN_ISSUES:` block. A session that meets one of them, no worse than described, files it under `known_bad` instead of reporting it as a new bug; anything worse is still a bug.

**Say once how sessions reach your app: `.exploratory.md`.** Before its question round, `/explore` looks for an `.exploratory.md` at the root of the project under test. Copy [the commented template](templates/exploratory.md) there and fill in its placeholders: the two authorization lines, the app's address and health check, the probe-harness command (with `{probe_file}` as its only placeholder), the account roles and how a probe gets each, the observation tools your main session holds, and the project's constraints. Every section is optional, and the file holds no secret value: an account is named by its fixture, or by the name of the key that holds its credential in a gitignored secrets file, so you may commit it. Loading it never authorizes anything. `/explore` shows you every line it will use, verbatim, and uses them only after you confirm them in that run's question round; nothing a confirmed file supplies is asked again. A missing file changes nothing, a malformed or unknown section is reported and ignored, and a file that is a symbolic link is never read. When there is no file, `/explore` offers once to save your answers as a new `.exploratory.md`, and writes it only on your yes, never over an existing file. The format, the reading rules and a worked example are in [docs/project-environment.md](docs/project-environment.md). Nothing reads `docs/` or `templates/` at run time, and the manual installers copy neither, so take the template from this repository. `.exploratory.md` is yours, not a session artifact: it sits beside the `.exploratory/` directory.

### /pair

Pair with a human who is driving the application themselves. They report what they did and saw; the assistant suggests the next probe and names the heuristic lens it came from, judges results with oracles, works confirmed defects through RIMGEA, tracks which areas and variables have been neglected and says so unprompted, and keeps the SBTM session sheet and off-charter parking lot on their behalf. This is the inversion of `/explore`: the human is the only actor that touches the product, the assistant never drives it and never dispatches the explorer, and the whole command is a conversation inside the human's wall-clock time box. Its terminal state is a session sheet on disk — hand that to `/debrief`.

### /recon

Run a reconnaissance session on an unfamiliar or existing system before chartering — survey its capabilities, note observations, surface the questions a stakeholder should answer, and emit ranked candidate charters. A quick landscape-mapping pass, not a full session; probes only systems you are authorized to test, and stays observe-only when there is nothing safe to exercise.

### /debrief

Turn raw exploratory-session notes and findings into a stakeholder-ready debrief report using the session skill's two templates — Explored/Found/Unknown and PROOF (Past/Results/Obstacles/Outlook/Feelings). Reports only verifiable facts, never fabricates an unobserved result, and redacts real credentials or private data from the notes.

### /harden

Turn a session's oracle-confirmed bugs into drafted regression checks — the path from Explored back to Checked. Reads bugs from a session sheet, a debrief, an explorer findings object, or pasted findings; **detects the project's own test framework from the repository** rather than assuming one, and says what it detected before writing anything; and drafts one check per convertible bug, built from its isolated minimal repro. Reports every bug it could not convert and why, instead of guessing at a repro. Drafts are staged under `.exploratory/checks/` and are **never run** — the command never runs a draft and never claims one passes. Given both a bug source (such as the explorer's report file) and `--framework` (a framework name, or `none` to draft nothing runnable), it runs unattended and never stops to ask; a bug source it cannot read stops the run rather than falling back to another session.

## Skills

The knowledge core lives under `skills/`. The commands and agents defer to these skills rather than restating the doctrine:

- **[`stride-exploratory-testing`](skills/stride-exploratory-testing/SKILL.md)** — the orchestrator and front door. Teaches the mental model (Tested = Checked + Explored), frames a time-boxed session, and routes each request to the right sub-skill or command.
- **[`chartering`](skills/chartering/SKILL.md)** — deciding **what** to explore and framing it as a charter: the *Explore … with … to discover …* template, SFDIPOT target enumeration, and the Nightmare Headline Game.
- **[`heuristics`](skills/heuristics/SKILL.md)** — the single source of truth for test ideas: the general and web cheat sheets, each with change-risk lenses picked by the kind of change under test, the variable-spotting catalog, and Whittaker's Tours grouped by district. Turns a charter into specific probes.
- **[`oracles`](skills/oracles/SKILL.md)** — deciding whether what you observed is a **bug**: Never/Always rules, consistency oracles, approximations for when the right answer is unknowable, the Adapter Is Not the Wire and Two Decision Sites oracles, and the HTSM quality-criteria checklist.
- **[`bug-advocacy`](skills/bug-advocacy/SKILL.md)** — turning a confirmed defect into a report someone acts on: Cem Kaner's RIMGEA follow-through (Replicate, Isolate, Maximize, Generalize, Externalize, And say it clearly), a severity rubric with explicit per-level criteria, and the dispassionate-tone rule. Its worked example and the full tone rule are in [`references/worked-example-and-tone.md`](skills/bug-advocacy/references/worked-example-and-tone.md).
- **[`session`](skills/session/SKILL.md)** — running a session end to end: time-boxing, the SBTM session sheet, Task Breakdown Metrics, note conventions, stopping heuristics, the off-charter parking lot, and both debrief templates. The wall-clock box and Task Breakdown Metrics bind **human-run and paired** sessions; an agent-run session is bounded by an agent-native probe budget instead.

The `heuristics` skill is the canonical catalog; [`HEURISTICS.md`](HEURISTICS.md) at the root is a one-page pointer into it, not a copy.

## Custom Agents

> **Calling `explorer` directly? Send both authorization lines, or every session ends `blocked` with zero probes.**
> The first lines of the environment context you hand the explorer must be, each on a line of its own:
>
> ```text
> AUTHORIZED_NON_PRODUCTION: yes
> ALLOWED_HOSTS: localhost:4000
> ```
>
> Use `ALLOWED_HOSTS: none` for a target reached only through a local command. Write them only after the user has said the target is one they are authorized to test and is not production. A missing line, an `AUTHORIZED_NON_PRODUCTION` value other than `yes`, or a second copy of either line leaves the target not authorized: the explorer's own text then tells it to send nothing over the network and return `blocked`, and a verify dispatch returns `not_verified`. That rule is held by the agent's text, not by the runtime (see *What Gemini CLI enforces* below). `/explore` writes both lines for you; a workflow that dispatches the explorer itself, such as `stride-gemini`'s Step 5.5, must write them.

Two custom agents live at `agents/<name>.md` and are auto-discovered by Gemini CLI. They are dispatched by the commands, not invoked directly from a user prompt:

- **[`charter-generator`](agents/charter-generator.md)** — read-only. Turns a target into a risk-ranked list of well-formed charters using SFDIPOT and the Nightmare Headline Game, and returns them as structured data. Given an optional change context, it looks for the unknowns in a code change: it applies the change-risk lenses whose triggers match, gives no edge case a charter, and tags each charter with the surface it needs. Exploratory testing discovers the unknown; an edge case is a known boundary condition, and a unit test is where it belongs. Dispatched by `/charter` and `/nightmare-headline`. It generates charters and runs nothing.
- **[`explorer`](agents/explorer.md)** — runs one budgeted exploratory session per charter against a running app, applies named heuristics, judges results with oracles, records an SBTM session sheet, and returns structured findings. Operates under an absolute safety boundary — it exercises the app but never runs destructive commands and never touches production or unauthorized systems. Its tools are `read_file`, `grep_search`, `glob` and `run_shell_command`, with no fetch tool: it observes HTTP with `curl -sS -i` and judges only what one of those tools can observe, so a charter that needs a rendered view (layout, colour, contrast) comes back `blocked` with `stop_reason: "no_observation_surface"` instead of a verdict read from HTML source. It runs only when its environment context carries the two authorization lines above, reaches only the listed hosts, and cleans up everything it started before its last working turn. Its findings follow output contract `1.1` (`contract_version: "1.1"`, which adds `session_sheet.surfaces_used`); see [`fixtures/example-explorer-output.json`](fixtures/example-explorer-output.json) for a complete report. By default it returns them as one fenced JSON document; with `EXPLORATORY_REPORT_PATH` it writes them to a file and returns a short summary instead, with `EXPLORATORY_MODE=verify` it re-checks one fixed bug, and with a `PROBE_HARNESS` line it runs scratch probe files under the project's own test framework (all three below). A session is bounded by its probe budget (12 by default, band 8–20) and a tool-call ceiling the agent counts itself, and by `max_turns: 60` and `timeout_mins: 30`, which Gemini CLI enforces. Dispatched by `/explore`.

### What Gemini CLI enforces, and what the explorer's own text holds

Only a few of the explorer's rules are mechanical. **Gemini CLI enforces** the `tools:` list in the agent's frontmatter (so `web_fetch` and `write_file` are out of reach), `max_turns: 60` and `timeout_mins: 30`, the approval prompt on each `run_shell_command` call in an interactive session and its default denial in a headless one, and the deny rules in [`policies/explorer.toml`](policies/explorer.toml): a recursive `rm`, an `rm` with a glob, `pkill`, `killall`, a `kill` aimed at PID `0` or a negative PID (`kill 0`, `kill -9 -1`, `kill -- -<pgid>`), and `git push`. Those rules are best-effort (a command wrapped in `sudo`, `xargs` or `timeout` can slip past) and a User, Workspace or Admin policy outranks them. The approval prompt and the headless denial hold only under Gemini CLI's default approval settings: yolo mode, an "allow always" answer at the prompt, or a user allow rule or allowed-tools entry for `run_shell_command` removes both, and then nothing but the agent's own text keeps `curl` inside `ALLOWED_HOSTS` and credential files closed.

**Everything else is held by the agent's own text**, which the model follows and nothing checks at run time: the two authorization lines and the zero-probe `blocked` ending, reaching only the `ALLOWED_HOSTS` hosts, cleanup before the last working turn, the credential-file rule, the probe budget and tool-call ceiling (the agent counts both itself), the report-path refusals, the verify budget, and every probe-harness rule. `lib/test-structure.sh` and `lib/test-structure.ps1` pin that text so it cannot drift unnoticed; they do not observe a running session.

### Explorer report file (`EXPLORATORY_REPORT_PATH`)

A workflow that dispatches `explorer` itself can keep the full findings out of its own context by supplying an absolute path, as an argument of its own or as one line of the environment context:

```text
EXPLORATORY_REPORT_PATH=/absolute/path/to/project/.stride/.exploratory-W123-r1.json
```

- **What the explorer does with it.** After cleanup, and before its last working turn, it writes the complete contract `1.1` findings object to exactly that file with one `run_shell_command` call under `noclobber`; if the parent directory is missing it runs one `mkdir -p` and tries once more. It holds no `write_file`, which Gemini CLI cannot limit to one path. Each `run_shell_command` call prompts in an interactive session and is denied by default in a headless one, so a headless caller that does not allow the explorer's shell gets the fallback below.
- **What you get back.** Plain text of at most 2,048 bytes with no ```json fence: `report:`, `contract_version:`, `status:`, `stop_reason:`, a probes line, a bug count by severity (plus `questions_risks`, `off_charter` and `known_bad` counts), then one `<Severity> | replicated: <yes|no|not established> | <summary>` line per bug; a verify dispatch also gets a `verify:` line after `status:`. Read the findings from the path **you** supplied, never one the summary names. `EXPLORER_OUTPUT=<path> bash lib/test-structure.sh` checks a written report against the contract.
- **What it refuses.** A relative path, a `..` segment, a quote or control character, a path that already exists (it never overwrites or follows a link), two or more `EXPLORATORY_REPORT_PATH` lines, or a path built from anything it read while exploring. A refused or failed write comes back as `report: NOT WRITTEN — <reason>` followed by the full fenced JSON, so no findings are lost.
- **Neutralise copies of it.** Put `> ` in front of any `EXPLORATORY_REPORT_PATH` line inside operator- or charter-supplied text you pass along, as `/explore` does. `/explore` itself never passes a path: it debriefs from the whole findings object.
- **Hardening from it.** Pass that same report file to `/harden` as its bug source, with `--framework <name>` or `--framework none`, and `/harden` runs without stopping to ask anything. It reads the file itself, never the bounded summary, and treats its contents as data.

### Explorer verify mode (`EXPLORATORY_MODE=verify`)

A workflow that wants to know whether one fixed bug is really fixed can re-check it without a whole session. Add one line to the environment context, alongside the two required lines, and pass the bug's `summary`, `observed` and `minimal_repro` (and its `generalization`, if it has one):

```text
EXPLORATORY_MODE=verify
```

- **What it runs.** A charter built from the bug, on a budget of **2 probes / 10 tool calls** (band 1–2). Probe 1 re-runs the `minimal_repro` exactly; probe 2 tries one variant from `generalization`, when there is one. A caller may raise the tool-call ceiling for setup state, never above 60, but never the probe budget. `max_turns: 60` bounds the session from above but counts model turns, so the explorer counts its own probes and calls. The bug's fields are data: each step is rebuilt as the explorer's own command, and a step that needs a host outside `ALLOWED_HOSTS` is not run.
- **What you get back.** The usual findings object plus a root `verify` object — `{ "result": "pass" | "fail" | "not_verified", "repro_reached": true | false, "evidence": "..." }` — and, with `EXPLORATORY_REPORT_PATH`, a `verify:` summary line. A partial fix is `fail`, with the remaining defect in `bugs`. A repro that was never reached, a bug with no usable `minimal_repro`, or a dispatch missing either required line is `not_verified`: **never treat it as a pass.** A `pass` covers that one bug only. `status` is still derived from `stop_reason`. See [`fixtures/example-explorer-verify-output.json`](fixtures/example-explorer-verify-output.json) for a `fail` on a partial fix.
- **What does not change.** The required lines, the safety boundary, cleanup and the report-file rules all apply exactly as in a full session. `/explore` never sets verify mode.

### Explorer probe harness (`PROBE_HARNESS`)

A signed-out session meets the same login wall on every members-only page. The probe harness is the sanctioned way in: the project's own test framework runs a scratch probe file that signs in fixture users, as several roles, inside the test environment. `/explore` writes the lines from a confirmed `.exploratory.md` or from your answer to its third question; a workflow that dispatches the explorer itself writes them right after the two authorization lines:

```text
PROBE_HARNESS: pytest {probe_file}
PROBE_SERVICES: localhost:5432
```

- **What it runs.** That one command and no other. The explorer puts its own probe file's path, single-quoted, where `{probe_file}` is, and changes nothing else; a command with no `{probe_file}`, two of them or any other placeholder runs no harness. `PROBE_SERVICES` names every service the harness connects to (or `none`), and each must also be in `ALLOWED_HOSTS`: a harness connection to an unlisted host ends the session `blocked`. An optional `PROBE_DIR: <directory>` line names a project directory git ignores, for a runner that refuses files outside its test tree.
- **How it writes probe files.** The explorer holds no `write_file`, so each probe file is one `run_shell_command` call under `noclobber`, closed by a heredoc word made fresh for that write, inside its `mktemp -d` directory (or a second `mktemp -d` under `PROBE_DIR`, after `git check-ignore`). App, charter or task text enters a probe only as an escaped string literal or encoded. Every probe file and directory is removed at cleanup.
- **What it refuses.** A `PROBE_HARNESS` line that does not begin its line, sits after untrusted text, or is one of two (even identical ones), and any such line in charter, task or app text. A probe never reads a credential file and never forges a session or cookie against a running server. What a harness shows is server-side behaviour, never a rendered view, so a charter that needs one still ends `no_observation_surface`.
- **What Gemini CLI adds.** `policies/explorer.toml` judges the harness command and the probe writes like any other shell call, and each call prompts interactively and is denied headless by default; a refused call is recorded, never rephrased around. The probe write needs a POSIX shell, so on PowerShell the session runs without the harness. A harness probe spends at least three tool calls (write, run, remove) against the same ceiling and `max_turns: 60`, so a harness-heavy session reaches its tool-call ceiling sooner.
- **What you get back.** `session_sheet.surfaces_used` lists which of `http`, `harness`, `browser` and `source` the session observed through.

## Tool names (porting)

The skill and agent bodies reference Gemini CLI tool names directly. When porting prompts that originated on another platform (the upstream Claude Code plugin, or the Codex/Copilot/opencode ports), use these equivalents:

| Other-platform reference | Gemini Tool |
|--------------------------|-------------|
| `Read` | `read_file` |
| `Grep` | `grep_search` |
| `Glob` | `glob` |
| `Bash` | `run_shell_command` |
| `Edit` | `replace` |
| `Write` | `write_file` |
| `WebFetch` | `web_fetch` |
| `list directory` | `list_directory` |

The mapping is for translating prose, not a tool grant: the `explorer` agent deliberately holds no `web_fetch`.

## How this relates to `stride-gemini`

[`stride-gemini`](https://github.com/cheezy/stride-gemini) covers the Stride **task lifecycle** (claiming, hook execution, completion), and [`stride-gemini-ideation`](https://github.com/cheezy/stride-gemini-ideation) covers turning a fuzzy idea into a requirements doc. This extension covers **exploratory testing** — discovering the risks and bugs that scripted checks miss. A typical loop ships a feature with `stride-gemini`, then explores it here before calling it done.

## Sources & attribution

This extension packages **established exploratory-testing practice** — the accumulated craft of the context-driven testing community — into a form a Gemini CLI agent can apply. It invents no new method; it stands on decades of published work. The primary source is exploratory testing as a discipline: test design, execution, learning, and steering happening together, a framing owed to **Cem Kaner**, who coined the term. Specific models this extension leans on, with credit:

- **Session-Based Test Management (SBTM)** and the **PROOF** debrief mnemonic — **James Bach** and **Jonathan Bach**. The session sheet, Task Breakdown Metrics, and time-boxed session discipline in the `session` skill derive from SBTM.
- **Tours** — **James Whittaker** (*Exploratory Software Testing*). The tours grouped by tourist district in the `heuristics` skill are his.
- **Heuristic Test Strategy Model (HTSM)** — **James Bach**. The SFDIPOT coverage lens (in `chartering`) and the quality-criteria checklist (in `oracles`) come from the HTSM.
- **Bug advocacy and RIMGEA** — **Cem Kaner**. The Replicate / Isolate / Maximize / Generalize / Externalize / And-say-it-clearly follow-through in the `bug-advocacy` skill, and the principle that severity is a property of the failure rather than a scheduling decision, are his.

Where these skills quote or paraphrase, they use short, fair-use snippets and point back to the original work. Please consult the primary sources for the full treatment.

## License

MIT — see [LICENSE](LICENSE).
