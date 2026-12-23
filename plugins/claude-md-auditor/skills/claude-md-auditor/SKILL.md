---
name: claude-md-auditor
description: Audit, optimize, and maintain CLAUDE.md (or AGENTS.md) instruction files for AI coding agents. Use this skill whenever the user wants to review, trim, or improve a CLAUDE.md or AGENTS.md file, asks whether their instruction file is too long, wants to reduce token usage in their AI context, wants to re-check their instructions after a model upgrade, or says something like "review my CLAUDE.md", "optimize my agent instructions", "my context file is getting bloated", or "help me clean up CLAUDE.md". Also triggers when the user pastes a CLAUDE.md and asks what to cut or improve.
---

# CLAUDE.md Auditor

This skill helps review and optimize CLAUDE.md (or AGENTS.md) files — the instruction files that AI coding agents read at the start of every session. The goal is to maximize **behavioral signal per token**: every line should change how the agent acts, not just describe the project.

## Why this matters

CLAUDE.md content is injected between the system prompt and the first user message on **every single request**. The file sits at the apex of a leverage cascade: a bad instruction multiplies through every plan, every implementation, and every line of code. It fails in two opposite ways, and an audit looks for both:

- **Diluted.** Descriptive or generic lines spread the agent's attention. Context files can *reduce* agent success rates while raising token costs by 20%+ when they are bloated, and Claude Code wraps CLAUDE.md with a note that it "may or may not be relevant", so a bloated file gets skimmed.
- **Over-applied.** Current models follow instructions closely. A rule written to push an older model (`IMPORTANT`, `NEVER`, a step-by-step script, a patch for a mistake the model no longer makes) now gets applied in places it was never meant for. Lines like this were written for a model, so they need re-auditing when the model changes.

## Audit Targets

### Size is a symptom, not the verdict — judge the class mix

There is no line count that makes a file bad. A 7,000-token file of project
constraints, each tied to a real incident, is correct and must not be gutted; a
2,000-token file of tech-stack tables and architecture tours is bloat. **Measure
first, then classify (Step 2), and let the mix decide.** Report size as context,
never as the finding.

- **Measured size:** in Claude Code, `/context` shows how much space the memory
  files really take. Ask the user for that output, or tell them to run it. Without
  it, estimate ~1 token per 4 characters and say it is an estimate.
- **The one mechanical threshold:** Claude Code warns when a single memory file
  exceeds ~5% of the model's context window in characters, floor ~40,000 chars.
  State which files trip it before and after your proposed cuts.
- **Prose paragraphs:** a block of 3+ lines of flowing prose is a candidate for
  compression — *unless* it is the "why" behind a rule. Narrative that explains
  why a bug happened is what stops someone re-introducing it; a rule stripped of
  its reason gets overruled by the next person who thinks they know better, and
  applied too widely by the agent.
- **Red flag that beats any line count:** the same guidance appearing in two
  loaded files, or a section that describes rather than directs.

### The two questions for every section

1. **"Does this change what the agent does, or does it describe what the project is?"**
   Behavioral → candidate to keep. Descriptive → cut or move to a referenced doc.
2. **The no-op test: "If this line were deleted, would the agent's output change?"**
   If the agent would do the same thing from the code and its own defaults, the
   line is a no-op and goes, however correct it is.

The file should hold only what the agent cannot see from the code: a legacy
service still reached indirectly, the exact command that runs the tests, a
constraint whose violation looks fine in review.

---

## Audit Process

### Step 0: Audit the whole cascade, never one file

A single-file audit misses the two highest-value findings. Before measuring, list
everything that loads and note *when* each loads:

| File | Loads |
|------|-------|
| `~/.claude/CLAUDE.md` | **every session in every project** |
| `CLAUDE.local.md` | every session in this project (gitignored) |
| `CLAUDE.md` / `.claude/CLAUDE.md` | every session in this project |
| `<subdir>/CLAUDE.md`, `.claude/rules/*.md` with `paths:` | only when working on matching files |
| `.claude/skills/*/SKILL.md`, `~/.claude/skills/*/SKILL.md` | on invocation (description stays resident) |
| `.claude/agents/*.md`, `~/.claude/agents/*.md` | on delegation (description stays resident) |

