# flow-auth phase-notes

Read only the section for the phase you're in. The rules themselves are CLAUDE.md's *Auth and public pages*; switchyard's `docs/specs/login-O.md` is the worked example.

## Plan
- **Start from the standard code** (this module's `files/`, copied into the repo by setup or update; switchyard's spec O is the worked example behind it) and write each departure from it into the spec as a decision the owner made, not as a fresh design. A permission model or token kind starts from the nearest example and is rewritten for the repo.
- **Passkeys need HTTPS**, so a plain-HTTP dev server can't run them. Test them in the suite with a software authenticator, and plan the real check on production with the owner's phone and a laptop, as Verify's, with their hands-on time in the estimate.
- **Plan the production round as Verify's:** sign up with the real mail arriving, sign out and back in with each factor, a token made and revoked, a security email received, and every route that must refuse doing so from outside.
- **A route written before auth existed is where the gap hides.** List every existing route and say which permission check each one goes through. Switchyard's step O shipped with tokens able to read every project through an older step's routes until Verify found it.

## Implement
- **Test passkeys with a software authenticator:** a P-256 key from `cryptography` building real attestation-`none` and assertion responses, so registration, sign-in, a wrong origin, a reused challenge and a backwards sign count are all tested without a browser.
- **A mail provider's 200 isn't a successful send.** SMTP2GO answers 200 when the send failed; success is a 200 whose `data.succeeded` is 1 and `data.failed` is 0. Test the failure through a fake transport, and the page has to say so.
- **Give the suite a cheap-hashing fixture before anything runs it many times** (`lessons/testing.md`, *Measuring*).

## Verify
- **The gate by enumeration:** every route not on the allowlist refuses without credentials, an unknown path answers like a known one, and the allowlist is exactly the spec's. A status assertion behind a redirecting gate needs redirects off (`lessons/testing.md`, *Test infrastructure*).
- **Read the headers on production** (`curl -sI`): the cookie's flags and name, `Cache-Control: no-store` on account pages, `Referrer-Policy`, the Content-Security-Policy. Dev serves plain HTTP, so it can't show the `Secure` half.
