# Mandatory Rule: Investigate Before Adding Strict Rejection Tests

Before implementing a validator or a test that rejects an input shape, investigate
the full meaning of that shape and its valid neighbouring cases. Do not infer that
an input is invalid only because the current implementation cannot process it at
the most precise location.

A strict rejection test is permitted only when evidence proves that accepting the
input would be incorrect or unsafe. The investigation must consider:

- whether the input was accepted safely by an earlier release;
- whether the path or structure is valid diagnostic metadata even if a precise
  transformation is unsupported;
- whether a conservative fallback can preserve the requirement without changing
  executable meaning;
- parent, child, sibling, and deeper nested forms of the input;
- real incident or production data, not only a simplified synthetic example;
- whether the proposed rejection prevents correct cases that are outside the
  original defect.

For example, support for inserting a warning at `body[N].items[M]` does not prove
that a deeper diagnostic path such as `body[N].items[M].rule` is invalid. If the
deeper path identifies a real source requirement, validation must not reject the
whole artifact merely because precise nested insertion is unavailable. Prefer a
safe body-level visible handoff that preserves the source meaning and leaves
executable group counts unchanged.

Every new strict validation rule must include both:

1. focused rejection tests proving the genuinely invalid or unsafe case; and
2. non-rejection regression tests proving valid adjacent and deeper cases still
   validate, retain their semantics, and use a safe fallback where necessary.

Do not write a test whose only justification is that it matches the current
implementation. The BDD `Test Condition` must state why rejection is required by
the domain, schema, protocol, security boundary, or demonstrated semantic risk.

---

# Module per Responsibility Boundary

Create a test module per responsibility.

Do not collocate different responsibilities into one test file. Split tests at real responsibility boundaries.

---

# Testing Standard — BDD With Testable Conditions

This document defines **mandatory conventions for writing BATS and Python tests**
in this repository so that both humans and automated agents produce consistent,
reviewable tests.

The primary rule is that every test **must include a BDD-style Scenario/Given/
When/Then block with measurable expected results**.

---

## Required BDD Comment Format For BATS

Each test must contain the following BDD lines directly above the `@test`.
Multiple **When/Then** pairs may be used if the behavior has several
observable outcomes.

The BDD must be self-explanatory and testable. A reviewer must be able to map
each `Then` line to a concrete assertion in the test body.


```
# Scenario: <human description of the scenario>
# Given:    <initial conditions>
# When:     <action performed>
# Then:     <measurable expected outcome>
# When:     <additional action>            (optional, repeat as needed)
# Then:     <additional measurable expected outcome>  (optional, repeat as needed)
```

Spacing should match the format above so the comments align cleanly.

Example:

```
# Scenario: User asks for help.
# Given:    Only --help is passed.
# When:     The parser encounters --help.
# Then:     Exit status is exactly 0.
# When:     The help text is printed.
# Then:     Output contains the exact substring "Usage:".
@test "--help prints usage" {
  run my_script.sh --help
  [ "$status" -eq 0 ]
  [[ "$output" == *"Usage:"* ]]
}
```

---

## Why This Is Required

The BDD comment block ensures:

- Tests are **self‑documenting**.
- Developers can quickly understand the intent of the test.
- AI agents generating tests follow a **consistent reasoning structure**.
- Reviewers can validate test correctness without reading the whole body.

---

## Mandatory Rule: BDD Conditions Must Be Testable

Every `Then` and `Test Condition` must define a measurable, assertable outcome.
Do not write intent-only statements such as "works", "is robust", "handles
errors", "is production-ready", or "can reconstruct the exchange" unless the
sentence also states exactly what is measured.

### Required Measurable Outcomes

Use exact values wherever possible:

| Behaviour | Required measurable statement |
|-----------|-------------------------------|
| Exit status | `Exit status is exactly 0` or `Exit status is exactly 2` |
| Exception | `ValueError is raised with message matching "missing identifier"` |
| Log record | `logger.error is called once with message template "..." and arg "..."` |
| HTTP response | `status_code == 400` and JSON body equals `{"error": "bad filter"}` |
| Return value | `result.ok is False` and `result.message == "network down"` |
| State mutation | `state["iteration_count"] == 3` and `candidate_text` is unchanged |
| Collection contents | `len(matches) == 5` and first match `source_type == "bnf"` |
| Ordering | returned IDs equal `["S1", "S2", "S3"]` in that order |
| Performance | elapsed time is `< 500 ms`, concurrency never exceeds `4`, or calls count is `<= 3` |
| Retry/timeout | provider is called exactly `4` times for `max_retries=3` |
| Serialization | JSON contains key `request_json` and exact nested field `phase == "drafting"` |

