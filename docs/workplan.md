# mock: the work plan

Now and next. Everything else mock has to do, and everything it has done, is in [roadmap.md](roadmap.md). The rules are in [how we plan](https://github.com/spirefyio/spirefy/blob/main/docs/planning.md). The product's [work plan](https://github.com/spirefyio/spirefy/blob/main/docs/workplan.md) puts this repo's work in its Middle, as "Mock an API, and record real answers" (steps 21c to 21f), and in its End, as "Mocks that remember what they were sent" (step 21g).

When an item here is done, it is ticked in roadmap.md with its date, its PRs and its tests, and it leaves this file. Whoever starts an item copies it here from roadmap.md, with its steps and the tests each needs.

Written 2026-12-10, from `origin/dev` at 9d72def.

## Being built

Nothing is moving. Pull request #2 (stage 1 of the first mock server) is open and was last updated on 2026-10-12. Issue #3, filed 2026-10-27, says it must be ported to Zig 0.17 before it can merge.

## Next

### mock-2. The first mock server, stage 1: port pull request #2 to Zig 0.17 and land it (#3)

Step 21c.

- Steps, from #3: apply the four spellings on `kevin/stage1-foundation` (`src/compile.zig:361` and `:876`, `src/model.zig:167` and `:292`); build and run `zig build test` under 0.17 and fix anything else the compiler reports; raise `minimum_zig_version` in `build.zig.zon` to match the other repos; run the pull request's review gate on the port; merge #2.
- Tests it needs: the PR's own 42 tests under 0.17 in Debug and ReleaseSafe; `zig fmt --check .` clean; its plants fired again on the port, each seen to fail the test that pins it.
- Two claims in #3 are its own hypotheses, not run: that the branch fails to build under 0.17 without the four changes, and that these four are all it needs.

### mock-3. The first mock server, stages 2 to 6

Step 21c. After mock-2. The stages, in the pull request's order: the schemas, the server core, the HTTP mock, JOSE, and auth with the identity provider. Each is designed in `docs/design.md`; this plan does not copy the design's tests.

- Tests it needs, as the README states the bar: each protocol is checked against independent software, with the same client scenarios run against the real thing and against mock and the results compared (Mosquitto, RabbitMQ and Apache Kafka for the brokers; established OAuth 2.0, OpenID Connect and SAML tools for the identity provider), in CI, never as a dependency of the library.

The items after these, mock-4 to mock-6 in the roadmap (`spirefy mock` and `workflow --mock`, recording and playing back real answers, and the other protocols), wait for them and for core's `workflow --mock` (core-28).
