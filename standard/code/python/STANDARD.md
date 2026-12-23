# Module Dependency Direction

This applies the system dependency principles in `../../system/DESIGN.md`.

This is a basic programming design rule.

Reusable upstream modules, including SDKs, libraries, src/service, and src/lib, define contracts. Downstream modules may import them. Upstream modules must never import
downstream implementations.

Allowed:    upstream <- downstream
Forbidden:  upstream <-> downstream

Mutual dependencies destroy ownership and produce cyclic, tangled, unmanageable dependency hell. Modules become difficult to understand, test, replace, and reuse.

## Dependency Injection

Dependency injection enforces the direction:

1. Define the interface upstream.
2. Implement it downstream.
3. Construct and inject the implementation at the composition root.

upstream interface <- downstream implementation <- composition root

Upstream code knows only its interface. It does not import, construct, or locate the downstream implementation.

Globals, singletons, service locators, compatibility facades, and runtime imports hide reverse dependencies. They bypass injection and recreate the same dependency cycle.

# Python Implementation Standards

# Style

## 1. Standard
PEP 8 and [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) apply.

Use `ruff` and `pylint` as the canonical linters. All code must be 100% clean.
Suppress only known false-positives; always add a comment explaining the suppression.

```python
result = some_call()  # pylint: disable=no-member  # dynamic attr set by metaclass
```

Line length: **100 characters maximum**.

## 2. Logging

Logs must reveal exactly what occurred. Events must be supported by evidence.

Python code must implement the system observability rule from
`../../system/DESIGN.md`: boundary-crossing code tells a small,
structured execution story that can be filtered by the current request, job, or
operation identifier.

Use lazy percent-style formatting for logging calls. Pass the message template
and arguments separately so Python only formats the message if the log record is
emitted.

```python
logger.debug("User %s logged in from %s", username, ip_address)
```

Do not use f-strings, `.format()`, or eager `%` interpolation inside logging
calls.

```python
# Bad
logger.debug(f"User {username} logged in from {ip_address}")
logger.debug("User {} logged in from {}".format(username, ip_address))
logger.debug("User %s logged in from %s" % (username, ip_address))
```

For expensive payload rendering, such as JSON debug dumps, guard the work with
`logger.isEnabledFor(logging.DEBUG)` before calling `json.dumps()`.

```python
if logger.isEnabledFor(logging.DEBUG):
    logger.debug(
        "Provider payload: %s",
        json.dumps(payload, indent=4, default=str, ensure_ascii=True),
    )
```

Boundary-owning code that calls providers, databases, queues, subprocesses,
LLMs, parsers, or other external systems must log at the boundary, not scatter
duplicate logs across every caller. Prefer one choke point such as
`_call_provider()`, a decorator, middleware, or adapter method.

For each request-scoped boundary operation, logs must make the execution path
filterable and understandable:

- emit `DEBUG` when the operation starts if start visibility is useful for long
  or remote work
- emit `INFO` when the operation completes successfully
- emit `WARNING` when the operation is denied, rejected, degraded, retry
  exhausted, or translated into an expected domain error
- emit `ERROR` or `logger.exception()` when an unexpected failure prevents the
  workflow from completing correctly

Use structured `extra={...}` fields for operational facts. Include the available
correlation identifier through the process logging context or explicitly in
`extra`, plus the component/provider, operation name, outcome, duration when
known, and sanitized error category on failure.

Follow DESIGN.md's [failure-diagnostic guidance](../../system/DESIGN.md#observable-execution-tell-the-request-story).
Keep verified fixes or optional diagnostic hints concise, using safe structured
fields or message text; leave procedures to runbooks.

```python
started = time.perf_counter()
logger.debug(
    "provider operation started",
    extra={"provider": "example", "operation": "ListThings"},
)
try:
    result = await call_provider()
except ProviderError as exc:
    logger.warning(
        "provider operation failed",
        extra={
            "provider": "example",
            "operation": "ListThings",
            "duration_ms": int((time.perf_counter() - started) * 1000),
            "error_type": type(exc).__name__,
            "error_code": safe_error_code(exc),
        },
    )
    raise
logger.info(
    "provider operation completed",
    extra={
        "provider": "example",
        "operation": "ListThings",
        "duration_ms": int((time.perf_counter() - started) * 1000),
    },
)
```

