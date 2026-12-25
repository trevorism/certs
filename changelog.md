## 0.12.1

Type-check the classes that call BouncyCastle at compile time, so an upgrade that removes or renames a method there
fails the build instead of failing at runtime. No runtime change.

## 0.12.0

Use micronaut-utility-beans 3.0.3 (micronaut-security-utils 4.1.0): a request whose token arrives while a cold instance
is still loading the published key set waits for it instead of being rejected with 401. Start from a JDK AOT cache
trained at deploy time and compile with C1 only, so a cold instance is ready in about half the time without a burst of
compilation memory.

## 0.11.0

Fetch one app token per instance with micronaut-utility-beans 3.0.2 (secure-http-utils 3.4.0): concurrent callers share
it and it is refreshed a minute before it expires, instead of one token per concurrent request. Acceptance tests use
secure-http-utils 3.4.0.

## 0.10.0

Upgrade to Micronaut platform 5.2.11 and Gradle 9.9.4, and run controllers on virtual threads
(`thread-selection: AUTO`), so a slow downstream call no longer holds up other requests on the instance. Libraries
aligned with the platform: micronaut-utility-beans 3.0.1 and micronaut-ui-auth 2.0.1. Frontend: axios 1.23.0, cypress
16.7.0, eslint-plugin-vue 10.14.0 and vite 8.4.5.

## 0.9.0

Trust only auth's published key set for access and session tokens (micronaut-utility-beans 3.0.0 and micronaut-ui-auth
2.0.0): tokens signed with the former shared HS512 key are refused, and the key set loads at startup and refreshes in
the background, so requests never fetch keys themselves.

## 0.8.0

Verify access and session tokens with the shared `TokenVerifier` (micronaut-utility-beans 2.3.0 and micronaut-ui-auth
1.3.0): RS256 tokens signed by a key in auth's published key set are accepted alongside legacy HS512 tokens, which
still need `signingKey`.

## 0.7.0

Found a bug where gstrings were being used in sweep when strings were expected

## 0.6.1

Update dependencies and adjust rotation cutoffs.

## 0.6.0

Take the header bar that reads the session from the auth library, so the bar and the
page agree about who is signed in and Login and Logout go through the handoff.

## 0.5.0

Move authentication onto micronaut-ui-auth and @trevorism/ui-auth, so the app receives
its own login on its own host instead of reading cookies the login app set.

## 0.4.0

Modify the urgent constant to be 15 days, grace period for checking cert propagation to 25 hours.

## 0.3.7

Acceptance coverage for the certificate inventory, the rotation audit trail and the security posture.

## 0.3.6

Distinguish a failed edge check from a stale edge

## 0.3.5

Fix auth bug.

## 0.3.4

Certificate status page with expiry, edge state, and per-cert rotation.

## 0.3.3

Alert directly on rotation failure, since the daily error digest only reports a count.

## 0.3.2

Sweep endpoint that rotates one due cert at a time.

## 0.3.1

Verify dns on write to stop a round trip.

## 0.3.0

Fix a bug after bumping the dependencies to the latest versions.

## 0.2.0

Endpoints and UI for managing certs.

## 0.1.0

Initial release