Then check five things the per-file pass cannot see:

1. **Scope fit.** Is content in an always-everywhere file actually specific to one
   repo? A project guide sitting in `~/.claude/CLAUDE.md` taxes every unrelated
   project. Move it to that repo — and if the repo has no CLAUDE.md, that is the
   finding.
2. **Duplication against lazy skills.** Every instruction should have one source
   of truth. Guidance that already lives in a skill may not need to be resident.
   Weigh it against the safety-net rule below.
3. **Contradictions between loaded files.** These are the most damaging defect an
   audit can find, and they are invisible file-by-file: a skill saying
   `zsh -l -c 'bin/ci'` while CLAUDE.md says that shell is broken, or a skill
   saying "wait for CI" while the project disabled CI. Quote both sides. The more
   specific and more recently maintained file normally wins; confirm with the user
   rather than resolving it yourself.
4. **Resident descriptions.** A model-invoked skill or subagent pays for its
   description on every request and gives the agent one more option to weigh.
   Flag descriptions that run to a paragraph, and skills that only the user ever
   starts (a release, a deploy): those can be user-invoked
   (`disable-model-invocation: true`) and cost nothing until called.
5. **Key rules that reach the agent only by relay.** Where several agents work
   together, a rule that lives only in an orchestrator's prompt, or that one agent
   is expected to pass to another, is not loaded for the agent that needs it.
   Put it in a file that agent loads. The same setups are where a line such as
   "weigh another agent's objection on its merits before you stop for it" earns
   its place, because current models tend to defer to other agents.

### Step 1: Measure
Report lines and tokens for each loaded file upfront, and say whether the token
figure is measured (`/context`) or estimated.

### Step 2: Classify every section

Go through each section and classify it as one of:

| Type | Description | Action |
|------|-------------|--------|
| 🟢 **Critical behavioral** | Project constraints that cause bugs or security issues if violated, non-obvious gotchas, lessons from failures that are facts about this codebase | Keep, protect |
| 🟣 **Hard rule** | A "never" or "always" that must not be broken even once | Keep one plain sentence, and propose enforcement (see "Hard rules") |
| 🟡 **Useful but verbose** | Correct content but too wordy, prose where a table would do | Compress the wording, keep the reason |
| 🟤 **Procedure** | Step-by-step instructions for how to do a task | Replace with the goal and the way to check it, or move a real procedure to a skill |
| 🔶 **Working-style tuning** | How much to test, how far to go beyond the request, when to report progress | Keep while it fits the model in use; label it with that model; retest on upgrade |
| ⚪ **Tool-checkable** | Formatting, lint, naming, anything a tool can verify | Set up the linter, hook or CI check, then cut |
| ⚫ **Model patch** | A fix for how the agent itself once misbehaved, or a nudge like "think hard" | Retest; cut if the mistake does not come back |
| 🔴 **Descriptive bloat** | Project description, tech stack list, folder structure, philosophy | Cut or move to referenced doc |
| 🔵 **Human docs** | Readable explanations, "why OKLCH is good", onboarding text | Cut (belongs in README or docs/) |
| 🟠 **Inferrable** | Patterns the agent can discover from the codebase itself | Cut |

**Telling 🟢 from ⚫.** Both look like "a lesson from a past failure". Ask whether
the failure would also catch a competent engineer who is new to this codebase.

- Yes → it is a fact about the project (money in integer cents, the non-standard
  Tailwind folder, the MCP server that silently uses the wrong project). Protect it.
- No, it is about how the agent behaved (stopped early, skipped the tests, added
  comments everywhere, created files nobody asked for) → it was written for a
  model that may no longer be the one running. Mark it **retest**: remove the
  line, run a task that used to trigger the mistake, and restore it only if the
  mistake comes back. Never delete these silently; list them for the user.

Effort nudges ("think hard", "be thorough", "take your time") are ⚫ with no
retest needed: effort is set with the effort level now, so cut them. So are old
writing rules meant to save tokens ("sacrifice grammar", "be extremely concise",
"no preamble"): they make a current model's replies hard to read.

