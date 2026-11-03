---
name: ai-workflow-review
description: Verify the AI workflow review items from ~/.claude and the project (no questions) and write an Excel file with answers, evidence and a tools inventory for the reviewer
argument-hint: "[optional: project path, default current directory]"
allowed-tools: Bash(git:*), Bash(ls:*), Bash(find:*), Bash(grep:*), Bash(cat:*), Bash(wc:*), Bash(stat:*), Bash(date:*), Bash(sort:*), Bash(uniq:*), Bash(claude plugin list:*), Bash(claude mcp list:*), Bash(which:*), Bash(python3:*), Read, Grep, Glob, Write
---

# AI workflow review: self-check export

Verify the "AI workflow review" items for the developer running this command, entirely from evidence on this machine (`~/.claude`, the project, git), and write one Excel file they can send to their reviewer. Target project: `$ARGUMENTS` (default: current working directory).

Rules:
- Never ask the user anything and never rely on what they would say. Every answer comes from data.
- Do not give a verdict, rating or flag. Record answers, evidence and confidence; the reviewer decides.
- Cite concrete evidence (path, commit, count, date) for every answer.
- Direct evidence gives a definite Yes/No. When only an indirect signal exists, answer from the proxy, label the method `Proxy` and say which signal. Use `No data` only when no signal exists at all (for example no transcripts).
- Privacy: from session transcripts compute counts, dates, sizes and tool/skill names only. Any text comparison (for example repeated prompts) runs locally and only the resulting count is recorded; never store or print conversation text.
- Read-only on the project, config and plugins. The only file you create is the Excel output.

Windows: "last week" = 7 days, "recent" = 30 days. Transcripts: `~/.claude/projects/<project path with / and . replaced by ->/*.jsonl`. Use the current project's folder; if it has fewer than 3 files in the last 30 days also scan all project folders and note that in the evidence. Parse the jsonl with a small python script (json per line: `type`, `timestamp`, `message.content[]` items with `type: tool_use`, `name`, `input`) rather than raw grep where counting matters.

## Step 1: Gather evidence (run independent commands in parallel)

**Call details**: Developer `git config user.name`; Projects = repo name from `git rev-parse --show-toplevel` plus remote; Review date = today.

**Setup (S1-S5)**
- S1: find `meanstack` in `~/.claude/plugins/installed_plugins.json` / `claude plugin list`. Compare installed version or gitCommitSha with the marketplace clone under `~/.claude/plugins/marketplaces/`; updated = matches head, or installed/updated within 30 days.
- S2: `CLAUDE.md` in the repo root, tracked (`git ls-files`), last commit date vs recent repo activity, and mentioned commands/paths still exist (`package.json`, Makefile, pyproject, file paths).
- S3: `docs/agents/` or equivalent config the skills read (`.claude/` settings, AGENTS.md pointers).
- S4: tracker defined: `docs/agents/issue-tracker.md`, tracker named in CLAUDE.md/AGENTS.md, or local tickets folder (`.scratch/`, `docs/issues/`, `tickets/`).
- S5: CLAUDE.md quality: length (flag over ~200 lines), has build/test/lint commands, project-specific conventions, links not pasted docs, no generic filler, no stale references. Yes only if short, specific and accurate.

**Workflow phases (P1-P5)**: tally Skill tool uses (`name == "Skill"`, `input.skill`) and slash commands (`<command-name>`) from last-week transcripts. Map by purpose, not exact name: P1 grill*/brainstorming; P2 to-spec/spec/prd/writing-plans; P3 to-tickets/issues/tasks; P4 implement/tdd/executing-plans; P5 code-review/requesting-code-review/review. Also accept artifacts as backup evidence (spec docs, ticket files, review comments in git). Record the skill used.

**Habits (H1-H5)**
- H1 explains workflow end to end → Yes if at least 3 phases (P1-P5) appear in recent sessions in order for the same feature/branch, or in the same session chain. Proxy.
- H2 used workflow on last week's tasks → at least one phase skill in a last-week session tied to real commits that week. Direct.
- H3 fresh sessions per task → median session size and count: many bounded sessions, few giant ones, `/clear` or handoff use = Yes. Direct.
- H4 proper agent loops → loops (`ralph`, `/loop`, ScheduleWakeup, iteration limits) with a stop condition in the prompt or config. If no loops were ever run, answer `N/A (no loops run)`. Direct.
- H5 tries new features/tools → anything new in the last 30 days: plugins, skills, MCP servers or agents added (mtimes under `~/.claude`, `installedAt` in installed_plugins.json) or first-time use in transcripts. Direct.

**Efficiency (E1-E10)** record the option text:

