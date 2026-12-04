---
name: audit-roda-security
description: >
  Security audit of a Roda/Rack app on standalone ActiveRecord (no Rails): a PR, merge, branch or
  diff, checked against the project's own rules and a catalog of checks. Use for "audit security",
  a security review, or a change to sign-in, sessions, tokens, routes, Rack::Attack, migrations or
  logging.
---

# Roda Security Auditor

Find the security defects a change adds or exposes, and prove each one, in a Rack app where no
framework fills in the defaults: Roda plugins, standalone ActiveRecord, hand-wired middleware.
Rails apps belong to a Rails auditor.

## Principles

- **Project rules first.** The rules the project set for itself are checked before the catalog,
  and every finding upholds them as written.
- **Read the gem.** Every plugin default, option and behavior you rely on comes from the installed
  source (`bundle exec gem contents <gem>`), cited by file:line. An unset Roda default is a
  finding waiting to happen.
- **Price the attack.** A finding states its odds: "25 guesses per 3 minutes per account from a
  botnet, about 3.6% per day".
- **Order is security.** What runs before what (middleware, CSRF checks, mounted branches, the
  user check) decides who is protected. Trace the real order.
- **One-time means one row changed.** Anything used once, or gated by a count, is decided by a
  conditional UPDATE and its row count.
- **Report, then fix.** The audit ends with a report; code changes wait for the user's pick.

## Process

1. **Scope.** Pin the target with `git rev-parse` and audit that SHA (`git diff <base>...<sha>`,
   `<merge>^1..<merge>`, `gh pr diff`). If the branch moves, say so. Read every changed file under
   `app/`, `lib/`, `config/`, `db/` and `config.ru`, and note the concurrency model (processes,
   threads, reactor yields): it decides which races are live.
2. **Project rules.** Read the rules the instruction file points to (a section, a file, or memory
   ids fetched through the memory tool it names), at their latest version, and cite the id and
   version read. Check each rule the diff touches, and list pending items whose trigger it fires.
3. **Dependencies.** After a `Gemfile.lock` change, run `bundle install` first.
4. **Checks.** Pick the sections the diff touches from the index, and run them from
   `references/checks.md`.
5. **Gate.** Run the project's CI and report its result as-is.
6. **Report.**
   - Header: audited SHA, gate result, rules read (ids and versions), status of each fired item.
   - Findings, most severe first, each with file:line, the scenario with numbers, and the fix:
     - **critical**: exploitable now without credentials;
     - **medium**: exploitable now, with a precondition an attacker can plausibly get;
     - **low**: latent (needs a config or deployment change), or availability and usability only;
     - **decision**: only the user can rule on it (a lock policy, who sees whose personal data).
   - What held, briefly, so the reader knows what was covered.
7. **Record.** Once the user agrees, new pending items and decisions go where the project keeps its
   rules, in the same format.

## Index

| The diff touches | Section in `references/checks.md` |
|---|---|
| `config.ru`, middleware, `route do`, a new mounted branch | 1. Request pipeline order |
| A route that changes state; roles, policies | 2. Authorization |
| Sign-in, sign-out, session cookie or rows | 3. Sessions |
| Any token: API, invitation, session, reset | 4. Tokens |
| OTP steps, recovery codes, invitations, check-then-act | 5. One-time values |
| Rack::Attack, failure counters, alerts, locks and their exceptions, lock texts | 6. Brute force |
| Second-factor enrollment | 7. Second-factor enrollment |
| A migration or a new model attribute | 8. Data at rest |
| Logging, error handlers, a secret in a URL | 9. Logs |
| Views, raw ERB output | 10. Views |
| Security headers, CSP, cookies in production | 11. Headers |
| Audit logs, exports, member lists | 12. Personal data by role |
