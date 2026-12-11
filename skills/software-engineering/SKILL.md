---
name: software-engineering
description: "Use when implementing features, fixing bugs, refactoring code, selecting tests, checking regressions, or verifying completion. Guides simple scoped changes, independent test expectations, risk-based validation, and evidence-backed delivery. Not for documentation-only questions or brainstorming without implementation."
---

# Reliable software changes

Deliver the requested behavior with the least unnecessary complexity and evidence proportional to the change's risk. Follow repository-specific requirements; this skill does not replace them.

## 1. Establish the contract and impact

- Identify acceptance criteria, compatibility constraints and relevant failure behavior. Distinguish requirements from assumptions.
- Read applicable instructions, the affected code, its callers, existing tests and CI entry points.
- Identify the impact surface: shared helpers, defaults, public interfaces, configuration, persisted data, permissions, concurrency and user-visible behavior.
- Ask only when an unresolved choice materially changes behavior, scope or risk. For a small clear task, proceed without generating a separate plan document.

## 2. Select a simple, complete design

- Prefer the existing mechanism and direct implementation when they satisfy the contract.
- Before adding a wrapper, class, shared helper or configuration option, name the current problem it solves. Reuse, a meaningful boundary or an invariant can justify an abstraction, including one with a single caller; hypothetical future flexibility alone does not.
- Change all surfaces needed for correctness, but keep unrelated refactors out of scope.
- Preserve type safety, repository error conventions and intentional compatibility. Do not use blanket catches, unchecked casts or silent fallbacks to conceal failures.
- Reuse the repository's dependency and validation tools. Do not add a package, testing framework or build layer merely to apply this skill.

## 3. Establish meaningful tests

For nontrivial changes, use [the testing playbook](./references/testing-playbook.md) to choose tests and interpret results.

- Derive expected behavior independently from the implementation under change: a requirement, API contract, confirmed existing behavior or trusted reference.
- For a reproducible bug, prefer a failing regression test before changing the implementation. Check that the failure is the intended assertion, not missing dependencies, invalid test code or an unrelated outage.
- If implementation work already exists, preserve it. A safe isolated comparison with the earlier revision can establish failure sensitivity; never reset or delete user work to manufacture a red-green sequence.
- For a feature, cover the new contract and at least one relevant existing behavior on an affected path. Include boundary or invalid inputs when they can change the outcome.
- For a behavior-preserving refactor, establish representative behavior before and after; characterization tests document current behavior but do not prove that behavior meets a new requirement.
- Assert observable outcomes. A mock returning the expected value, an import succeeding, or a call count alone may not validate the real behavior.

## 4. Implement and validate at the right scope

- Make a cohesive change and update directly related documentation. Remove unused code introduced by this change, not unrelated pre-existing code.
- Run the smallest existing checks that cover the changed behavior and impacted consumers. Batch related selectors.
- Use formatting, lint, type checks, tests and builds for the properties each actually checks. One does not automatically substitute for another.
- Expand validation when a shared contract, dependency, persistence format, build configuration or critical path changes. Follow required project gates even when local targeted checks pass.
- When mocks hide serialization, storage, network, CLI or UI behavior, use an appropriate real-boundary test in an authorized environment.
- Read results and counts, including skips. Do not treat no tests collected, an early exit, or a process still running as successful validation.
- Reuse successful results while their relevant inputs and environment remain unchanged. Rerun affected checks after further relevant edits; do not rerun an unchanged broad suite as a completion ritual.

## 5. Resolve failures without weakening the contract

- Distinguish introduced regressions, independently established pre-existing failures, test defects, unavailable infrastructure and flaky behavior.
- Fix regressions caused by the change. Do not simply label a failure pre-existing without supporting comparison or evidence.
- Do not suppress a failure, loosen an assertion, skip a test or rewrite its expected result merely to match the new code. Change an expectation only for a justified contract change.
- A retry may diagnose flakiness; it does not erase the first failure. Retain the observation and explain the remaining uncertainty.
- If meaningful validation is blocked, report the blocker and the affected acceptance criteria. Do not claim the feature is fully verified.

## 6. Check completeness and report evidence

Check the requirement, compatibility obligations, affected interfaces and evidence for omissions. Use focused code or diff inspection when it settles a concrete question; avoid repeated ceremonial rereading.

A concise completion report should state:

- The behavior delivered and important intentional changes.
- The checks actually executed and their outcomes.
- Skipped or unavailable checks and the remaining risk, if any.

For a larger or high-risk change, add a short requirement-to-evidence mapping. Do not require a separate report file for every task.

## Completion criteria

- The requested behavior is implemented across the relevant surfaces.
- Unrelated behavior is preserved to the extent supported by appropriate checks.
- No known introduced regression is silently dismissed.
- Relevant tests and documentation are updated, or their absence is explicitly justified.
- Claims match the evidence; unverified properties remain unverified.

Passing checks can justify accepting the change. Do not invent a defect to appear thorough, and do not claim that a finite test suite proves the absence of every possible regression.