Do not log raw tokens, authorization headers, credentials, cookies, full SDK
payloads, broad config objects, or large user data. Log identifiers, operation
names, sanitized categories, safe provider error codes, and durations.

## 3. Documentation

### Module Docstring

Module docstrings are a first-order engineering contract, not decorative text.
Do not force new developers to reverse-engineer the concept, idea, mechanism,
what the module does, why it exists, or how it works from implementation code.
If a module owns a boundary, policy, state transition, or non-obvious domain
mechanism, the docstring must explain the core model before any code must be
read.

Every module begins with a docstring that includes:
- Purpose in one sentence.
- A **dependency table** listing runtime and optional packages.
- A **call/data-flow diagram** showing how the public entities relate.
- A **pipeline/helper map** after the call/data-flow diagram when the module has
  secondary utilities, compatibility helpers, formatters, scanners, or recursive
  collectors. This map must explain where those helpers sit in the pipeline and
  why they exist, so new developers do not have to scroll through the file to
  reverse-engineer how helper functions relate to the public entry point.
- A **core mechanism** section for boundary-owning or policy-owning modules,
  naming the input concepts, decision contract, outputs, and allowed outcomes.
- For boundary-owning modules, the rationale for why this module owns the
  concern, what it may import, what must not import it, and what responsibilities
  must not leak into it.

```python
"""Post-retrieval reranking utilities for RAG and LLM pipelines.

Dependencies
------------
| Package              | Required | Purpose                          |
|----------------------|----------|----------------------------------|
| litellm              | yes      | LLM completion gateway           |
| numpy                | yes      | nDCG score array operations      |
| pydantic             | yes      | Schema validation for judge JSON |
| scikit-learn         | yes      | ndcg_score reference impl        |
| sentence-transformers| optional | Cross-encoder model loading      |

Call Flow
---------
rerank_search_results()
    ├── [cross_encoder] → rerank_results_cross_encoder()
    │       └── build_result_document()
    └── [llm_judge]    → rerank_results_llm_judge()
            ├── requeset_result_with_llm()
            │       └── build_result_document()
            └── select_top_reranked_results()
"""
```

The call/data-flow diagram shows the primary path. The pipeline/helper map
explains supporting functions that do not naturally appear in the tree. If a
module contains similarly named helpers, compatibility projections, recursive
collectors, defensive coercion helpers, or multiple scanners with different
semantics, the map must state each helper category's role and when it is used.

### Module Boundary Validation

Every new Python module and every Python module split must be reviewed against
the system boundary standard. The review must record a short boundary-leak
check for the module.

Use this format:

```text
Boundary-leak check:

- Aligns with ../../system/DESIGN.md:<line-or-section>.
- The module owns one concern: <specific concern>.
- It imports <allowed dependency category>, but <forbidden dependency category>
  does not import it.
- It does not <forbidden responsibility 1>, <forbidden responsibility 2>, or
  <forbidden responsibility 3>.
- No new boundary leak introduced.
```

For Python modules, this validation must match the module docstring. If the
review says the module does not own rendering, validation, transport, parser
calls, or workflow policy, the docstring must say the same thing and the imports
must support that claim.

Do not accept vague statements such as "keeps concerns separate." Name the
owned concern, allowed imports, forbidden imports, and forbidden behaviors.

### Function Docstring

Function docstrings must communicate the idea before they document the shape.
A new engineer should understand why the function exists and what concept it
protects before reading the body. Do not make the reader decode internal names,
compatibility terms, or domain shorthand before the docstring explains them.

Every function docstring includes:
- A summary that says what the function does in domain terms, not only what it
  returns mechanically.
- When the function implements a domain concept, boundary rule, compatibility
  mapping, or fail-closed decision, one short paragraph explaining that idea.
