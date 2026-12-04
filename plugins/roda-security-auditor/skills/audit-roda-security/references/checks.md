# Checks

Each section says what to read, what goes wrong and how to prove it. Run the sections the diff
touches.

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
- A branch mounted **before** the CSRF checks authenticates with something only the caller holds (a
  bearer header, an HMAC signature) and leaves the session cookie unread.
- `sec_fetch_site_csrf`: read `check_request_methods` (GET/HEAD are not checked) and the allowed
  values (`same-origin` only by default; `allow_missing`, `allow_same_site` and `allow_none` widen
  them). With `allow_missing: true`, a `route_csrf` token check must run when the header is absent.
- `route_csrf`: `csrf_failure` defaults to `:raise` (a 500). Expect `:empty_403` or a handler.

**Prove:** a test posts with `Sec-Fetch-Site: cross-site` (403), without the header and without
a token (403), and with a valid token (passes).

## 2. Authorization

- GET is read-only for anything that matters to someone else: an audit event recorded on GET can be
  triggered by a cross-site `<img>`. Lazy creation scoped to the caller's own session (generating
  its enrollment secret) is fine.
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
  can't test guesses), or a slow hash: one-way only.
- Looked up by digest and compared in constant time.
- At least 128 bits of randomness. A visible prefix (`xyz_pat_`) is fine and helps scrubbing.
- Shown once: through the flash (it must live in an encrypted cookie) or the create response,
  with the page kept out of Turbo's cache (`turbo-cache-control: no-cache`).
- Revocation and expiry live in the lookup scope itself.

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
- A unique index backs anything that exists once per key (one account per invited email).

## 6. Brute force

### Throttles and counters

- Map every `Rack::Attack` throttle to the **real** path, verb and field it guards: a renamed
  route or field silently disables it.
- Discriminators that read the body rescue `Rack::BadRequest`, so a malformed body stays inside
  the app's error handler and its raw message (which quotes user input) stays out of the server log.
- **Decide thresholds on the database value.** `increment!` adds in SQL but leaves the loaded value
  plus one: two requests racing from 8 both see 9, and a `% 10` lock is stepped over. Read the value
  back (`update_counters` then `pick`, or `UPDATE … RETURNING`) and decide on that. State whether
  requests can interleave here (processes, threads, I/O that yields between load and increment).
- Alerts repeat: `count % N == 0` fires every N; `count == N` fires once.
- An unknown account and a wrong password get the same answer and similar timing (Rails
  `authenticate_by` hashes a dummy password for unknown accounts).

### Pricing

- **Price the distributed attacker.** Per-account limits bind a botnet; per-IP limits only slow one
  address. From the per-account limits alone, compute guesses per account per day, then the odds:
  - TOTP with ±1 step drift accepts 3 of 10^6 codes;
  - per-session caps multiply by the sign-ins allowed per window.
- Give the odds per day, per 30 days and per year: 0.3% a day is 65% a year.

### Locks

- **A lock expires, and only the first factor can trigger it,** so an email address alone locks
  nobody out.
- **A repeated lock escalates.** Doubling each lock in a row (capped, reset by a success) bounds the
  total; a fixed lock only sets the rate.
- **The real person always has a way out.** With the first factor, an attacker can renew a capped
  lock forever, the owner's included. Let an unguessable recovery code through the lock (its
  success ends it), or give an administrator an audited unlock.
- **An exception reaches only its own verifier.** When a lock lets one credential through
  (recovery codes), trace the switch: the request that skips the lock is checked by the exception's
  verifier alone, whatever else the form sends (both fields, an empty exception field). Then price
  guessing the exception: keyspace × unused codes × the per-account rate.
- **Texts follow the policy.** Messages, emails and audit sentences take durations and counts from
  the policy ("locked for 60 minutes"), stored with the event; events recorded before the change get
  a default that is true for them.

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

- Allowlisted keys only: ids, statuses, timings, counts. Bodies, params, headers, cookies and query
  strings stay out.
- **Secrets in URL paths** (invitation links, reset links) are scrubbed by an explicit pattern for
  the app's token prefixes. A generic "long random string" rule that happens to match today
  breaks when a prefix or length changes. A test requests the real path and asserts the token is
  absent.
- Exceptions are logged as class plus scrubbed message: raw messages quote user input (Rack's
  `ParameterTypeError` quotes the parameter name).
- Values printed to the operator on purpose (a one-time setup token) bypass the logger knowingly.

## 10. Views

- `grep -rn "<%==" app/views`: each hit is a rendered partial, a CSRF tag, a trusted icon, a
  captured block or generated markup (a QR SVG). Model attributes and params always go through `<%=`.
- Herb's `SecurityValidator`: ERB in an attribute name, or an unquoted attribute value, fails at
  boot when templates are precompiled. Quote every value.
- `href` from user data: only `http(s)` URLs (validate on save).

## 11. Headers

- CSP: `default-src 'self'`; `script-src` is `'self'` plus hashes only (with
  Turbo Drive, prefer hashes to per-request nonces: Drive keeps the first page's CSP);
  `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, `frame-ancestors 'none'`.
- `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin` (tokens in URLs stay on
  this origin), COOP and CORP `same-origin`, a restrictive `Permissions-Policy`.
- Production only: HSTS and `upgrade-insecure-requests`.
- Host allowlist on (`host_authorization`); confirm the reverse proxy forwards the client Host.

## 12. Personal data by role

- For each new list, log or export: which roles can read it, and which personal data it shows
  (emails, names, IPs, user agents).
- Exports exclude digests and secrets, and are themselves audited.
- When the least privileged role sees another person's email, raise it as a **decision**, not a
  defect, and record what the user decides.
