# Testing and regression protection

Use the parts relevant to the change. This is a selection aid, not a mandatory checklist of every possible test.

## Choose validation by impact

| Change or risk | Useful evidence |
|---|---|
| Local algorithm or validation rule | Focused behavior tests, relevant boundaries, invalid inputs and existing valid-input controls |
| Shared helper or default | Focused tests plus representative consumers; unchanged explicit/default behavior and failure semantics |
| API, schema or serialization | Contract tests, producer-consumer integration, omitted versus explicit values, error shape and supported version compatibility |
| Database or persisted format | Migration tests on representative disposable data; constraints and compatibility with supported existing readers/writers; recovery or rollback checks when promised |
| Dependency, build or packaging | Affected checks plus the real build/package/import path; supported runtime matrix as required by the repository |
| Authentication, permissions or critical side effects | Allow and deny cases, appropriate privilege boundaries, and specialist review when risk warrants it; never use unauthorized targets |
| Concurrency or asynchronous lifecycle | Ordering, cancellation, timeout, cleanup and duplicate execution behavior where relevant; deterministic synchronization when possible |
| User-visible UI | Component behavior plus a real user flow at the affected boundary; loading, error and accessibility behavior where relevant |
| Documentation or configuration | Relevant documentation/schema checks when available; consumer behavior tests if the configuration changes runtime behavior |

Start with targeted validation, then expand for the actual dependency surface or project gates. A full suite is useful when it covers the risk; it is not automatically sufficient or always necessary.

## Build tests that can disagree with the implementation

For each important assertion, know where the expected outcome comes from.

Good sources include an agreed requirement, public protocol, stable supported behavior, independently calculated result or separately trusted reference. A snapshot generated from the changed code is not an independent correctness oracle until reviewed.

Choose challenge cases based on the contract, not on a specific implementation or hidden benchmark:

- A boundary and its nearest meaningful neighbor.
- Two representations that the contract distinguishes, such as absent, null, empty and zero.
- One invalid input paired with a valid control, when rejection is required.
- A relevant old caller, default or data format sharing the changed path.
- One real integration boundary when mocks would conceal conversion or compatibility problems.

Select applicable cases, not the entire list for every function. Property and metamorphic tests can help when their invariants follow from the contract; round-trip equality alone does not prove conformance with an external format.

## Check whether the test is sensitive to the defect

Prefer observing the regression test fail for the intended reason before the fix and pass afterward. A failing import, setup error or unavailable service is not this evidence.

When the fix already exists, use a safe isolated comparison or a narrowly justified mutation only when practical and authorized. Preserve the current worktree. If failure sensitivity cannot be checked, say so rather than deleting work or claiming an unobserved red-green result.

High coverage shows execution, not necessarily useful assertions. Mutation testing can help assess important invariants, but is optional and is not a reason to introduce a new tool for a small change.

## Keep tests trustworthy

- Mock external boundaries when isolation is needed; do not mock away the behavior being claimed.
- Keep test expectations simpler than the production algorithm instead of reimplementing it.
- Use disposable data and authorized environments. Do not run costly, destructive or production-side-effect checks without the required approval.
- Control clocks, randomness and asynchronous coordination when they affect repeatability; prefer conditions over arbitrary sleeps.
- Preserve evidence of flaky failures. A later pass is useful diagnostic information, not proof that the original failure was irrelevant.

## Classify validation outcomes

| Observation | Interpretation and next step |
|---|---|
| Intended assertion fails on old code and passes with the fix | Supports that specific regression claim |
| Affected checks fail only after the change under comparable conditions | Investigate as a potential introduced regression |
| Comparable baseline also fails for the same established reason | Report as pre-existing; do not claim a clean full suite |
| A dependency, service, fixture or permission is unavailable | Validation is blocked for the affected behavior, not passed |
| No tests were collected, or important tests were skipped | The intended behavior was not verified by those tests |
| The outcome changes across equivalent runs | Investigate flakiness; retain both outcomes |
| Relevant tests pass but an important contract lacks coverage | Add appropriate evidence or state the remaining gap |

Compare baselines only when safe and meaningful. Do not demand a full baseline rerun for every small change or compare results from incompatible environments.

## Match the claim to its receipt

For a substantial change, retain a lightweight mapping:

| Requirement or preserved behavior | Check and scope | Observed result | Remaining gap |
|---|---|---|---|
| New input contract | Exact targeted command and relevant case | Actual outcome | Untested variants, if material |
| Existing consumer behavior | Existing suite or real-boundary control | Actual outcome | Unsupported environment, if any |

Use actual commands and results, not placeholders, in the final report. Include working directory, revision or relevant inputs when needed for reproducibility. This mapping may live in the response or existing PR description; it need not become a new file.

Revalidate after changes to relevant source, tests, configuration, dependencies or environment. Existing results remain usable for unchanged relevant inputs. Static checks do not prove runtime behavior, targeted tests do not prove unrelated modules, and local success does not replace mandatory CI or safe rollout checks.
