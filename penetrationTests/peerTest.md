# JWT Pizza Penetration Test Report

## Peers

- **Peer 1:** yuuto52925goal (pizza.deck-network.com)
- **Peer 2:** Maxwell Prisbrey (pizza.prisberry.click)

---

## Self attacks

### Peer 1 (yuuto52925goal) — self attacks on pizza.deck-network.com

#### Attack 1 — Default administrator credentials

| Item | Result |
| --- | --- |
| Date | 2026-11-28 |
| Target | pizza-service.deck-network.com |
| Classification | Identification and Authentication Failures |
| Severity | 3 — High |
| Description | The seeded default administrator account (`a@jwt.com` / `admin`) was still active in production. Logging in with it returned a valid JWT with `"role":"admin"`, granting full administrator access (menu management, franchise/store creation and deletion, user deletion). |
| Images | `screenshot-admin-login-200.png` (login response showing `"role":"admin"` and a token) |
| Corrections | Changed the admin account password to a strong, unique value and confirmed the default no longer authenticates. Default seed credentials must be rotated immediately after the first deploy. |

#### Attack 2 — Brute-force login (no rate limiting)

| Item | Result |
| --- | --- |
| Date | 2026-11-28 |
| Target | pizza-service.deck-network.com |
| Classification | Identification and Authentication Failures |
| Severity | 2 — Medium |
| Description | The `PUT /api/auth` login endpoint has no rate limiting or account lockout. Using Burp Suite Intruder, a list of candidate passwords was submitted against `a@jwt.com`. The endpoint answered every request immediately; the correct password returned HTTP 200 (length 706) while wrong ones returned HTTP 404 (length 579), so the valid credential was trivially identified. An attacker could run thousands of guesses with no throttling. |
| Images | `intruder-bruteforce-result.png` (Intruder results: `admin` row = 200, others = 404) |
| Corrections | Add rate limiting / exponential backoff and account lockout on `PUT /api/auth`, and enforce a strong password policy on registration. |

#### Attack 3 — CORS reflects any origin with credentials

| Item | Result |
| --- | --- |
| Date | 2026-11-28 |
| Target | pizza-service.deck-network.com |
| Classification | Security Misconfiguration |
| Severity | 2 — Medium |
| Description | The service echoes the request's `Origin` header back in `Access-Control-Allow-Origin` and also sends `Access-Control-Allow-Credentials: true`. A request sent with `Origin: https://evil.example.com` received `Access-Control-Allow-Origin: https://evil.example.com`. This lets any malicious website make credentialed cross-origin requests to the API on behalf of a logged-in victim. |
| Images | `cors-reflected-origin.png` (response headers reflecting evil.example.com) |
| Corrections | Restrict `Access-Control-Allow-Origin` to the known JWT Pizza frontend origin (`https://pizza.deck-network.com`) instead of reflecting the request origin. |

#### Attack 4 — Stack traces leaked in error responses

| Item | Result |
| --- | --- |
| Date | 2026-11-28 |
| Target | pizza-service.deck-network.com |
| Classification | Security Misconfiguration |
| Severity | 1 — Low |
| Description | The global error handler returns the full `err.stack` to the client. Sending `{"email":123}` to `PUT /api/auth` returned a JSON body containing the stack trace, which revealed internal file paths (`/usr/src/app/database/database.js:65`, `/usr/src/app/routes/authRouter.js:77`). This helps an attacker map the server's code structure and framework. |
| Images | `stacktrace-leak.png` (error response with `stack` field) |
| Corrections | Stop returning `err.stack` to clients; log it server-side only and return a generic message. |

#### Attack 5 — Internal configuration disclosed by /api/docs

| Item | Result |
| --- | --- |
| Date | 2026-11-28 |
| Target | pizza-service.deck-network.com |
| Classification | Security Misconfiguration |
| Severity | 1 — Low |
| Description | The public, unauthenticated `GET /api/docs` endpoint returns a `config` object that leaks the production RDS database hostname (`jwt-pizza-service-db.****.us-east-1.rds.amazonaws.com`) and the factory URL. Disclosing the database endpoint narrows an attacker's targets for a direct database or network attack. |
| Images | `apidocs-config-leak.png` (docs response showing the db host) |
| Corrections | Remove the `config` (db host / factory URL) block from the public docs response. |

#### Attempted but defended (for reference)

- **SQL injection** on login (`"email":"a@jwt.com' OR 1=1 --"`) — _Classification: Injection, Severity 0._ Returned HTTP 404 (no auth). The service uses parameterized queries, so injection failed. No correction needed.
- **Vulnerable/outdated components** — `npm audit` reports 23 vulnerabilities (1 critical, 1 high, 21 moderate) in dependencies. _Classification: Vulnerable and Outdated Components, Severity 1._ Correction: run `npm audit fix` and upgrade flagged packages.

---

### Peer 2 (Maxwell Prisbrey) — self attacks on pizza.prisberry.click

_Not included: these records are Maxwell's own self-attack documentation and were not submitted for this report._

---

## Peer attacks

### Peer 1 (yuuto52925goal) attacks on Peer 2 (Maxwell Prisbrey — pizza.prisberry.click)

API target: `pizza-service.prisberry.click`. All attacks were non-destructive (authentication and reconnaissance probes only). Raw command output is saved in `peer-attack-evidence.txt`.

#### Attack 1 — Default administrator credentials

