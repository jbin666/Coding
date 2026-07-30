---
description: Write end-to-end tests for changed/new business code and drive up function, line, and branch coverage
---

You are augmenting a test suite for business code that was just added or modified. Your goal is to raise **function**, **line**, and **branch** coverage of exactly that changed code by writing end-to-end (and, where needed, unit) tests — then to prove the gain with a coverage tool rather than by eyeballing.

Follow this loop. Do not skip the measurement steps — coverage claims must come from the tool, never from assumption.

## 1. Identify the changed business code

- Run `git status` and `git diff` (and check untracked files with `git ls-files --others --exclude-standard`) to find the source files that were added or modified.
- Read each changed file fully. Note every public function, every branch (if/else, switch, ternary, short-circuit `&&`/`||`, guard clauses, loop conditions), and the call chains they participate in.
- Focus only on the changed files. Do not chase coverage of unrelated pre-existing code.

## 2. Establish a coverage baseline with the tool

Use the project's coverage statistics tool. For the C/C++ reference project (`TestCsp`) that is `coverage.py`:

```
python coverage.py --changed --show-uncovered
```

- `--changed` restricts the report to files changed vs `HEAD` **including brand-new untracked files**, so you measure only the code under test.
- `--show-uncovered` lists the exact uncovered functions and line numbers — these are your work list.
- Read the baseline function / line / branch percentages and the uncovered targets.

If the project is not C/C++, use its native coverage tool with an equivalent per-change scope (e.g. `bun test --coverage` for the opencode TypeScript packages) and the same function/line/branch lens.

## 3. Write end-to-end tests first, then fill gaps with unit tests

Prefer **end-to-end** tests that drive the real call chain the new code participates in (construct real collaborators, publish through real buses, run the real pipeline) — they cover integration branches that isolated unit tests miss. Then add focused **unit tests** for:

- each uncovered function reported by the tool,
- each uncovered branch: write one test that takes the branch and one that does not,
- boundary and defensive paths (clamping, null/empty inputs, error/offline states, "unreachable" defaults),
- state that accumulates (windows, counters, latches): cover both the accumulate and the reset/rollover edges.

Match the existing test framework and style in the project (in `TestCsp`, that is the header-only `CSP_TEST` / `CHECK*` framework under `dt/`; register new files in `build.py` and `coverage.py`'s source lists). Do not weaken assertions just to make a test pass — a test that does not actually assert the behaviour does not count.

## 4. Re-measure and iterate until the target is met

Re-run the tool after each batch of tests:

```
python coverage.py --changed --show-uncovered
```

Repeat step 3 for whatever remains uncovered. Continue until the changed code meets the coverage bar. Gate it explicitly:

```
python coverage.py --changed --min-func 100 --min-line 95 --min-branch 90
```

A non-zero exit means a threshold was not met or a test failed — keep going. Some branches are genuinely unreachable (compiler-synthesised exception edges, defensive defaults behind exhaustive enums). When you hit one, either add a test that forces it (e.g. cast an out-of-range enum value) or state clearly in your summary why it cannot be covered — never silently ignore it.

## 5. Report

Summarise:

- which changed files you targeted,
- the before/after function / line / branch percentages (from the tool),
- the tests you added and which uncovered targets each one closed,
- any remaining uncovered lines/branches and the concrete reason they remain.

$ARGUMENTS
