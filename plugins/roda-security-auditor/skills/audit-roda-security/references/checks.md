# Checks

Each section says what to read, what goes wrong and how to prove it. Run only the sections the diff
touches. Every claim about a gem's behavior cites the installed source.

## 1. Request pipeline order

**Read:** `config.ru` top to bottom, then the main `route do |r|` block.

- Security-header middleware must be **outermost**. Roda plugins miss responses built with `r.halt`
  and a CSRF plugin's empty 403, so headers set inside Roda don't reach every response.
- `Rack::MethodOverride` goes **before** `Rack::Attack`, or throttles see POST where the app sees
  DELETE/PATCH.
- In the route block, the safe order is:
  1. static files and health check;
  2. `check_host_authorization!` (`host_authorization` plugin);
  3. branches that authenticate without the cookie (bearer API, signed webhooks);
  4. `check_sec_fetch_site!` and/or `check_csrf!`;
  5. public branches (sign-in, setup, invitation links);
  6. the user check (`require_user!` or equivalent);
  7. everything else.
- A branch mounted **before** the CSRF checks must authenticate with something a browser can't
  send cross-site (a bearer header, an HMAC signature), and must never read the session.
- `sec_fetch_site_csrf`: read `check_request_methods` (GET/HEAD are not checked) and the allowed
  values (`same-origin` only by default; `allow_missing`, `allow_same_site` and `allow_none` widen
  them). With `allow_missing: true`, a `route_csrf` token check must run when the header is absent.
- `route_csrf`: `csrf_failure` defaults to `:raise` (a 500). Expect `:empty_403` or a handler.

**Prove:** a test posts with `Sec-Fetch-Site: cross-site` (403), without the header and without
a token (403), and with a valid token (passes).

## 2. Authorization

- No state change on GET that another origin could trigger and that matters to someone else, such
  as recording an audit event (a cross-site `<img>` can do it). Lazy creation scoped to the
  caller's own session (generating its enrollment secret) is fine.
- Every mutating route calls the policy check with the subject when ownership matters (a
  maintainer may revoke only their own token).
- A **public** branch that also hosts privileged actions (an invitation link plus the owner's
  create/revoke on the same prefix) must run the user check and the policy check itself, before
  the privileged routes.
- Find the record first, then authorize against it: `find_by(id:)` then `authorize!(:x, record)`.
  Answer 404 for what the user must not know exists.
- Role changes: who can grant what, whether anyone can become the owner, whether someone can act
  on themselves, and what a unique index enforces (a single owner).

## 3. Sessions

- **Roda `sessions` defaults:** `max_seconds` 30 days and `max_idle_seconds` 7 days (read
  `plugins/sessions.rb`). If the app keeps its own session rows with other limits, set both options
  explicitly. Setting `max_idle_seconds: nil` disables Roda's idle check, so the row decides. An
  unnoticed default silently overrides the documented limit.
- Session rows: an idle limit **and** an absolute lifetime; expired rows deleted on lookup;
  sessions of a removed user refused.
- **Fixation:** the cookie is cleared and a fresh token issued at every auth step (password, second
  factor, sign-out). Prove that the old token no longer finds a row.
- **Roda's `session.clear` keeps the old cookie's `created_at`.** Only `clear_session` deletes it
  (read both in `plugins/sessions.rb`). Use `clear_session` at every auth step, or `max_seconds`
  counts from the first cookie the browser ever got, not from sign-in. Prove it: sign in with a
  29-day-old cookie and still be signed in on day 31.
- Cookie: in production `__Host-` prefix, Secure, HttpOnly, SameSite=Lax or Strict, path `/`, no
  Domain. A secret derived to full entropy for the cipher key.
- "Sign out everywhere" deletes every row of the user.

## 4. Tokens