- `Args:` block — one line per argument; include meaning, constraint, and when
  to use. Do not only restate the type.
- `Returns:` block.
- `Raises:` block (if any).
- A `Usage::` section showing a concrete call example.

Avoid jargon-only summaries:

```python
# Bad
def _audit_obligation_kind(obligation: SourceObligation) -> str:
    """Return the externally reported audit kind for one obligation."""
```

Explain the idea:

```python
# Good
def _audit_obligation_kind(obligation: SourceObligation) -> str:
    """Return the source requirement category name to show in logs.

    ``obligation.kind`` is the broad category of source requirement record, for
    example ``requirement``, ``constraint``, or ``replacement``. This helper
    only changes names when old log output must keep using an older category
    name.

    Args:
        obligation: Source requirement record being counted for debug output.

    Returns:
        The category name to display in logs and validation output.
    """
```

Useful docstrings answer these questions in order:

- What real problem does this function solve?
- What input concept does it consume?
- What output concept does it produce?
- What does it deliberately not do?

For small pure helpers, a short docstring is fine. For functions that cross a
boundary, translate data shape, preserve compatibility, infer source semantics,
or decide validation outcomes, the docstring must name the governing idea in
plain engineering language.

```python
def rerank_search_results(query: str, results: list[dict], ...) -> list[dict]:
    """Dispatch reranking to a named strategy and return the filtered result list.

    Args:
        query:    Original user query that defines relevance.
        results:  Candidate retrieval-result dicts (must contain 'url', 'title',
                  'content', 'published_date').
        strategy: Backend to use — "cross_encoder" or "llm_judge".

    Returns:
        Results sorted by descending relevance score, filtered to >= min_score,
        capped at `limit` when given.

    Raises:
        ValueError: When `strategy` is not a recognised backend.

    Usage::

        top = rerank_search_results(
            query="python async patterns",
            results=search_hits,
            strategy="llm_judge",
            min_score=0.70,
            limit=5,
        )
    """
```

### Inline Comments

Add a comment when the logic is not self-evident from the code or helps new developer
to understand the purpose, rational, mechanism of a code block.

WHAT it does, WHY there, and mechanism/algorithm employed.
Use code-block comments at the point where a future maintainer would otherwise
have to reverse-engineer the concept, idea, mechanism, what it does, why it is
there, or how it works. Boundary cuts, compatibility projections, outcome
mapping, severity mapping, retry/status gates, and data-shape translation must
name their governing contract in the code block that implements them.

```python
# Normalise to float so downstream comparisons never fail on NumPy int64 labels.
return float(sum(top_k) / max(1, len(top_k)))
```

### Rationale Comments For Boundaries And Non-Obvious Blocks

Comments must explain code that a capable new developer cannot infer quickly
from names, types, and local control flow.

Use comments for:

- Boundary rationale: why this module, class, function, union, or allow-list
  owns this concern.
- BNF, protocol, provider API, or persisted-schema mapping: which external
  syntax or rule the code mirrors.
- Non-obvious mechanism: what the block does, why it exists, and how it works.
- Risk containment: why a narrower implementation is intentional.
- Rejected alternatives: only when choosing the wrong alternative is likely.

Do not write comments that merely restate the code.

Bad:

```python
# Loop over items.
for item in items:
    process(item)
```

Good:

```python
# BNF allows EXCEPT only with list_without_and. Enforce that here so
# parent rule validation can treat ExclusionQualifier as structurally valid
# without re-checking list connector semantics.
if self.type == "ExclusionQualifier" and self.course_list.operator in {"and", "plus"}:
    raise ValueError("ExclusionQualifier.course_list requires list_without_and")
```

For non-obvious blocks, use the WHAT / WHY / HOW test:

```text
WHAT: What does this block protect, compute, route, or enforce?
WHY:  Why is this block needed at this boundary?
HOW:  What mechanism or algorithm does it use?
```

A comment is sufficient when it lets a new developer answer those three
questions without reading unrelated modules.

Boundary comments are mandatory when:

- a module intentionally does not import another nearby module
- a class maps to BNF, wire protocol, provider API, or persisted schema
- a union or allow-list represents an external grammar or policy
- code rejects a valid schema shape because codegen or parser support is not
  available yet
- a compatibility path exists temporarily

Use tables and ASCII diagrams in docstrings wherever a visual layout conveys
structure more clearly than prose.

## 4. Naming Conventions

Word navigates thought. A name must tell what it is and what it does, so the
code self-explains — recreating the author's thought process in the reader's mind.

### Principles

| Kind        | Rule                               | Example                                              |
|-------------|------------------------------------|------------------------------------------------------|
| Module      | Noun describing the domain         | `reranking`, `embeddings`                            |
| Class       | Noun, singular                     | `RelevanceJudge`, `RankingMetrics`                   |
| Function    | `<verb>_<object>`                  | `build_result_document`, `evaluate_ranking_results`  |
| Variable    | Descriptive noun (no `tmp`, `val`) | `relevance_labels`, `score_key`                      |
| Boolean var | Adjective or `is_`/`has_` prefix   | `is_relevant`, `answer_useful`                       |
| Constant    | `UPPER_SNAKE_CASE`                 | `DEFAULT_MIN_SCORE`                                  |

### Function Naming Rationale

A function is an action. Pick the verb that matches the action category:

| Action category        | Verb       | Example                        |
|------------------------|------------|--------------------------------|
| Create / assemble      | `build`    | `build_result_document`        |
| Compute / derive       | `compute`  | `compute_ndcg_score`           |
| Score and reorder      | `rerank`   | `rerank_results_cross_encoder` |
| Filter / keep subset   | `select`   | `select_top_reranked_results`  |
| Evaluate / measure     | `evaluate` | `evaluate_ranking_results`     |
| Ask an external system | `request`  | `requeset_result_with_llm`     |

Use the **same verb** for the same action category across the codebase.
Consistency lets readers predict names before they search.

Each function can be tested, replaced, or reused independently.

## 5. Function and Block Length

| Unit               | Limit                                   |
|--------------------|-----------------------------------------|
| Function body      | 25 lines (excl. comments and docstring) |
| Nested block depth | 3 levels max                            |

If a function exceeds 25 lines, extract the excess into a named helper.
Do not use this rule as an excuse to over-engineer a small fix. A narrow
requirement should usually remain a narrow change. Add helpers or abstractions
only when they reduce real duplication, clarify non-obvious logic, or isolate
meaningful risk.

## 6. Line Length

**100 characters maximum.**

Use implicit line continuation inside brackets rather than backslash continuation.

```python
reranked = [
    {**dict(result), score_key: float(score)}
    for result, score in zip(results, scores)
]
```
---
# Structure 

Code is organised into modules that are decoupled, single-responsibility, and
independent of external dependencies. The foundation of this structure is the
**pure function**.

## Module Boundaries

Give each file one job. A reader should be able to understand it without
having to remember how unrelated code works.

Keep every Python file, including tests, **under 1,000 lines**. Count all
lines, including imports, docstrings, comments and blank lines.
At about 20 functions, check whether the file still has one job.
Split it sooner if it becomes hard to follow.

Keep related functions together. Move a separate job into its own module.
Put private helpers in a clearly named file such as `_unit_rows.py`.
Give each module a matching test file. Keep useful documentation and spacing.

A boundary is the line where one concern, dependency type, or ownership area
ends and another begins. Keep boundaries visible in the module structure, not
hidden inside long files.

Entry-point modules must stay thin. They should parse inputs, wire dependencies,
and delegate to responsibility-specific modules. Business logic, transport
clients, persistence access, rendering, configuration loading, and formatting
belong in separate modules when they are distinct concerns.

Boundary rules:

| Boundary type       | Rule |
|---------------------|------|
| Entrypoint boundary | Entrypoints wire modules together; they do not contain business logic. |
| Domain boundary     | Domain logic must not know HTTP, AWS, databases, Chainlit, CLI, or env vars. |
| Transport boundary  | HTTP/SSE/SQS clients translate wire protocols into plain Python data. |
| Persistence boundary| Database code owns queries, scans, deserialisation, and storage errors. |
| Rendering boundary  | UI/CLI formatting owns presentation only; it must not perform business decisions. |
| Config boundary     | Environment parsing stays in config modules; other modules receive values. |
| Type boundary       | Shared schemas/types live in one place and are imported by both sides. |
| Policy boundary     | One public module owns rule ordering and fallback; isolated rules decide or decline. |

When a module crosses a boundary, split it. Examples:
- A Chainlit handler that also scans DynamoDB must be split into UI and
  persistence/observer modules.
- A CLI command that also compiles domain policy must be split into entrypoint
  and domain modules.
- An AWS client that also formats markdown output must be split into client and
  rendering modules.

For a family of independently changing policy rules, consumers call one public
policy module. That module keeps a small explicit ordered list, asks each
isolated rule to decide or decline, and owns fallback behavior. Adding,
removing, or reordering a rule must not require consumer changes. Prefer plain
modules and functions; do not build a plugin framework unless runtime discovery
is required.

Recommended module split:

| Responsibility       | Example module names                  |
|----------------------|---------------------------------------|
| Entrypoint / wiring  | `main.py`, `cli.py`, `api.py`         |
| Runtime config       | `config.py`, `settings.py`            |
| External clients     | `client.py`, `gateway.py`, `provider.py` |
| Domain logic         | `service.py`, `workflow.py`, `policy.py` |
| Persistence          | `repository.py`, `store.py`           |
| Rendering / output   | `render.py`, `formatter.py`, `view.py` |
| Shared types         | `schema.py`, `models.py`, `types.py`  |

```text
Bad:
    main.py
        - parses CLI args
        - reads env vars
        - opens AWS clients
        - calls HTTP APIs
        - transforms domain data
        - renders UI output

Good:
    main.py       -> entrypoint and dependency wiring only
    config.py     -> env/config loading
    client.py     -> HTTP/AWS calls
    service.py    -> domain orchestration
    render.py     -> display formatting
    schema.py     -> shared data models
```

## 7. Immutable
Immutable data structures are preferred. If a function must mutate, it should do so
on a local copy of the data, never mutating an argument in-place.
This ensures that functions do not have side effects that can lead to unexpected
behaviour or bugs. Immutable data also simplifies reasoning about the code,
as it guarantees that data will not change unexpectedly.

## 8. Pure Function

A function has no state or memory of its own. It holds nothing between calls —
no cache, no counter, no reference to an external system. Its only inputs are its
parameters; its only output is its return value. Given the same arguments it always
produces the same result.

```
             ┌─────────────────────────────┐
parameters ─►│   no internal state         ├──► return value
             │   no hidden memory          │
             │   no external dependency    │
             └─────────────────────────────┘
```

This property is called **referential transparency**: the function call can be
replaced by its return value without changing the meaning of the program.

Consequences:
- The function is fully described by its signature — no hidden knowledge required.
- The function is unconditionally testable — no environment to set up or tear down.
- The function is composable — its output can be passed directly to any function
  that accepts its type.

When a function must interact with an external system (an LLM, a database, a clock),
that system is passed in as a parameter — never constructed or imported inside.
This is Dependency Injection (§9) and Separation of Concerns (§10) as direct
consequences of the pure-function requirement.

## 9. Dependency Injection

Modules must not import or construct their own tools, config, or clients at
module scope. Every external dependency (configurations, external systems) must
be **passed in** as a parameter.

Note: Knowledge is a dependency. If a function relies on knowledge of a specific 
LLM provider, that knowledge is a hidden dependency that violates the principle. 
The caller must control the choice of LLM model and the module be provider-agnostic.

```python
# Bad — hidden coupling to the knowledge of a specific LLM provider
response = litellm.completion(model="openai/gpt-4o-mini", ...)

# Good — caller controls the model; module is provider-agnostic
def request_result_with_llm(query: str, result: dict, model: str) -> RelevanceJudge:
    response = litellm.completion(model=model, ...)
```

