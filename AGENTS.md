# Focus Ledger project rules

These rules apply to changes in this repository. The product contract lives in [REQUIREMENTS.md](REQUIREMENTS.md). Record project decisions in [WORKLOG.md](WORKLOG.md).

## Test every behavior

- Cover every new or changed feature, supported outcome, and relevant failure path with automated tests. For bug fixes, add a regression test that shows the original problem.
- Write declarative tests that state the scenario and expected outcome in product terms. Use the feature's normal entry point and assert observable results such as displayed state, saved progress, emitted notifications, or calculated totals.
- Derive expectations from requirements and concrete examples. Avoid computing the expected result with production logic, asserting private implementation details, or mocking the behavior being tested. Use mocks or fakes at boundaries such as Chrome APIs and the clock when they make a scenario repeatable.
- Include relevant cases where nothing should happen, such as no focus time accruing while paused or no duplicate notification after a restart. When practical, demonstrate that the test fails against the missing or broken behavior before verifying the fix.

## Verify every feature separately

- Give each new or changed behavior an acceptance check in addition to its automated tests. State what to do and what should happen, based on the requirement.
- Run the relevant automated tests and exercise the normal user workflow before marking the work complete. Use real Chrome for browser-dependent behavior such as permissions, notifications, browser restart, and sleep recovery. An automated Chrome end-to-end check or a manual Chrome check can provide this evidence.
- Record the checks run, their results, and any blocker in the worklog. If a check cannot run, leave it pending and report it with the change. A passing test suite alone does not close a pending verification check.

## Keep the worklog current

- Log every project decision when it is made, including scope, behavior, architecture, tooling, testing, and release decisions. Include the date, time, time zone, decision, and why it was made. Note meaningful trade-offs and link to related changes or evidence when available.
- Append a new entry when a decision changes and reference the earlier entry. For older decisions added later, give the recording timestamp and say that the exact decision time is unavailable.
- Record verification alongside the related decision or change, using pass, fail, or pending and a short note about what was checked. Keep credentials and private user data out of the public worklog.