If the expected result is a string, specify whether the assertion is exact
equality, substring containment, regex match, prefix, suffix, or JSON-path
comparison.

### Strong Test Condition Format

The `Test Condition` paragraph must describe the behaviour as an executable
contract:

```
Test Condition: With AWS_REGION unset and optional CLI values set to None,
Config.from_args() must return region == "ap-southeast-2",
ddb_job_log_table == "", cw_frontend == "", and cw_agent == "".
```

Weak condition:

```
Test Condition: This tests config fallback behaviour.
```

The weak form gives intent but not an assertion target. It is not sufficient.

### Mapping Requirement

Each `Then` line must have at least one matching assertion, such as:

```python
assert config.region == "ap-southeast-2"
```

or:

```bash
[ "$status" -eq 0 ]
[[ "$output" == *"Usage:"* ]]
```

If a `Then` line cannot be tied to an assertion, rewrite the BDD block or add the
missing assertion.

---

## Rules for Agents and Contributors

When creating or modifying BATS tests:

1. Always include the **BDD comment block** above each test.
2. Ensure the `Scenario` and `Given` lines are present.
3. Include **at least one `When` and one `Then`**.
4. Additional `When`/`Then` pairs may be added for clarity.
5. Make every `Then` line measurable and directly asserted.
6. The `@test` name should summarize the scenario in short form.

Correct structure:

```
# Scenario
# Given
# When
# Then
@test "short description" {
    ...
}
```

Incorrect examples:

Missing BDD block:

```
@test "works" {
  run cmd
}
```

Incomplete BDD block:

```
# Scenario: something
@test "works" {
}
```

---

## Recommended Additional Practices

Although not mandatory, tests should also:

- Mock external services (AWS, Azure, curl) in **unit tests**.
- Use **integration tests** only under `tests/*/integration/`.
- Avoid real network calls unless explicitly marked as live tests.

---

## Python BDD Docstring Format

BDD applies to Python tests. Every Python test must use a docstring with
Scenario/Given/When/Then/Test Condition sections.

The docstring must be precise enough that a reviewer can identify:

- the input state
- the action under test
- the exact expected output, exception, log record, status code, count, or metric
- the assertion boundary that proves the behaviour

Example:

```python
def test_config_from_args_loads_env_defaults(monkeypatch: pytest.MonkeyPatch) -> None:
    """Scenario: Load default values for optional config when env vars are absent.

    Given:    Environment variables AWS_REGION, CANARY_SSE_TIMEOUT,
              CANARY_LOCAL_PORT, CANARY_SKIP_TLS, and CANARY_SKIP_TRACE are
              deleted.
              CLI args provide ec2_instance_id="i-xyz", alb_dns="alb.test",
              ddb_job_table="table", and optional args ddb_job_log_table=None,
              cw_frontend=None, cw_agent=None.
    When:     Config.from_args() is called.
    Then:     region == "ap-southeast-2".
              sse_timeout == 90.
              local_port == 18443.
              skip_tls is False.
              skip_trace is False.
              ddb_job_log_table == "".
              cw_frontend == "".
              cw_agent == "".

    Test Condition: With optional environment variables absent and optional CLI
    values set to None, Config.from_args() must populate the hardcoded defaults
    above and coerce optional None string fields to empty strings.
    """
```

Exception example:

```python
def test_parse_filter_rejects_assignment_operator() -> None:
    """Scenario: Reject Milvus filter expressions that use assignment.

    Given:    filter_expr is 'source_type = "bnf"'.
    When:     validate_filter_expr(filter_expr) is called.
    Then:     ValueError is raised.
              The error message contains 'Use == for equality'.

    Test Condition: A single equals sign in a DBMS filter is a client syntax
    error. The validator must raise ValueError with guidance containing
    'Use == for equality' before the request reaches Milvus.
    """
```

Performance or concurrency example:

```python
async def test_batch_load_blob__concurrency_never_exceeds_default_limit() -> None:
    """Scenario: Batch load uses bounded concurrency for embedding/upsert work.

    Given:    A prefix contains 17 JSON chunks and configured concurrency is 4.
    When:     batch_load_blob() processes the prefix.
    Then:     processed_count == 17.
              failed_count == 0.
              observed maximum concurrent embed/upsert calls <= 4.

    Test Condition: The orchestration layer must process every input chunk while
    keeping active embedding/upsert work at or below the configured limit of 4.
    """
```

---

## Mandatory Rule: A Test Must Explain Itself

A test whose test conditions, test case, or cause and effect mechanism are
unclear is not a test. A test that no reader can understand, in terms of what it
does and what conditions it verifies, is not a test. It is code that happens to
execute.

This rule is about the reader, not the runner. A passing assertion proves the
current build behaves a certain way. It does not tell a reviewer whether that
behaviour is correct, why it was ever wrong, or what would have to change for
the test to become wrong again. Those questions must be answerable from the
docstrings alone, without opening the production module and without asking the
author.

### Required content

Between the module docstring and each test docstring, a reader must be able to
answer all of the following:

| Question | Where it belongs |
|---|---|
| What is this code for, in domain terms? | module: Failure scenario |
| What is the defect, and where does it occur? | module: Failure scenario |
| Which data shows it, and where is that data from? | test: `Given` |
| Where, when and how is it triggered? | test: `When` |
| What is the measurable wrong or right outcome? | test: `Then` |
| What causes it, and what is the effect? | test: `Mechanism` |
| Where does it **not** occur? | a separate test, with its own BDD |
| How do I reproduce the whole thing right now? | module: Steps to reproduce |
| Which tests must stay green, and why? | module: How to verify the fix |

The negative space is mandatory, not optional. A defect is only understood once
its boundary is stated, so the conditions under which the behaviour is correct
must be captured as their own tests, not as prose. A rejection test without a
paired non-rejection test states half a rule.

### Module docstring

The module docstring carries the shared context so it is written once rather
than repeated in every function. Required sections:

```text
Failure scenario   the defect in plain language, with the concrete source
                   input and the wrong output, quoted exactly
Cause and effect   the cause as a code fact, the effect as a domain fact
Data to reproduce  the exact records, fixtures, or synthetic shapes used, and
                   whether the defect is reproduced in production data or is
                   latent
Steps to reproduce a runnable command or snippet, with the output it produces
                   today
How to verify fix  what turns green, what must stay green, and why
```

State plainly whether the defect is observed in real data or is latent. Writing
a latent contract as though it were a live incident misleads every later reader
into over-prioritising it, and writing a live incident as latent does the
reverse.

### Test function docstring

BDD carries this, with one addition. The required shape is:

```text
Scenario:  one line, the single behaviour under test
Given:     the data and the concrete example, including its provenance
When:      the action, and where, when and how it is triggered
Then:      the measurable outcomes, one per assertion
Mechanism: cause to effect, the one thing Given/When/Then cannot express
Test Condition: the executable contract
```

### One test, one test condition

Do not stretch a single `Given/When/Then` to cover several behaviours. A test
verifies one condition. When a behaviour has a positive and a negative case,
write two tests, not one test with two clauses.

This is what makes the rest work. Once each test owns exactly one condition:

- `Given` has room to name the data and where it came from, not just its shape;
- `When` has room to say where, when and how the behaviour is triggered, which
  is the reproduction path a reviewer re-runs;
- `Then` maps one to one onto assertions, with nothing left implicit.

A `Given` that reads "four logical entries" is incomplete. A `Given` that reads
"course_B6041 requirements line 23, four logical entries, review_only True"
names the example and its provenance, so a reviewer knows whether the case is
real corpus data, a committed fixture, or a synthetic shape, and can judge the
test's weight accordingly.

### Negative cases are separate tests

The conditions under which the behaviour is correct are their own tests. A
rejection test without a paired non-rejection test states half a rule.

Do not fold the negative case into the positive test's `Then`. Give it its own
`Scenario`, its own data in `Given`, and its own `Test Condition` explaining why
that case must keep working. This is also what protects against an over-broad
fix: the failing test says what must change, the passing test says what must
not, and a fix that satisfies only the first is caught.

### Mechanism is the one required addition

`Given/When/Then` is deliberately black box. It describes observable behaviour
and is silent about implementation by design, which is its strength when
specifying a feature and its one gap when pinning a defect.