## 10. Separation of Concerns

One function, one responsibility. If a function does two things, split it.

```
build_result_document()       — format one result into text
request_result_with_llm()     — call LLM for one result
rerank_results_llm_judge()    — apply judge across all results
select_top_reranked_results() — filter by score threshold
```

## 11. Storytelling

A function should be a story telling where the flow of the child functions
in the parent function block tells what is going on, with each child function
has clear single simple responsibility at its name and contract (arguments).

Good:
```python
# =========================================================================
# Private poll logic
# =========================================================================
async def _poll_once(self) -> None:
    """Receive one SQS message, parse it, and run the job lifecycle.

    max_messages=1 is deliberate: the agent processes one job at a time,
    so there is no benefit in receiving more than one message per poll.
    SQS long-polling (wait_seconds=poll_wait_seconds, default 20 s) reduces
    empty-receive API calls when the queue is idle.
    """
    message = await self._receive_next_job_in_message()
    if message is None:
        return
    job_id = await self._extract_job_id_or_delete_malformed_message(message)
    if job_id is None:
        return
    self._log_received_job_in_message(job_id)
    await self._dispatch_job_in_message(message, job_id)
```

Bad:
```python
# =========================================================================
# Private poll logic
# =========================================================================
async def _poll_once(self) -> None:
    """Receive one SQS message, parse it, and run the job lifecycle.

    max_messages=1 is deliberate: the agent processes one job at a time,
    so there is no benefit in receiving more than one message per poll.
    SQS long-polling (wait_seconds=poll_wait_seconds, default 20 s) reduces
    empty-receive API calls when the queue is idle.
    """
    # -- Receive one message from the shared job-in queue -----------------
    # receive() returns a list of Message objects. An empty list means the
    # queue was idle for the full wait duration -- return to let the loop
    # continue (and re-check _stopping).
    messages = await self._job_in_messaging.receive(
        max_messages=1,
        wait_seconds=self._config.poll_wait_seconds,
    )
    if not messages:
        return
    if self._stopping:
        log.info(
            "message receive completed after shutdown started; skipping dispatch",
            extra={
                "action": "poll_receive_after_stop",
                "worker_id": self._worker_id,
                "message_count": len(messages),
            },
        )
        return

    # -- There is exactly one message (max_messages=1) --------------------
    message = messages[0]

    # -- Parse job_id from the SQS message body ---------------------------
    # The frontend serialises {"job_id": "...", "payload": {...}} into the
    # SQS message body. A missing or malformed job_id is a permanent error --
    # delete the message and log so it does not block the queue.
    try:
        body = json.loads(message.body)
        job_id: str = body["job_id"]
        if not isinstance(job_id, str) or not _UUID4_RE.match(job_id):
            raise TypeError("job_id must be a UUID v4 string")
    except (json.JSONDecodeError, KeyError, TypeError):
        log.error(
            "malformed SQS message; deleting",
            extra={
                "action": "poll_malformed",
                "worker_id": self._worker_id,
                "message_json": _message_log_json(message),
            },
        )
        try:
            await self._job_in_messaging.delete(message.receipt_handle)
        except Exception:  # pylint: disable=broad-except
            log.warning(
                "failed to delete malformed SQS message; will be redelivered",
                extra={
                    "action": "poll_malformed_delete_failed",
                    "worker_id": self._worker_id,
                },
                exc_info=True,
            )
        return

    log.info(
        "message received",
        extra={
            "action": "poll_received",
            "worker_id": self._worker_id,
            "job_id": job_id,
        },
    )

    # -- Delegate the full job lifecycle to Application -------------------
    # Application creates a per-job Runner (AgentContext) internally and
    # drives execution. Director never touches Runner directly.
    await self._application.run_job(
        job_id=job_id,
        receipt_handle=message.receipt_handle,
        pipeline=self._pipeline,
    )
```

# Semantics

## 12. Type

Every function signature and every module-level variable must declare its type. 

