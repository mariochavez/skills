---
name: audit-roda-security
description: >
  Audits the security of a Roda/Rack app on standalone ActiveRecord (no Rails): a PR, a merge, a
  branch or the pending diff, against the project's own security rules and a catalog of checks.
  Use when asked to "audit security", review a PR or branch for security, or check auth; and
  before finishing any change to sign-in, sessions, tokens, routes, config.ru, Rack::Attack,
  migrations or logging in a Roda app.
---

# Roda Security Auditor

Find the security defects a change adds or exposes, and prove each one, in a Rack app where no
framework fills in the defaults: Roda plugins, standalone ActiveRecord, hand-wired middleware.
For a Rails app, use a Rails auditor instead.

## Principles

- **The project's rules come first.** Its instruction file or memory store holds rules it set for
  itself. Check those before the catalog, and never relax one in a finding.
- **Read the gem, never recall it.** Plugin defaults, option names and the request methods a check
  covers come from the installed source (`bundle exec gem contents <gem>`), with the line cited.
  A Roda default that nobody set is a finding waiting to happen.
- **Price the attack.** "Brute-forceable" is not a finding. "25 guesses per 3 minutes per account
  from a botnet, about 3.6% per day" is.
- **Order is security.** In Rack and Roda, what runs before what (middleware, CSRF checks, mounted
  branches, the user check) decides who is protected. Trace the real order.
- **One-time means one row changed.** Anything used once is claimed with a conditional UPDATE whose
  row count is checked.
- **Report, then fix.** An audit changes no code until the user picks the fixes.

## Process

1. **Scope.** Pin the target first: record `git rev-parse <target>` and audit that SHA
   (`git diff <base>...<sha>`). A branch can be rebased under you; if it moves, say so in the report.
   The target can be a PR (`gh pr diff`), a merge (`<merge>^1..<merge>`), a branch or the working
   tree. Read every changed file under `app/`, `lib/`, `config/`, `db/` and `config.ru`. Note the
   app's concurrency model (processes, threads, reactor yields): it decides which races are live.
2. **Project rules.** Find the project's security rules: a section of `CLAUDE.md`/`AGENTS.md`, a
   file it names, or memory ids it says to fetch (through the memory tool it names). Cite both the
   id you were given and the version you actually read. If a write to those rules is still in
   flight, wait for it and read the result: auditing against the previous version misses the
   decisions that write records. Check every rule the diff touches. If it
   keeps pending security items keyed by trigger ("when webhooks land…"), list the items whose
   trigger this diff fires.
3. **Dependencies.** If `Gemfile.lock` changed, run `bundle install` first. For each plugin or gem
   the diff leans on, read the relevant source and note the file:line you relied on.
4. **Checks.** Use the index below to pick the sections the diff touches, and run them from
   `references/checks.md`.
5. **Gate.** Run the project's CI or test command and report the result as-is.
6. **Report.**
   - A header with:
     - the audited SHA;
     - the gate result;
     - the rules and pending items fetched (ids and versions);
     - the status of each pending item this diff fires.
   - Findings, most severe first:
     - **critical**: exploitable now without credentials;
     - **medium**: exploitable now, with a precondition an attacker can plausibly get;
     - **low**: latent (it needs a config or deployment change), or it only affects availability
       or usability;
     - **decision**: something only the user can rule on, such as a lock policy or who may see
       which personal data.
   - Each finding gives file:line, the scenario with numbers, and the fix.
   - Then the rules and checks that held, briefly, so the reader knows what was covered.
   - A clean audit is a valid result: say "no findings" plainly and still list what held.
7. **Record.** When the user agrees, new pending items and decisions go wherever the project keeps
   its rules, in the same place and format.

## Index

| The diff touches | Section in `references/checks.md` |
|---|---|
| `config.ru`, middleware, `route do`, a new mounted branch | 1. Request pipeline order |
| A route that changes state; roles, policies | 2. Authorization |
| Sign-in, sign-out, session cookie or rows | 3. Sessions |
| Any token: API, invitation, session, reset | 4. Tokens |
| OTP steps, recovery codes, invitations, anything used once | 5. One-time values |
| Counters, thresholds, any check-then-act | 5. One-time values and 6. Brute force |
| `Rack::Attack`, a lockout, failure counters, alerts | 6. Brute force |
| An exception to a lock (recovery codes, admin unlock), user-facing lock texts | 6. Brute force |
| Second-factor enrollment | 7. Second-factor enrollment |
| A migration or a new model attribute | 8. Data at rest |
| Logging, error handlers, a secret in a URL | 9. Logs |
| Views, raw ERB output | 10. Views |
| Security headers, CSP, cookies in production | 11. Headers |
| Audit logs, exports, member lists | 12. Personal data by role |