| Q | Options (worst to best) | Derive from |
|---|---|---|
| E1 | None / Under half / Most of it / All of it | share of last-week sessions that used any phase skill |
| E2 | On most tasks / Often / Sometimes / Rarely | proxy: share of user prompts that are near-duplicates of the previous prompt in the same session, plus interrupt markers |
| E3 | One big task / A few large tickets / Mostly small / Small, each fits one session | ticket files or last ~10 merged PRs / commits via `git log --shortstat`: small is under ~300 changed lines |
| E4 | Most of it / About half / Small edits / Little or none | proxy: for commits with a Claude co-author trailer or made right after Edit/Write tool use, how many are followed within 24h by human-only commits touching the same files |
| E5 | One long session for everything / Restart with no notes / Sometimes use handoff or notes / Fresh session per task, handoff when needed | session sizes and count, handoff skill/notes files |
| E6 | They don't / Manual check only / Tests sometimes / Tests plus review skill every time | test commands run in transcripts, CI config, review skill use per session |
| E7 | Review not run / Mostly ignored / Some fixed / All addressed before PR | after a review skill, are Edit/Write calls on the flagged files in the same session? none run = Review not run |
| E8 | Never / Rarely / Sometimes / Every time | `git log --format=%ad -- CLAUDE.md .claude/ docs/agents/` over 60 days, plus Edit calls on those files in transcripts |
| E9 | Keep retrying / Wait it out / Rephrase the prompt / Stop, cut scope, start a fresh session | proxy: interrupts, rewinds, `/clear`, `/compact`, and new session started soon after a long one |
| E10 | None or slower / Under 20% / 20 to 50% / Over 50% | proxy: merged commits/PRs per week in the last 60 days vs the 60 days before first Claude-assisted commit; if no earlier baseline exists, `No data` |

## Step 2: Inventory (one row per tool)

Discover everything installed or configured, then count real usage from transcripts in the last 30 days.

| Type | Where to find it | Used count from |
|---|---|---|
| Plugin | `~/.claude/plugins/installed_plugins.json` | sum of its skill/command uses |
| Skill (user) | `~/.claude/skills/*/SKILL.md` | `Skill` tool uses |
| Skill (project) | `.claude/skills/*/SKILL.md` | `Skill` tool uses |
| Skill (plugin / external) | plugin cache skills dirs; mark `External` when the source is not the user's own, `MeanStack` for the meanstack plugin | `Skill` tool uses (`plugin:skill`) |
| Command | `~/.claude/commands`, `.claude/commands`, plugin commands | `<command-name>` occurrences |
| MCP server | `.mcp.json`, `~/.claude.json`, plugin `.mcp.json`, `claude mcp list` | tool names `mcp__<server>__*` |
| Agent / subagent | `~/.claude/agents`, `.claude/agents`, plugin agents | Task/Agent `subagent_type` |
| Rule | `CLAUDE.md` (user + project + nested), `.claude/rules/*` | n/a (set Used to `n/a`) |
| Hook | `hooks` in settings files | n/a |

For each row record: Type, Name, Source (`user`, `project`, plugin name, or `External`), Scope (`global`/`project`), Use case (one short line taken from the frontmatter `description` or the first sentence of the file; keep it under 120 characters), Used (30d), Used (7d), Last used (date, or `Never`). Sort by Type then Used (30d) descending. Include unused items; `0` / `Never` is useful information for the reviewer.

## Step 3: Write the Excel file

Build `ai-workflow-review-<developer-slug>-<YYYY-MM-DD>.xlsx` in the project root with Python and openpyxl. If `python3 -c "import openpyxl"` fails, install it into a temp directory (`python3 -m pip install -q --target <tmpdir>/pylib openpyxl`, then add that directory to `sys.path`; a venv may be unavailable); never install globally.

**Sheet "Review"**: header row + one data row with columns:
`Review date, Developer, Projects, S1 MeanStack plugin installed and updated, S2 CLAUDE.md committed and current, S3 Repo set up for skills (docs/agents or equivalent), S4 Issue tracking defined (any tracker or local), S5 CLAUDE.md quality, P1 Grilling, P1 skill used, P2 Spec, P2 skill used, P3 Tickets, P3 skill used, P4 Implement, P4 skill used, P5 Code review, P5 skill used, H1 Explains workflow end to end, H2 Used workflow on last week's tasks, H3 Starts fresh sessions per task, H4 Uses proper agent loops (e.g. Ralph Wiggum), H5 Tries new AI features and tools, Third-party skills used, Custom skills created, MCP servers used, Agents used, E1 Full workflow share, E2 Prompt retries, E3 Ticket size, E4 Hand rewrites, E5 Context across sessions, E6 Checking AI code, E7 Review findings, E8 Updates CLAUDE.md or skills, E9 Handling loops, E10 Time saved, Items with direct evidence, Items from proxy signals, Items with no data, Generated at`

Cells hold `Yes`, `No`, `N/A (reason)`, `No data`, or for E items the option text. The three count columns are numbers.

**Sheet "Evidence"**: one row per item (S, P, H, E): `ID | Item | Answer | Method (Direct or Proxy or No data) | Confidence (High, Medium, Low) | Evidence`. Evidence names the concrete finding and, for proxies, the signal used and its numbers.

**Sheet "Inventory"**: the table from Step 2 with columns `Type | Name | Source | Scope | Use case | Used (30d) | Used (7d) | Last used`. Add an auto-filter and group-friendly sorting.

**Formatting**: bold frozen header on every sheet, wrapped text, sensible widths. Shade `Proxy` rows light blue and `No data` rows light yellow on "Evidence" and the matching cells on "Review" so the reviewer sees what rests on weaker signals.

## Step 4: Report

Reply with only the file path and one line: counts of items verified directly, from proxy signals, and with no data, plus the number of inventory rows. No verdict, no recommendations, no questions.