`Then` can state that the output is wrong. It cannot state that a connector is
computed before a duplicate check and then discarded by a `continue`, or that a
member count and a code list are produced by two different projections and then
combined. That fact is what tells a reviewer whether the test targets the real
cause or a coincidence that will drift away at the next refactor.

So add `Mechanism` below `Then`. Keep it to cause and effect for this specific
case, in terms a reviewer can check against the code.

### What belongs in the module docstring instead

Some facts are about the suite, not about any one behaviour, and repeating them
in every function is noise. Keep these at module level:

- the failure scenario narrative, with the source input and wrong output;
- the shared reproduction command and the output it produces today;
- provenance summary, and whether the defect is reproduced or latent;
- which tests must stay green, and why, so an over-broad fix is caught.

The last one has no home in a single test docstring, because it is a statement
about the relationship between tests.

### Review checklist

Reject the change until every answer is yes:

1. Can a reviewer state the defect after reading only the module docstring?
2. Is the concrete input and the wrong output quoted, not paraphrased?
3. Does each test verify exactly one condition?
4. Does `Given` name the data and its provenance, not only its shape?
5. Does `When` say where, when and how the behaviour is triggered, closely
   enough that a reviewer can re-run it?
6. Does each test carry a `Mechanism` naming the cause, not just the symptom?
7. Is the negative case a separate test with its own BDD, rather than an extra
   clause on the positive test?
8. Is it stated whether the defect is reproduced in real data or latent?
9. Does each `Then` line map to a visible assertion?
10. Is it stated at module level which tests must stay green, so an over-broad
    fix is caught?

---

## Mandatory Rule: Test Boundary Conditions

Every numeric boundary, service limit, capacity limit, timeout, retry count,
batch size, page size, token limit, string length limit, and concurrency limit
must have explicit boundary tests.

This is mandatory whenever the code contains a value such as:

- `-1`, `0`, `1`
- minimum or maximum accepted values
- `min - 1`, `min`, `min + 1`
- `max - 1`, `max`, `max + 1`
- provider limits such as `96`, `512`, `1000`
- configured limits such as worker count, timeout, retry count, queue size,
  batch size, token count, page size, or string length

### Required Boundary Coverage

For each numeric limit, tests must prove the intended behaviour at the edge:

| Boundary | Required expectation |
|----------|----------------------|
| `-1` | Rejected when the domain is non-negative or positive-only |
| `0` | Rejected or accepted according to the explicit domain rule |
| `1` | Accepted when it is the minimum valid positive value |
| `min - 1` | Rejected |
| `min` | Accepted |
| `min + 1` | Accepted unless another rule forbids it |
| `max - 1` | Accepted |
| `max` | Accepted |
| `max + 1` | Rejected, split, throttled, paginated, or bounded by explicit policy |

The test must check the caller's real execution path, not only the helper where
the limit is defined. A lower-level provider wrapper is not sufficient coverage
for an orchestration layer that fans out work.

### Magic Numbers Must Become Named Test Targets

Do not leave important numbers as unexplained literals in tests. If production
code uses a provider or product limit, the test should name the reason:

```python
COHERE_BEDROCK_MAX_TEXTS_PER_BATCH = 96
```

If the production module exposes a constant, import it instead of duplicating
the number. If the constant is private, the test name and BDD docstring must
still explain the boundary being tested.

### Incident-Shape Regression Tests

When a bug is caused by exceeding a boundary, add a regression test using the
same shape that failed, not only a smaller synthetic case.

Example:

```python
async def test_batch_load_blob_with_more_than_96_files__does_not_exceed_limit() -> None:
    """Scenario: S3 batch load receives more files than the Cohere safe limit.

    Given:    A DBMS S3 prefix contains 147 JSON chunk files.
    When:     batch_load_blob() loads the prefix with concurrency capped at 96.
    Then:     All 147 files are processed.
    Then:     Active load/embed/upsert work never exceeds 96.
    """
```

This is required because the implementation mechanism may be correct in a small
unit test while the production failure only appears at the real boundary.

### Review Checklist

When reviewing tests, reject the change until these questions are answered:

1. What are the minimum and maximum valid values?
2. What happens at `-1`, `0`, and `1`?
3. What happens at `max + 1`?
4. Is the expected behaviour validation, splitting, pagination, throttling,
   retry, bounded concurrency, or explicit failure?
5. Does the test cover the layer that consumes the limit?
6. If this is a regression, does the test reproduce the incident scale or shape?