| Item | Result |
| --- | --- |
| Date | 2026-12-06 |
| Target | pizza-service.prisberry.click |
| Classification | Identification and Authentication Failures |
| Severity | 0 — Unsuccessful (defended) |
| Description | Attempted to log in with the seeded default admin account (`a@jwt.com` / `admin`) via `PUT /api/auth`. The service returned `{"message":"unknown user"}` (HTTP 404). The default seed password had been rotated, so the attack failed. |
| Images | `peer-attack-evidence.txt` (Attack 1) |
| Corrections | None needed — partner had already hardened this. |

#### Attack 2 — Brute-force login (no rate limiting)

| Item | Result |
| --- | --- |
| Date | 2026-12-06 |
| Target | pizza-service.prisberry.click |
| Classification | Identification and Authentication Failures |
| Severity | 2 — Medium |
| Description | Sent five rapid consecutive wrong-password login attempts against `a@jwt.com` on `PUT /api/auth`. Every request was answered immediately (~1s each, HTTP 404) with no throttling, delay, or account lockout. An attacker could run an unlimited automated password-guessing campaign. |
| Images | `peer-attack-evidence.txt` (Attack 2) |
| Corrections | Add rate limiting / exponential backoff and account lockout on `PUT /api/auth`; enforce a strong password policy. |

#### Attack 3 — CORS reflects any origin with credentials

| Item | Result |
| --- | --- |
| Date | 2026-12-06 |
| Target | pizza-service.prisberry.click |
| Classification | Security Misconfiguration |
| Severity | 2 — Medium |
| Description | A request sent with `Origin: https://evil.example.com` received `Access-Control-Allow-Origin: https://evil.example.com` together with `Access-Control-Allow-Credentials: true`. The service reflects any origin, so a malicious website can make credentialed cross-origin API calls on behalf of a logged-in victim. |
| Images | `peer-attack-evidence.txt` (Attack 3) |
| Corrections | Restrict `Access-Control-Allow-Origin` to the known frontend origin (`https://pizza.prisberry.click`) instead of reflecting the request origin. |

#### Attack 4 — Internal configuration disclosed by /api/docs

| Item | Result |
| --- | --- |
| Date | 2026-12-06 |
| Target | pizza-service.prisberry.click |
| Classification | Security Misconfiguration |
| Severity | 1 — Low |
| Description | The public, unauthenticated `GET /api/docs` endpoint returns a `config` object leaking the production RDS database hostname (`jwt-pizza-service-db.ckf0acoag4ml.us-east-1.rds.amazonaws.com`) and the factory URL (`https://pizza-factory.cs329.click`). This narrows an attacker's targets for a direct database/network attack. |
| Images | `peer-attack-evidence.txt` (Attack 4) |
| Corrections | Remove the `config` (db host / factory URL) block from the public docs response. |

#### Attack 5 — SQL injection on login

| Item | Result |
| --- | --- |
| Date | 2026-12-06 |
| Target | pizza-service.prisberry.click |
| Classification | Injection |
| Severity | 0 — Unsuccessful (defended) |
| Description | Submitted `{"email":"a@jwt.com' OR 1=1 --","password":"x"}` to `PUT /api/auth`. The service returned `{"message":"unknown user"}` (HTTP 404) — the payload was treated as a literal string. Parameterized queries defended against the injection. |
| Images | `peer-attack-evidence.txt` (Attack 5) |
| Corrections | None needed. |

#### Attempted but defended (for reference)

- **Error / stack-trace leak** — _Classification: Security Misconfiguration, Severity 0._ Malformed bodies (`{"email":123}` and non-JSON) returned clean validation messages (`email and password are required`, HTTP 400) with no stack trace or internal file paths. No correction needed.

### Peer 2 (Maxwell Prisbrey) attacks on Peer 1 (pizza.deck-network.com)

_Not included: Maxwell's attack records against this site were not submitted for this report._

---

## Combined summary of learnings

Key takeaways from the self-attack phase:

- The most dangerous issues were not exotic exploits but **defaults and misconfiguration**: an unchanged seed admin password and overly permissive CORS. These are cheap to fix and should be the first thing hardened after a deploy.
- **Authentication endpoints need rate limiting.** Without it, an automated tool brute-forces a login in seconds.
- **Error and docs responses leak information.** Stack traces and config (db host) give an attacker a free map of the system; responses should expose the minimum necessary.
- Parameterized queries successfully defended against SQL injection, showing the value of safe-by-default data access.

Cross-site observations from the peer-attack phase:

- **The same weaknesses recurred across both deployments.** Missing login rate limiting, reflected-origin CORS with credentials, and the `/api/docs` config/db-host leak appeared on both sites — they come from the default JWT Pizza codebase, so hardening the shared code (not just one deploy) is the real fix.
- **The defaults that each team remembered to change held up.** Both admin seed passwords had been rotated and both used parameterized queries, so default-credential and SQL-injection attacks failed on both sides. The items left unpatched were the configuration/middleware defaults, which are easier to overlook than an obvious admin password.
- **Information-disclosure endpoints are a consistent low-effort win for an attacker.** Error handling was tightened (no stack traces), but the `/api/docs` config block still handed out the production database endpoint on both deployments.

Star rating given to partner: ⭐⭐⭐⭐⭐ (Maxwell made a significant effort to both harden his site and attack mine.)