```python
def precision_at_k(labels: list[int], k: int) -> float:
    ...
```

Prefer built-in generics (`list[int]`, `dict[str, Any]`) over `typing.List`
and `typing.Dict` (Python ≥ 3.9). See PEP 585.

Types validate **compositional correctness** — the kind and shape of data flowing
through the program. They are the static semantic layer of verification; tests
cover the behavioural layer.

# Code as Document

With the above principles applied, the code itself becomes a readable narrative
of the program's logic and structure. A reader should understand what is 
happening from a single glance — not from a comment.

---
# Error Handling

Repeated `try/except` blocks that perform the same translation — catch library
exception, log, re-raise as domain exception — violate DRY and scatter the
error boundary across the codebase. Pack the common handling into a
**decorator**: the error contract is stated once, each function body stays clean.

## 13. Error-Handling Decorator

### Problem — repeated try/except

```python
# Bad — same error translation duplicated in every AWS function
def fetch_secret(name: str, client: SecretsManagerClient) -> dict:
    try:
        return client.get_secret_value(SecretId=name)
    except ClientError as exc:
        code = exc.response["Error"]["Code"]
        logger.error("AWS error fetching '%s': %s", name, code)
        raise RuntimeError(f"AWS error {code}") from exc

def delete_secret(name: str, client: SecretsManagerClient) -> None:
    try:
        client.delete_secret(SecretId=name, ForceDeleteWithoutRecovery=True)
    except ClientError as exc:
        code = exc.response["Error"]["Code"]
        logger.error("AWS error deleting '%s': %s", name, code)
        raise RuntimeError(f"AWS error {code}") from exc
```

### Solution — decorator

```python
import functools
import logging
from collections.abc import Callable
from typing import TypeVar

from botocore.exceptions import ClientError

_F = TypeVar("_F", bound=Callable)  # pylint: disable=invalid-name  # short generic

logger = logging.getLogger(__name__)


def handle_aws_errors(func: _F) -> _F:
    """Translate botocore ClientError to RuntimeError, with one log entry.

    Apply to any function that makes AWS API calls. Catches ClientError, logs
    the function name, AWS error code and message (never secret values), then
    re-raises as RuntimeError so callers work against a stable exception type.

    Args:
        func: The decorated function. Must be a plain function or method —
              not a coroutine (async functions need an async wrapper).

    Returns:
        Wrapped function with identical signature.

    Raises:
        RuntimeError: When the underlying AWS call raises ClientError.

    Usage::

        @handle_aws_errors
        def fetch_secret(name: str, client: SecretsManagerClient) -> dict:
            return client.get_secret_value(SecretId=name)
    """
    @functools.wraps(func)
    def _wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except ClientError as exc:
            code = exc.response["Error"]["Code"]
            msg = exc.response["Error"]["Message"]
            logger.error("%s failed — AWS %s: %s", func.__qualname__, code, msg)
            raise RuntimeError(
                f"{func.__qualname__} failed — AWS {code}: {msg}"
            ) from exc

    return _wrapper  # type: ignore[return-value]


# Clean — each function body has zero error-handling boilerplate
@handle_aws_errors
def fetch_secret(name: str, client: SecretsManagerClient) -> dict:
    return client.get_secret_value(SecretId=name)

@handle_aws_errors
def delete_secret(name: str, client: SecretsManagerClient) -> None:
    client.delete_secret(SecretId=name, ForceDeleteWithoutRecovery=True)
```

### Rules

| Rule | Rationale |
|------|-----------|
| Always use `functools.wraps` | Preserves `__name__`, `__doc__`, `__qualname__` for introspection |
| Log inside the decorator, not the function | One log site; consistent format across all decorated functions |
| Never log argument values that may be secrets | Log only `func.__qualname__`, error code, and provider message |
| Re-raise as a domain exception | Callers depend on a stable type, not a library-internal type |
| One decorator per error domain | `handle_aws_errors`, `handle_db_errors` — never mix exception types |
| Narrowest possible `except` clause | Catch only what the decorated function can actually raise |