- Stored only as a digest: an HMAC with a key derived from the app secret (a stolen database alone
  can't test guesses), or a slow hash. Never plaintext, never reversible encryption.
- Looked up by digest and compared in constant time.
- At least 128 bits of randomness. A visible prefix (`xyz_pat_`) is fine and helps scrubbing.
- Shown once: through the flash (it must live in an encrypted cookie) or the create response,
  with the page kept out of Turbo's cache (`turbo-cache-control: no-cache`).
- Revocation and expiry checked in the lookup scope, not after it.

## 5. One-time values

OTP time steps, recovery codes, invitation acceptances, password-reset tokens:

- **Claim with one conditional UPDATE and check the row count:**
  `where(id:, used_at: nil).update_all(used_at: now) == 1`.
  Find-then-`update!` lets two racing requests both succeed.
- **Check-then-act is a one-time value too:** "if not enabled, enable" must be
  `where(id:, enabled_at: nil).update_all(...) == 1` (second-factor enrollment, accepting an
  invitation).
- `update_all` skips ActiveRecord encryption: claim with a plain column, then save encrypted
  attributes through the model.
- TOTP: reject a step at or before the last used one (ROTP `verify(..., after:)` drops timecodes
  `<= after`), and claim the step atomically.
- A unique index backs anything that must not be created twice (one account per invited email).

## 6. Brute force

- Map every `Rack::Attack` throttle to the **real** path, verb and field it guards. A renamed
  route or field silently disables a throttle.
- Discriminators that read the body rescue `Rack::BadRequest`. Otherwise a malformed body raises
  outside the app's error handler, and its raw message (which quotes user input) reaches the
  server log.
- **Price the distributed attacker.** Per-IP limits don't bind a botnet; per-account limits do.
  Compute guesses per account per day from the per-account limits alone, then the success odds:
  - TOTP with ±1 step drift accepts 3 of 10^6 codes;
  - per-session caps multiply by sign-ins allowed per window.
- **Price the attack over 30 days and a year, not only per day:** 0.3% a day is 65% a year.
- A per-account **lock must expire** and must not be triggerable without the first factor.
  Otherwise anyone who knows an email can lock its owner out.
- **Does a repeated lock escalate?** A fixed lock only sets the rate. Doubling it (with a cap,
  reset by a success) bounds the total.
- **Is there a way out for the real person?** With the first factor, an attacker can renew a
  capped lock forever. If the lock also refuses the recovery path and nobody can clear it, the
  account (the owner's included) is gone for as long as they like. Let an unguessable recovery code
  through the lock (its success ends it), or give an administrator an audited unlock.
- **An exception path must not carry the locked factor.** When a lock lets one kind of credential
  through (recovery codes), trace the switch: the request that skips the lock must be verified
  only by the exception's own check. A form that sends both fields, or an empty exception field,
  must not reach the locked verifier. Then price guessing the exception itself (keyspace x unused
  codes x the per-account rate).
- **Texts follow the policy.** Messages, emails and audit sentences must not hard-code a duration
  or count the policy varies ("wait 15 minutes" is false once locks double). Store the value with
  the event, and give events recorded before the change a default that is true for them.
- **Decide thresholds on the database value.** `increment!` adds in SQL, but the attribute it
  leaves is the loaded value plus one. Two requests racing from 8 both see 9, and a `% 10` lock
  never fires. Read the value back (`update_counters` then `pick`, or `UPDATE … RETURNING`) and
  decide on that. State whether two requests can interleave in this app (several processes,
  threads, or I/O that yields between load and increment).
- Alerts repeat: `count % N == 0`, not `count == N` (fires once, then silence).
- Same answer and similar timing for an unknown account and a wrong password (Rails
  `authenticate_by` hashes a dummy password for unknown accounts).

## 7. Second-factor enrollment

- Between account creation and enrollment, the password alone reaches the enrollment page. Whoever
  sees the secret first can read every future code.
- Keep the pending secret **per session** (encrypted), not on the user, and copy it to the user only
  when a code confirms it. A reload in the same browser shows the same secret; another browser
  holding the password gets a different one.
- Enabling is one-time: claim it with a conditional UPDATE (§5) so that two browsers confirming
  together can't both win.
- Whoever confirms enrollment first owns the second factor (trust on first use). Say whether the
  project accepts that, and how an account reaches enrollment (an invitation, setup).
- Enrollment needs a verified code before the session counts as signed in. Recovery codes are shown
  once and stored as digests.

## 8. Data at rest

- Every column with personal data or a secret is declared with `encrypts` (deterministic only
  where it must be queried, such as a login email). Keys are derived from the app secret.
- A guard test fails on a sensitive-looking unencrypted column, and its exemptions each carry a
  reason (a digest, a public prefix).
- Removal erases personal data but keeps the row if history points at it, and rewrites
  deterministic values that could collide.
- `ActiveRecord::Base.logger` stays nil wherever real data lives: SQL logs carry bind values.

## 9. Logs

- Allowlisted keys only. Bodies, params, headers, cookies and query strings never reach the log.
- **Secrets in URL paths** (invitation links, reset links) are scrubbed by an explicit pattern for
  the app's token prefixes. A generic "long random string" rule that happens to match today
  breaks when a prefix or length changes. A test requests the real path and asserts the token is
  absent.
- Exceptions are logged as class plus scrubbed message: raw messages quote user input (Rack's
  `ParameterTypeError` quotes the parameter name).
- Values printed to the operator on purpose (a one-time setup token) bypass the logger knowingly.

## 10. Views

- `grep -rn "<%==" app/views`: each hit is a rendered partial, a CSRF tag, a trusted icon, a
  captured block or generated markup (a QR SVG). Never a model attribute or a param.
- Herb's `SecurityValidator`: ERB in an attribute name, or an unquoted attribute value, fails at
  boot when templates are precompiled. Quote every value.
- `href` from user data: only `http(s)` URLs (validate on save).

## 11. Headers

- CSP: `default-src 'self'`; scripts by hash, never `'unsafe-inline'` or `'unsafe-eval'` (with
  Turbo Drive, prefer hashes to per-request nonces: Drive keeps the first page's CSP);
  `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, `frame-ancestors 'none'`.
- `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin` (tokens in URLs must not leak
  through Referer), COOP and CORP `same-origin`, a restrictive `Permissions-Policy`.
- Production only: HSTS and `upgrade-insecure-requests`.
- Host allowlist on (`host_authorization`); confirm the reverse proxy forwards the client Host.

## 12. Personal data by role

- For each new list, log or export: which roles can read it, and which personal data it shows
  (emails, names, IPs, user agents).
- Exports exclude digests and secrets, and are themselves audited.
- When the least privileged role sees another person's email, raise it as a **decision**, not a
  defect, and record what the user decides.