**Telling ⚫ from 🔶.** A model patch corrects a mistake. A working-style line
states how the user wants the work done, and it is theirs to keep:

- how much to check ("Run the tests for what you changed, once, and the full
  suite once at the end. For a migration or a bug that is hard to reproduce,
  check as much as you need to.")
- how far to go ("Do what I asked. List other work worth doing at the end and
  leave it alone.")
- when to report ("Give a short update when you start a major part, change the
  plan, or launch something slow.")

These lines are tuned to a model all the same. One model checks too little by
default and the next checks more and takes longer, so a cap written for one can
be wrong for its successor, and effort levels do not carry over between models
either. Keep 🔶 lines together under one heading that names the model they were
tuned for, so the next audit knows what to retest. Where a file has none and the
user complains that the agent is slow, over-eager or silent, propose them.

### Step 3: Rewrite what stays

A kept line is not finished until it reads the way a current model follows best:

- **A plain sentence, without all-caps emphasis.** `IMPORTANT`, `MUST`, `NEVER`
  in capitals make the agent apply the rule too widely. Keep the rule and drop
  the shouting.
- **A scope and a reason.** "In X, do Y, because Z." The reason tells the agent
  where the rule stops.
- **The target behavior, not only the prohibition.** Naming what not to do makes
  the banned thing more prominent. Say what to do instead. Keep a prohibition
  when the banned action is the whole point; then it is a hard rule.
- **A leading word where one exists.** A short, widely understood term ("vertical
  slice", "passwordless") carries more than a paragraph that describes it.
- **One place per concept.** Keep a rule, its reason and its caveats under one
  heading, so the agent never meets half of it.

```
# BEFORE
IMPORTANT: ALWAYS use Current.user. NEVER query models directly!

# AFTER
Scope queries to `Current.user` in controllers, because an unscoped query
returns other accounts' records. Jobs receive the user as an argument.
```

### Step 4: Produce the audit report

Use this structure, leaving out any heading that has no entries:

```
## CLAUDE.md Audit Report

**Current:** X lines / ~Y tokens (measured | estimated)
**After proposed changes:** Z lines / ~W tokens

### Contradictions and scope problems
[both sides quoted] — which file should win, for the user to confirm

### 🔴 Cut these sections (saves ~N lines)
[section name] — reason

### 🟣 Hard rules to enforce
[rule] — deny rule | hook | CI check, and the sentence that stays

### 🟤 ⚪ Move out of CLAUDE.md
[section name] — to a skill | linter | hook

### ⚫ Retest these
[line] — the mistake it patched, and a task that would show whether it returns

### 🔶 Working-style lines
[line] — keep | propose, and the model it is tuned for

### 🟡 Compress or reword these sections (saves ~N lines)
[section name] — current vs. rewritten version side-by-side

### 🟢 Keep these sections
[section name] — why it earns its place

### Recommended rewrite
[full rewritten file if feasible, or most impactful changes if very long]
```

### Step 5: Offer the rewrite

Always offer to produce the full revised file. For files under 200 lines, produce it. For longer files, produce the most impactful sections.

Propose settings, hooks and CI checks in the report; create them only when the
user asks, because they change what the agent is allowed to do.

In Claude Code, also point the user to `/doctor prompt-audit`, which checks
CLAUDE.md and skills against the model they are running and changes nothing
until told to. It is worth rerunning, with this audit, after each model upgrade.
This audit adds what that pass does not look at: the cascade, contradictions
between loaded files, and index rows.

---

## What earns its place in CLAUDE.md

These categories justify tokens:

**Non-obvious constraints that cause bugs if violated**
- Money as integer cents (not floats) — the agent will use floats otherwise
- Scope queries to `Current.user` — security issue if missed
- `status: :see_other` required for Turbo Morph actions — non-obvious Rails behavior

**Project-specific tool setup with non-obvious gotchas**
- MCP server: must call `switch_project` first or it silently uses wrong project
- Tailwind file location being non-standard (`tailwind/` not `stylesheets/`)
- Wrap `execute_ruby` output in `puts` or get an empty response

**The exact commands**
- The command that runs the tests, the linter, the app. The agent cannot guess
  `mise exec -- bin/ci` from the code.
- The way to check a result: the score, the failing test, the number to beat.
  A goal with a check lets the agent choose its own steps.

**Workflow gates that prevent wasted effort**
- "Plan before coding — present plan, wait for approval"
- "Ask which branch at session start"
- "Run `bin/ci` before committing"
- A gate is one sentence that says when to stop or check. The steps that follow
  it are a procedure and are judged as one (Step 2).

**Anti-patterns that are facts about this project**
- Each one represents a bug that happened here and would happen again to anyone
- Never remove these without understanding the original failure

**Cross-tool references via progressive disclosure**
- `docs/ARCHITECTURE.md` — "read when adding features"
- This pattern lets CLAUDE.md stay lean while preserving deep knowledge
- But see "Index rows" below — a pointer table only stays cheap if the rows stay short

**Safety rules stay resident even when they're duplicated**
- Never migrate a "never do X" prohibition, a destructive-command gate, or a
  workflow gate into a lazy skill. A rule that isn't loaded when it matters is
  worse than no rule, because the file implies coverage it doesn't have.
- Duplication between CLAUDE.md and a lazy skill is therefore sometimes *correct*.
  Flag it as a deliberate safety net, not as bloat — and check the two copies say
  the same thing (Step 0.3).
- Resident is not the same as enforced. See "Hard rules".

---

## Hard rules: a sentence is not a guarantee

A "never" or "always" in CLAUDE.md is still up to the model, and so is a skill.
For each hard rule, ask: **if the agent gets this wrong once, can it be taken
back?** If not, the rule needs something outside the model to hold it.

| Rule shape | Enforce with |
|------------|--------------|
| Never read or edit a file (`.env`, credentials, acceptance tests) | `permissions.deny` in `.claude/settings.json` |
| Never run a command that cannot be undone (`git reset --hard`, `npm publish`, merging a PR) | `permissions.deny`; it is checked before anything else |
| Something has to happen before the agent stops or commits (run the checks, no AI attribution in the commit message) | A hook (`Stop`, `PreToolUse`) or a git hook |
| Must hold for merged code (formatting, lint, tests pass) | Linter, formatter, CI check |
| Needs judgment (scope queries to the current user, money in cents) | Stays a sentence with its reason; add a test or lint rule if one can express it |

- Keep one plain sentence in CLAUDE.md as well. The agent plans better when it
  knows the rule exists, and auto mode's classifier reads the file too.
- A Bash deny rule matches the command text only, so `git checkout -- *` does
  not stop `git checkout .` or a `sh -c` wrapper. Where that gap matters, say so
  and prefer a hook or a CI check.
- Once a linter, formatter or hook covers a rule completely, the CLAUDE.md copy
  of a formatting or style rule is a no-op and can go.

---

## What gets cut or moved

**Project description / philosophy**
```
# BEFORE (cut this)
Resto is a personal finance app based on the Kakeibo method. "Resto" means 
"remainder" in Spanish — what's left after expenses. Philosophy: Reflection 
over prediction. No complex categories, no forecasting anxiety.

# AFTER (one line max, or nothing)
Resto — Rails 8.1 personal finance app (Kakeibo method). Bilingual (es/en).
```

**Standard tech stack listings and folder tours**
The agent reads the Gemfile and the tree, and a written copy goes out of date. Don't list Rails, Hotwire, Tailwind, Chart.js, SQLite — the agent will find them. Only list **non-obvious** stack choices:
```
# BEFORE (too much)
| Framework | Rails 8.1 |
| Frontend | Hotwire (Turbo + Stimulus) |
| Styling | Tailwind CSS 4 |
| Database | SQLite + Solid Queue/Cache/Cable |
| Auth | Passwordless (email verification codes) |
| Charts | Chart.js |
| Deploy | Kamal 2 |

# AFTER (keep only non-obvious)
- Auth: Passwordless email codes (no passwords, no Devise)
- DB: SQLite + Solid Queue/Cache/Cable (not Redis/Sidekiq)
- Money: integer cents only (see Critical Rules)
```

**Conceptual explanations inside instructions**
```
# BEFORE
OKLCH format: oklch(lightness chroma hue) — perceptually uniform, better 
for palettes. Use generated utilities: bg-resto-400, text-success

# AFTER
Colors: OKLCH format in @theme → use semantic utilities (bg-resto-400, text-success)
```

**Patterns the agent gets right from context**
If you've never seen the agent make a mistake with Rails strong params syntax, don't document correct strong params syntax. Trust the model's training; reserve CLAUDE.md for what it gets *wrong* in *your* codebase.

**Step-by-step procedures**
The agent can choose the steps when it knows the goal, and a script gets followed
even where it does not fit. Keep the goal and any gate; move a real procedure
(a release, a deploy, a data migration) to a skill.
```
# BEFORE (9 lines)
## Adding a feature
1. Create a branch from main
2. Write the migration
3. Write the model and its tests
...
9. Open a PR

# AFTER (2 lines)
Present a plan and wait for approval before coding.
Run `mise exec -- bin/ci` before committing; a feature is done when it passes.
```

**Sediment**
Lines added one at a time after one bad session, by different people, each
reasonable alone. Look for rules that repeat each other in different words, rules
about an edge case that no longer exists, and model patches (Step 2). Merge,
retest or cut.

**Index rows that grew into summaries** (the most common late-stage bloat)

An index exists to *route*: it must carry enough to pick the right target and not
one word more. The moment a row is long enough to **answer** the question, it has
stopped being a pointer and become a second, drifting copy of its target — paid
for on every request, while the real document goes unread.

Budget: `id or path` + `label` + a hook of **≤15 words**. One line per row.

```
# BEFORE (one row, 780 chars — and there are 22 of them)
| **Execution canonical — the process (remote-only, sweep → build worktree→branch→PR
→ iterate → ship), THE reference for build/execution work; the ONE `Executable` stack
shared by FeatureSpec + Issue (differ by FK), multi-signal turns + task checklist,
server-side reparse, the remote two-plane (claim→run→stream adaptive poll,
lease/heartbeat), rich build recovery** | **1310** |

# AFTER (one row, 78 chars)
| Execution — the shared `Executable` build stack (worktree → branch → PR) | 1310 |
```

State the trade-off when you propose this: the long rows sometimes let the agent
answer without opening the target. After compression it must actually go read it —
which is the intended flow if the file says "search memory/docs first", and a real
behavior change if it doesn't.

**Long tool reference tables** (move to referenced doc)
Extensive tool invocation examples belong in `docs/DEVELOPMENT.md`, not the root instruction file. Keep only the critical gotcha and a pointer:
```
# BEFORE (20 lines of tool examples)
| Project overview | execute_tool tool_name: "project_info" |
| Analyze models | execute_tool tool_name: "analyze_models"... |
...

# AFTER (3 lines)
### Rails MCP Server
Call switch_project first: railsMcpServer:switch_project project_name: "X"
Full tool reference → docs/DEVELOPMENT.md
```

---

## Compression patterns

Compress the wording, never the reason or the scope.

Convert prose → table: multi-sentence descriptions become one row
Convert table → one-liner: 2-column tables with obvious values become `key: value` inline
Remove columns that restate the obvious: keep a "Why" column when it holds the reason a rule exists
Merge related rules: Two related anti-patterns can share a row
Swap a description for its leading word: "build one thin end-to-end path first" → "vertical slice"

**Aggressive one-liner compression** (for preferences and defaults, where no reason is lost):
```
# BEFORE (4 lines)
### Turbo Preference
1. Default: Full page + Turbo Morph
2. Frames: Only for inline edit, modals  
3. Streams: Multi-element updates

# AFTER (1 line)
Turbo: default to Morph full-page; Frames only for inline edits/modals; Streams for multi-element updates.
```

---

## Project-specific heuristics

When the file under audit belongs to one of Mac's Rails projects, read
`references/mac-rails-projects.md` before classifying. It lists which stack
choices are inferrable, which toolchain rules are non-obvious, and which rules
are safety-class in those projects.

---

## Output format

When producing the revised file:
1. Show the audit report first (measurements, what's cut and why)
2. Show the full revised file in a code block
3. End with: `Before: X lines / After: Y lines / Savings: Z%`

If the user just wants the revised file without explanation, provide it directly.