### When NOT to use a decorator

Use an inline `try/except` instead when:

- The handling is unique to that function (no pattern to reuse).
- The `except` clause must inspect the function's arguments to vary behaviour —
  that is a sign the abstraction is wrong.
- The function is a coroutine (`async def`) — use an `async`-aware wrapper.

---
# Verification

Validity of the code requires three dimensions:

| Dimension        | Question                                             | Validated by                            |
|------------------|------------------------------------------------------|-----------------------------------------|
| **Conformance**  | Does the code follow agreed rules and contracts?     | Linter (ruff, pylint), style guide      |
| **Correctness**  | Does the code express the intended semantics?        | Type system (static), tests (behavioural) |
| **Completeness** | Does the code handle all required cases?             | Tests, exhaustiveness checking          |

## 14. Linting

All code must pass `ruff check` and `pylint` with a score of 10/10.
Configure both tools in `pyproject.toml`. Suppress only genuine false-positives
and always add an inline comment explaining the suppression.

```python
# pylint: disable=too-few-public-methods  # Pydantic model; methods generated by metaclass
class RankingMetrics(BaseModel):
    ...
```

## 15. Tests

Every function must have a corresponding test module. Every path through the
function — including all branches, error paths, and strategy options — must be
exercised by at least one test. Use parameterised tests to cover multiple
conditions without duplication.

Put shared corpus paths and expensive immutable setup in named `conftest.py`
fixtures. Do not encode repository layout with `Path(__file__).parents[n]` in
individual tests.

### Filesystem Execution Namespace

Python filesystem boundaries are one implementation of the general execution-
namespace contract in `../../system/DESIGN.md`:

- keep each application resource suffix relative to the discovered namespace
  root; when invoked below that root, represent the root itself relative to the
  invocation directory before combining the two
- use `pathlib.Path` and the standard-library path functions so the host OS owns
  separators and native representation
- use `resolve()`, `realpath()`, or an absolute path only inside the boundary
  adapter to discover the root or verify containment; do not expose that host
  path as the application contract
- reject an absolute resource name supplied across the namespace-selection
  contract, a missing discovery root, or a path outside the selected namespace;
  a provider-native absolute root may exist privately inside its adapter
- inject the root or derived path into consumers instead of repeating discovery

Tests must construct their own namespace and working directory. Cover root and
nested invocation, each rejection guard, and the invariant that every derived
physical target remains beneath the selected namespace. A test must not pass
only because pytest happened to start inside the source repository.

### Test Condition

A test condition is a joint statement of two constraints:

1. A constraint that the **input** must satisfy.
2. A constraint that the **output** (the map of input through the function) must satisfy.

| Field              | Description                                                  |
|--------------------|--------------------------------------------------------------|
| Requirement ID     | Traceability identifier for the behaviour being verified     |
| Input              | The specific value(s) provided to the function               |
| Input constraint   | The rule the input must satisfy to be a valid argument       |
| Output             | The expected result or side-effect                           |
| Output constraint  | The rule the output must satisfy                             |

### Boundary Condition

The upper or lower limit of an input or output constraint.

- Verify the function **rejects** inputs outside the boundary and raises the
  documented error.
- Verify the function **never produces** output outside the boundary.

### Test Case

A sequence of steps that exercises one or more test conditions and asserts the result.

### Edge Cases

Test cases that probe behaviour at or beyond boundary conditions:

| Kind               | Definition                                                 | Example                                            |
|--------------------|------------------------------------------------------------|----------------------------------------------------|
| **Error case**     | Expected outlier — caller violates a documented constraint | `k=0`, empty list, `score=1.5`                     |
| **Exception case** | Unexpected outlier — the environment fails, not the caller | Network down, memory exhausted, HTTP payload > RAM |

### Test Function Naming

`test_<function_name>__<scenario>` — double underscore separates function from scenario.

## 16. Coverage

Aim for 100% line and branch coverage on all functions. Use `pytest-cov` to
measure and report. Every line of code, every branch, and every error path must
be executed by at least one test case.