---

## Mandatory Rule: Every Function Must Have Tests

Whenever a new Bash function is created, a corresponding **BATS test must be
added under the repository test directory**.

Rules:

1. Every reusable function must have **at least one unit test**.
2. Tests must live under:

```
shared-tool/tests/
```

3. The test should be placed in the **directory matching the module location**.

Example mapping:

| Function Location | Test Location |
|------------------|--------------|
| `aws/authentication/_aws_session_utility.sh` | `tests/aws/authentication/` |
| `aws/s3/_s3_common.sh` | `tests/aws/` |
| `azure/authentication/*.sh` | `tests/azure/authentication/` |
| `bash/_utility.sh` | `tests/bash/` |

4. If the corresponding directory does not exist, it **must be created**.

Example:

```
mkdir -p shared-tool/tests/aws/authentication
```

5. Tests must verify both:

- **success paths**
- **failure or edge cases**

6. All tests must follow the **BDD comment convention** described above.

---

## Enforcement

The repository contains a guard test:

```
tests/bash/enforce_bats_bdd_convention.bats
```

This test ensures:

- All BATS tests include Scenario/Given/When/Then blocks.
- Test documentation remains consistent across the repository.

The test runner (`tests/run_all.sh`) executes this check **before all other
tests**, causing CI to fail if documentation rules are violated.

---

## Mandatory Rule: Spellcheck Bash Tests and Scripts

All Bash scripts and BATS tests must pass a basic **spell‑check** to prevent
typos in comments, help text, and user‑facing messages.

Scope:

```
shared-tool/**/*.sh
shared-tool/tests/**/*.bats
```

Rules:

1. New or modified Bash scripts must be spell‑checked.
2. BATS tests must also be spell‑checked because they contain documentation
   and BDD comments.
3. Typos in user‑facing messages, help text, or comments must be corrected
   before merging.

Recommended tools:

```
codespell
aspell
```

Example usage:

```
codespell shared-tool
```

Agents and contributors should run spell‑check when:

- creating new Bash utilities
- modifying help text or error messages
- adding BATS tests

This ensures the repository remains professional and documentation remains
clear and readable.

---

## Example from This Repository

```
# Scenario: Valid AWS session already exists.
# Given:    AWS_PROFILE matches the role and cache is valid.
# When:     _aws_session_is_role_matched is executed.
# Then:     Function returns success (0).
@test "valid session returns success" {
  export AWS_PROFILE="roleA"
  run _aws_session_is_role_matched "roleA"
  [ "$status" -eq 0 ]
}
```

---

This convention applies to all directories under:

```
shared-tool/tests/
```

and should be followed by both **developers and automated coding agents**.

## Legacy Python Example

The following older example is retained only to show the expected docstring
shape. New tests must follow the stronger measurable `Then` and `Test Condition`
rules above.

```
def test_config_from_args_loads_env_defaults(monkeypatch: pytest.MonkeyPatch) -> None:
    """Scenario: Load default values for optional config when env vars not set.

    Given:    Environment has AWS_REGION, CANARY_SSE_TIMEOUT, CANARY_LOCAL_PORT,
              CANARY_SKIP_TLS, CANARY_SKIP_TRACE all unset (removed).
              CLI args provide required fields: ec2_instance_id="i-xyz",
              alb_dns="alb.test", ddb_job_table="table",
              and optional fields ddb_job_log_table=None, cw_frontend=None,
              cw_agent=None (simulating omitted optional args).
    When:     Config.from_args() is called.
    Then:     Config is populated with default values:
              region="ap-southeast-2" (hardcoded default)
              sse_timeout=90 (hardcoded default)
              local_port=18443 (hardcoded default)
              skip_tls=False (hardcoded default)
              skip_trace=False (hardcoded default)
              ddb_job_log_table="" (None coerced to empty string)
              cw_frontend="" (None coerced to empty string)
              cw_agent="" (None coerced to empty string)

    Test Condition: With optional environment variables absent and optional CLI
    values set to None, Config.from_args() must return exactly:
    region == "ap-southeast-2", sse_timeout == 90, local_port == 18443,
    skip_tls is False, skip_trace is False, ddb_job_log_table == "",
    cw_frontend == "", and cw_agent == "".
    """
```

---
# Note

## Test-able

Look for the ambiguities or decisions left undecided to verify if test-able.
