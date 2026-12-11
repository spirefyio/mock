# mock: the roadmap

Everything mock has to do, and everything it has done: every open issue, every idea from mock's other docs, and every change that has landed, each in one place. mock is a Zig library that serves working mocks of APIs in memory, in the process that uses it: HTTP and SOAP servers, message brokers, and the identity provider that issues the tokens (the README). It is open source, under Apache 2.0. The rules are in [how we plan](https://github.com/spirefyio/spirefy/blob/main/docs/planning.md). What is being built now, and next, is [workplan.md](workplan.md). The whole product, with every repo's part in it, is [spirefy's roadmap](https://github.com/spirefyio/spirefy/blob/main/docs/roadmap.md).

- An item's number never changes and is never used again. A new item takes the next number, in its place in the list.
- `(#3)` is an issue or pull request in this repo. `step 21c` is the step of [the product's roadmap](https://github.com/spirefyio/spirefy/blob/main/docs/roadmap.md) that the item is part of. (R183) is one of Kevin's rulings.
- An issue number appears in one item only.
- Work done before this file existed is filled in from GitHub's merged pull requests: their merge dates (UTC; a pull request merged after 00:00 UTC on 2026-12-11 is dated 2026-12-10, the day it landed here), and the test results their own text states, or "Tests: not stated". "Last landed as" is the merge commit of the last of them.
- mock has no plan file. What the README and `docs/design.md` say is still to come is carried below, checked against `origin/dev` at 9d72def (fetched 2026-12-10): `dev` holds only the README and the two design documents, so none of it is built.

## Up front: under way, or next

- [x] **mock-1. mock is on `main`** · step 24c · done 2026-12-10 · PR #4 (last landed as c4296af0)
  - The pull request only promotes `dev` at 9d72defb to `main`. The product's step 24c keeps its own open line: all of `main` built from nothing, its tests run. mock has no code on `dev` to build.
  - Tests: not stated.

## Middle: the rest of the MVP

- [ ] **mock-2. The first mock server, stage 1: mock's own JSON value, the model types, and the load checks and report** (pull request #2, open and not merged; the port to Zig 0.17 is #3) · step 21c · in the workplan
  - The pull request is 8 commits and 12 files, +2,782 and -19 (`gh pr view 2`, 2026-12-10), on the branch `kevin/stage1-foundation`, last updated 2026-10-12. Nothing serves yet. From its text: 42 tests, all passing in Debug and ReleaseSafe, `zig fmt --check .` clean; allocation-failure sweeps over every allocation of a load; each behaviour a test pins was planted and the test seen to fail. It is built for Zig 0.16.0.
  - [ ] a. Port the branch to Zig 0.17 (#3): four standard-library spellings that a review copy changed by hand and never committed (`src/compile.zig:361` and `:876`, `src/model.zig:167` and `:292`), then `zig build test` under 0.17 and any other error the compiler reports, and `minimum_zig_version` raised to match the other repos. The issue marks two claims as hypotheses, not run: that the branch fails to build under 0.17 without them, and that these four are all it needs.
  - [ ] b. Run the pull request's review gate on the port, then land #2 (the issue's last two lines)
- [ ] **mock-3. The first mock server, stages 2 to 6: the schemas, the server core, the HTTP mock, JOSE, and auth with the identity provider** (needs mock-2) · step 21c
  - Named by the pull request's text, and designed in `docs/design.md` (sections 2 to 6). Not built.
  - [ ] a. Stage 2: the schemas
  - [ ] b. Stage 3: the server core (127.0.0.1 on ports the OS picks, a Host check against DNS rebinding, HTTP/1.1 framing of mock's own, threading, bounds, the seed, the record of every request, fault injection)
  - [ ] c. Stage 4: the HTTP mock (routing, response selection, generated data, request validation, the supported and refused JSON Schema keywords)
  - [ ] d. Stage 5: JOSE (JWT verification per RFC 7515, 7519 and 8725; `alg: none`, key confusion, `crit` and `b64` refused)
  - [ ] e. Stage 6: auth and the identity provider (API keys, Basic, Bearer with HS256, ES256 and Ed25519, deliberately defective tokens, the client-credentials token endpoint, a clock a test can move or freeze)
- [ ] **mock-4. `spirefy mock`, and `spirefy workflow --mock`: mock's half** (R183; needs mock-3, core-28 and cli) · step 21d
- [ ] **mock-5. Record real answers, and play them back** (R183; needs mock-4) · step 21e
  - Keys are never recorded (the product's roadmap).
- [ ] **mock-6. Mocks for GraphQL, SOAP, WebSocket and MQTT** (needs steps 18 to 20 of the product, and mock-3) · step 21f

### Built already

#### 21. Mock an API

- [x] **mock-7. The design for the first slice of mock, and the record of its adversarial review** · step 21b · done 2026-10-12 · PR #1 (last landed as 9d72defb)
  - The design is `docs/design.md`; the review record is `docs/design-review.md`.
  - Tests: docs only, no code, as the PR says. Review, as `docs/design-review.md` records it: 10 passes by Sol 6.1 at max effort (`gpt-6.1-sol`); passes 1 to 3 said REWORK, and pass 10 said ACCEPT and closed the review loop. Each finding was checked against the reviewed commit and the Zig 0.16.0 standard library before it was accepted. Not stated: fuzz, mutation.

---

**The MVP line.** Everything above it is in the MVP.

---

## End: after the MVP, in order

- [ ] **mock-8. Mocks that remember what they were sent** · step 21g

## Someday

Written down so they aren't lost, and looked at again from time to time.

- [ ] **mock-9. Check a real API against its file: a contract test** (mock, core and cli) · step 21h
  - From the strategic plan (2026-04), month 5, as the product's roadmap says.
- [ ] **mock-10. More protocols: an AMQP 0-9-1 broker, a Kafka broker, and a gRPC server** (the README's "What it mocks" table)
  - [ ] a. AMQP 0-9-1, as RabbitMQ's clients speak it: exchanges, queues, bindings, acknowledgements, reply-to. Checked against RabbitMQ.
  - [ ] b. Kafka, as clients need it: metadata, produce, fetch, offsets, consumer groups. Checked against Apache Kafka.
  - [ ] c. gRPC, listed "later" in the README.
  - MQTT 3.1.1 and 5.0 and WebSocket are in the README's table too; they are in the item for step 21f.
- [ ] **mock-11. The identity provider's later steps** (the README's "Identity", and section 6 of `docs/design.md`: "as our conformance tests need them")
  - [ ] a. JSON Web Tokens signed with RS256
  - [ ] b. OAuth 2.0: authorization code with PKCE, refresh tokens, device code, scopes, introspection and revocation
  - [ ] c. OpenID Connect: discovery, JWKS, ID tokens and userinfo
  - [ ] d. SASL for the brokers: PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 and OAUTHBEARER
  - [ ] e. Mutual TLS with client certificates
  - [ ] f. SAML 2.0 single sign-on, and WS-Security for SOAP
