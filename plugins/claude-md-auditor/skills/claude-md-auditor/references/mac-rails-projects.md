# Mac's Rails project patterns

Mac's projects share a common structure. When auditing his CLAUDE.md files, apply these project-specific heuristics on top of the general classification in `SKILL.md`.

**Standard stack (inferrable, don't document)**
- Rails 8.1, Hotwire, Tailwind CSS 4, SQLite, Solid trio, Kamal 2 — agent discovers from the Gemfile
- Standard maquina_components UI patterns — owned by the `maquina-ui-standards`
  agent; Ruby/Rails structure by `rails-simplifier`, Stimulus by `better-stimulus`.
  If a rule belongs to one of those agents, cut it from CLAUDE.md and point at the agent.

**Toolchain (non-obvious, keep — and keep consistent across files)**
- Commands run through **mise** (`mise exec -- bin/ci`); a `zsh -l -c` wrapper falls
  back to system Ruby and breaks bundler. Any file still saying `zsh -l -c` is a
  contradiction to fix, not a style difference.
- Where CI is local-only (`bin/ci` + `gh signoff`, GitHub Actions off), "wait for CI"
  in any loaded file is actively wrong — it makes the agent block forever.
- No AI attribution in commits — safety-class rule, always resident, never migrated.
  It is also a hard rule a tool can hold: propose a `commit-msg` git hook that
  rejects the attribution lines.

**Non-obvious, worth keeping**
- Any passwordless auth setup (not Devise — agent will assume Devise)
- Any non-standard file locations (e.g., `tailwind/` vs `stylesheets/`)
- Money as integer cents — always worth keeping, always causes float bugs
- `Current.user` scoping — always keep, security-critical
- MCP `switch_project` requirement — keep, causes silent failures if missed
- I18n requirement when app is bilingual — keep

**Fizzy / Recuerd0 tool integrations**
- Keep tool invocation shortcuts, but compress the examples table into a pointer to docs
- The "workspace is pre-configured" note is worth 1 line — keep

**Session workflow**
- "Ask which branch at session start", "present a plan and wait for approval" and
  "run `bin/ci` before committing" are gates — keep each as one plain sentence.
- The development cycle around them is a procedure. Keep it only as far as it
  states the goal; if it runs to more than a few steps, move it to a skill.
- `bin/ci` before committing is a candidate for a hook, since local-only CI means
  nothing else will catch a skipped run.

**Progressive disclosure index**
- The `docs/` and memory-id tables are the right pattern — keep them, but enforce the
  ≤15-word row budget. These tables are exactly where bloat accumulates unnoticed,
  because every individual row addition looks reasonable.
