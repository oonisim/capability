# Go Implementation Standards

**Write Go that a new developer can understand from its names, its contracts and
one glance at each function.** This standard applies the same design principles as
the [Python standard](../python/STANDARD.md) and expresses them in idiomatic Go.

Every rule below serves one of three aims:

| Aim | Means |
|---|---|
| A change stays local | One-way dependencies, one responsibility per package and function |
| A reader predicts behaviour without opening the body | Names, contracts, explicit types, short functions |
| A failure can be traced to its cause | Errors with context, atomic updates, one `request_id`, tests |

**Applies to** all Go code written or changed by a person or an AI agent. Generated
code is exempt. Existing code is brought into line when it is changed, within the
scope of that change.

**Before coding,** go through each applicable standard clause by clause. In the design
document, map every required clause to the package that implements it and the test that
proves it. A clause without both is a gap in the plan.

**Done means** every command in [Verification](#verification) passes and every question
in the [Review Checklist](#review-checklist) is answered yes. Report any check that was
not run.

**Needs the repository owner's decision:** an exception to a rule, a weaker lint
setting, or a choice between requirements that conflict. An agent reports these and
does not settle them itself.

## 1. Base Standard

The [Google Go Style Guide](https://google.github.io/styleguide/go/) applies:
[Guide](https://google.github.io/styleguide/go/guide),
[Decisions](https://google.github.io/styleguide/go/decisions) and
[Best Practices](https://google.github.io/styleguide/go/best-practices).
It builds on [Effective Go](https://go.dev/doc/effective_go).

This document does not repeat those rules. It adds the house rules below. Where a
house rule is stricter, the house rule wins:

| Topic | Google | House rule |
|---|---|---|
| Function length | No limit | [25 lines](#5-function-and-block-length) |
| File length | "Many thousands of lines" is too long | [Under 1,000 lines](#6-package-boundaries) |
| Comments | Package comment required | [Every file explained in plain words, with a flow diagram](#3-documentation) |
| Test documentation | Descriptive names | [Scenario/Given/When/Then](#14-tests) |

Line length follows Google: there is no fixed limit. Shorten a long line by
naming a value or extracting a function, not by wrapping it.

System-level rules come from [DESIGN.md](../../system/DESIGN.md),
[SERVICE_LAYER.md](../../system/SERVICE_LAYER.md) and
[SECURITY.md](../../system/SECURITY.md).

These terms have one meaning throughout:

| Term | Meaning |
|---|---|
| Boundary | The line between two packages, processes or systems, crossed only through a contract |
| Contract | The types, interfaces and errors that callers rely on |
| Domain | The rules of the problem, independent of any technology |
| Provider | A package that connects one external technology to a contract |
| Composition root | The `cmd/<name>` package, which constructs the other packages and connects them |

---

# Design

## 2. Package Dependency Direction

A change should affect as little code as possible. When dependencies run only
downwards, changing a package can affect only the packages above it. If two packages
import each other, neither can be understood, tested or changed alone.

Each package therefore owns one responsibility and belongs to one layer.
**Dependencies run one way, from top to bottom: a package imports only packages in
the layer directly below it.** Packages in the same layer never import each other, in
either direction.

```text
Layer 1          A              Allowed:    A -> B, A -> C, B -> D, C -> D
               /   \
Layer 2       B     C           Forbidden:  A -> D   bypasses a layer
               \   /                        D -> B   reverses direction
Layer 3          D                          B -> C   crosses within a layer
```

Go rejects import cycles, but a graph without cycles is not yet layered:

| Constraint | Checked by the compiler | Required here |
|---|---|---|
| No circular dependencies | Yes | Yes |
| Every package assigned to a layer | No | Yes |
| No reverse dependency | No | Yes |
| No layer bypassed | No | Yes |
| No dependency within a layer | No | Yes |

Contracts sit in the lowest layer. A provider imports the contract it implements,
so providers sit in the layer above it. When two packages in
one layer need each other, move the shared concept down or let the layer above
connect them.

**One exception:** the composition root in `cmd/<name>` may import any layer, only
to construct and connect packages. Name each composition root by its exact path.

List the layers in the design document and enforce them with a test that inspects
imports. The standard library is outside the layers. A third-party module is also
outside them, but only the package that owns that technology may import it.

### Dependency injection

**Knowledge creates dependency.** Code that knows how to find or construct
another component cannot be used without it. A package declares what it needs; the
composition root decides what it gets.

```go
// Bad: the workflow knows the provider, its address and where the address is kept.
func SubmitReview(ctx context.Context, r Request) error {
	conn, err := nats.Connect(os.Getenv("NATS_URL"))
	...
}

// Good: the dependency is visible in the type and supplied by the caller.
type Workflow struct {
	jobs JobQueue
}

func NewWorkflow(jobs JobQueue) *Workflow { return &Workflow{jobs: jobs} }

func (w *Workflow) SubmitReview(ctx context.Context, r Request) error {
	return w.jobs.AddJob(ctx, r)
}
```

- Only the composition root reads flags and environment variables, constructs provider
  clients and chooses implementations.
- Convert raw settings into a typed, validated `Config` there. Fail at start if a
  required value is missing or malformed.
- Pass the clock, random source and logger in. Do not call `time.Now` or
  `slog.Default` inside rules that depend on them.
- Do not use package-level variables for state, clients or configuration.
- Do not use `init` functions.
- Only the composition root obtains credentials and tokens. Other packages receive a
  ready session. One that must renew it receives a function for that purpose, with a
  limit on attempts.
- Never pass a secret in a command argument, where any process can read it.

### Interfaces

- Define an interface when there is a real boundary or a second implementation,
  not in advance.
- Define only the methods the caller uses. Keep the interface in the caller's
  package unless sharing it would force another package to import the caller's
  rules. In that case, put it in a separate contract package. See
  [service layer architecture](../../system/SERVICE_LAYER.md#architecture).
- Accept interfaces and return concrete types.

---

# Style

## 3. Documentation

**The code is also a tutorial.** A developer who has forgotten Go, or never learned it,
can read a package from its first file to its last and understand both what the program
does and the Go it uses.

- Write simple, short, plain comments. Every document and comment follows
  [WRITING.md](../../documentation/WRITING.md): the point first, the idea before the
  detail, one word for one thing.
- Explain a term or Go feature where a file first relies on it, in one or two sentences.
  Do not explain it again in the same file.
- In `doc.go`, list the package's files in the order to read them.
- Keep documentation as text beside the code. Use Mermaid in Markdown and ASCII diagrams
  in Go comments.

Explain what the feature does for this code, starting from wording such as this:

| Go feature | Plain explanation |
|---|---|
| `go f()` | Starts `f` in a separate flow of execution called a goroutine. The caller continues without waiting for `f`. |
| `chan` | A pipe that hands values from one goroutine to another. |
| [`select`](https://go.dev/ref/spec#Select_statements) | Chooses at random among ready channel operations. If none is ready, it runs `default` if present or waits. |
| `defer` | Saves a call and its arguments now. Runs the call when the function returns or a failure called a panic stops it. [`os.Exit`](https://pkg.go.dev/os#Exit) skips these calls. |
| `context.Context` | Carries "stop now" and the time limit to everything this call starts. |
| `sync.Mutex` | A lock. Only one goroutine at a time may pass. |
| `value, err := f()` | `f` returns its result and an error. `err` is `nil` when it worked. |
| `fmt.Errorf("...: %w", err)` | Adds what we were doing, and keeps the original error inside. |
| `func (q *Queue) Name()` | A method: a function that belongs to a `Queue`. `*` means it works on the original, not a copy. |
| `interface` | A list of methods. Any type that has them fits; it need not say so. |
| Capital first letter | Makes a package-level name, field or method visible to other packages. Local variables stay local. |

### File comment

Every file starts with a comment that lets a reader understand it before reading any
code. State:

- what the file is for and why it exists;
- what it depends on, and why;
- an ASCII diagram of the execution flow.

```go
// This file lets one reviewer take one waiting job.
//
// Several reviewers may ask at the same moment. Think of a ticket counter: each
// ticket is handed out once, and nobody else can get the same one.
//
// Depends on:
//
//	contract   the shapes of a job and a session, shared with other packages
//	trace      adds the request ID to every log line
//
// Execution flow:
//
//	ClaimJob
//	   │
//	   ▼
//	fetchJob ──── no job ────► return ErrNoJob
//	   │ job
//	   ▼
//	markActive ── already taken ──► removeJob, then fetchJob again
//	   │ this caller won
//	   ▼
//	removeJob ──► return the job

package review
```

The blank line before `package` keeps this out of the generated package
documentation. A test file states instead what behaviour it protects, how to run it and
which tests must stay green after a fix.

### Package comment

Every package has one package comment, in `doc.go`, attached directly to the `package`
line. It describes the package as a whole:

- the responsibility the package owns, in one sentence starting `Package <name>`;
- why the boundary exists;
- what it may import, and what it must not import or do;
- how its main types or states relate, as an ASCII diagram;
- the order in which to read its files.

```go
// Package review enforces the rules of a code review session.
//
// It exists so that one place owns turn order and closure. Transport and storage
// supply data to these rules and never repeat them.
//
// May import: the contract and trace packages.
// Must not: import NATS or MCP packages, or read files, environment or the clock.
//
//	Submit ──► open ──Claim──► active ──Send(approved)──► closed
//	                             │  ▲
//	                             └──┘ Send(reply), turn passes
//
// Read in this order: session.go, claim_job.go, send_message.go.
package review
```

When adding or splitting a package, record what it owns and what it may import.
Use the [Module Boundary Validation](../../system/DESIGN.md#module-boundary-validation)
checklist and the [Python standard's review format](../python/STANDARD.md#module-boundary-validation)
to identify responsibilities that belong elsewhere.

### Function comment

Start the documentation for each exported function with its name. Test functions
use the [scenario format](#14-tests). Document unexported functions unless the
name and signature already say everything.

Explain the idea before the mechanics: the problem it solves, what it consumes
and produces, and what it deliberately does not do. Do not restate types.
Document what the signature cannot show:

- which errors a caller can test for;
- whether it is safe for concurrent use, when that is not obvious;
- what the caller must close or cancel;
- what happens when the context ends, if it is not simply returning `ctx.Err()`.

```go
// ClaimJob gives the oldest waiting job to one reviewer.
//
// Competing callers never receive the same job: the claim succeeds only if the
// job is unchanged since it was read. It does not wait for a job to arrive.
//
// It returns [ErrNoJob] when nothing is waiting.
func (q *Queue) ClaimJob(ctx context.Context, reviewer string) (Job, error)
```

Add an ASCII diagram of the execution flow when a function branches between outcomes,
runs work at the same time or talks to another process.

Show usage in a runnable [`Example` test](https://pkg.go.dev/testing#hdr-Examples).
Include a final `// Output:` or `// Unordered output:` comment with the expected
result. Without it, `go test` compiles the example but never runs it.

### Block comments

Put a short, plain comment above each block of code that does one step of the work, unless
the names already make it obvious.

Say what the block does and **why**: a boundary rationale, an external protocol being mirrored, a
rejected alternative, or a limit that is deliberate. A reader must be able to
answer what the block does, why it is there and how it works without opening
another package.

Explain a Go feature by what it does here. Do not restate the line in words:

```go
// Bad: repeats the code.
// Call wg.Wait.
wg.Wait()

// Good: a reader new to Go learns what happens and why.
// Each reviewer runs in its own goroutine, a function that runs alongside this one.
// Wait stops here until all of them have finished, so the results are complete.
wg.Wait()
```

## 4. Naming

**A name states what a thing is or what it does.** A reader should be able to
predict the behaviour from the name.

| Kind | Rule | Example |
|---|---|---|
| Package | Short lower-case noun for the domain; no `util`, `common`, `helper` | `review`, `ranking` |
| File | `snake_case`, naming what it holds or does | `claim_job.go`, `session_state.go` |
| Function that acts | Verb then object | `ClaimJob`, `buildReplySubject` |
| Function that only returns a property | Noun, without `Get` | `Deadline`, `Outcome` |
| Constructor | `New`, or `New<Type>` | `NewQueue` |
| Type | Singular noun | `Session`, `Request` |
| Interface | Noun for a role, or `-er` for one method | `JobQueue`, `Closer` |
| Variable | Descriptive noun; shorter as scope shrinks | `expiredSessions`, `i` |
| Boolean | `is`, `has`, `can`, or an adjective | `isClosed`, `hasReviewer` |
| Constant | MixedCaps, named for its role | `DefaultMaxRounds` |
| Error value | `Err` prefix; error type has `Error` suffix | `ErrNoJob`, `ParseError` |

The verb-object rule is the same as Python's `verb_object`. Use MixedCaps for
Go functions. Capitalise the first letter to make a function available to other
packages.

| Python | Go, exported | Go, unexported |
|---|---|---|
| `claim_job` | `ClaimJob` | `claimJob` |

File names are not identifiers, so they keep the underscore. Reserve the suffixes
`_test.go`, `_<os>.go` and `_<arch>.go` for their meaning to the Go tool.

- Use one verb for one kind of action across a codebase:

  | Action | Verb |
  |---|---|
  | Assemble | `build` |
  | Compute or derive | `compute` |
  | Read from an external system | `fetch` |
  | Ask an external system to act | `request` |
  | Keep a subset | `select` |
  | Check a rule, returning an error | `validate` |

- Do not repeat the package name: `review.Session`, not `review.ReviewSession`.
- Drop the object when the receiver already names it: `session.Close()`.
- Keep initialisms in one case: `requestID`, `HTTPClient`.
- Method names fixed by Go interfaces, such as `String`, `Error` and `Close`, are
  exempt.

## 5. Function and Block Length

| Unit | Limit |
|---|---|
| Function body | 25 lines, excluding comments |
| Nested block depth | 3 levels |

Return early so that the normal path stays unindented. Extract a helper when it
names a real step or isolates risk, not only to satisfy the count.

A table of test cases may exceed 25 lines. The test logic may not. The linter cannot
tell them apart, so test length is checked in review.

### Storytelling

A function that coordinates work reads as a sequence of named steps. `main` is the
table of contents:

```go
func run(ctx context.Context, args []string) (err error) {
	config, err := loadConfig(args)
	if err != nil {
		return fmt.Errorf("load configuration: %w", err)
	}
	broker, err := startBroker(ctx, config)
	if err != nil {
		return fmt.Errorf("start broker: %w", err)
	}
	defer func() { err = errors.Join(err, broker.Close()) }()
	return serveTools(ctx, broker)
}
```

`main` itself only calls `run`, reports its error and sets the exit status. Only
`main` may call `os.Exit` or `log.Fatal`.

---

# Structure

## 6. Package Boundaries

Split a package when it owns a second responsibility, not when it becomes large.
Keep every file under 1,000 lines, and check at about 20 functions whether it
still has one job.

```text
Layer 1   cmd/<name>/            composition root
Layer 2   internal/<domain>/     rules
          internal/<provider>/   one external technology
Layer 3   internal/<contract>/   types, interfaces and errors both sides share
```

Keep contracts apart from the rules. Otherwise a provider that implements an interface
must import the rules as well. A program without a provider needs no contract package.

Use `internal/` unless another module must import the package. An exported name is
a promise to its callers.

| Boundary | Rule |
|---|---|
| Composition root | Connects packages; contains no rules |
| Domain | Knows no transport, storage, framework, environment or clock |
| Provider | Translates between a technology and the domain; decides no policy |
| Configuration | Read once in the composition root; other packages receive values |

## 7. Immutable Data

- Pass and return small structs by value. Return a changed copy instead of
  changing an argument.
- Slices and maps share memory when copied. Use [`slices.Clone`](https://pkg.go.dev/slices#Clone)
  or [`maps.Clone`](https://pkg.go.dev/maps#Clone) when they cross a boundary.
  Both copy only the outer collection. Copy nested slices, maps and data reached
  through pointers too if either side can change them.
- Use a pointer receiver only when the method changes the value, the type holds a
  lock or a resource, or the value is large. Do not mix receiver kinds on a type.

```go
// Good: the caller's session is unchanged; the new state is explicit.
func passTurn(s Session, to Role) Session {
	s.Turn = to
	return s
}
```

## 8. Pure Functions

Keep decisions in functions whose result depends only on their arguments. Keep
I/O at the edge: one function reads, one decides, one writes. Pass the current
time as a value:

```go
func hasExpired(s Session, now time.Time) bool { return !now.Before(s.Deadline) }
```

## 9. Separation of Concerns

One function, one responsibility. If its description needs "and", split it. A
boolean parameter that selects between two behaviours usually marks two functions.

---

# Semantics

## 10. Types

Let the compiler reject invalid states:

- Give a domain value its own type when mixing it with another would be a bug:
  `type RequestID string`.
- Define a fixed set of values as typed constants. Handle every value in a
  `switch`, and reject an unknown value in `default`.
- Make the zero value useful or clearly invalid. Start an enumeration at 1, or
  use strings, when "unset" must not pass as a real value.
- Use `any` only at a boundary where the type is truly unknown. Convert it at once.
- Use generics when the same logic already serves several types.

Validate data where it enters the system. Reject unknown fields when a contract
is closed, for example with `json.Decoder.DisallowUnknownFields`.

## 11. Errors

Go returns errors as values. Give each provider **one translation function**
that converts its errors to the categories callers can act on. Pass a fixed
operation name such as `"load session"`. A provider's error text can contain
input or credentials, so leave it out of the returned error.

```go
// translateStoreError maps storage failures to the errors callers rely on, so
// that no caller depends on the storage library.
func translateStoreError(operation string, err error) error {
	switch {
	case err == nil:
		return nil
	case errors.Is(err, jetstream.ErrKeyNotFound):
		return fmt.Errorf("%s: %w", operation, ErrNotFound)
	default:
		return fmt.Errorf("%s: %w", operation, ErrUnavailable)
	}
}
```

| Rule | Reason |
|---|---|
| Handle every error. Never discard one without a comment saying why. | A hidden failure continues into later steps. |
| Add the failed operation with `fmt.Errorf("...: %w", err)`. | The message reads as the path to the failure. |
| [Wrap](https://go.dev/blog/go1.13-errors) only errors callers may rely on. | `%w` exposes the original error to callers. Both `%w` and `%v` include its text. |
| Test errors with `errors.Is` and `errors.As`, never by text. | Text changes. |
| Log an error or return it, not both. | One failure gives one log record. |
| Write messages in lower case without final punctuation. | They are joined to other messages. |
| Do not `panic` for expected failures. | A panic is for a broken invariant. |
| Check errors from `Close` on anything written. | The final write can fail there. |

Never include credentials or message content in an error.

Retry only a temporary failure of an operation that is safe to repeat, in one place at
the provider's boundary. Limit both the attempts and the total time.

## 12. Concurrency

Contention comes from separate operations interleaving on shared data. A
read-then-write or check-then-act must happen as one step.

- **Prefer no sharing.** Pass values, or give data to one goroutine that owns it.
- **Make the whole step atomic.** Hold a mutex for the complete read-modify-write,
  or use a conditional update that fails if the data changed. Two separately
  safe calls are not one safe step.
- **Name the owner.** Declare a mutex directly above the fields it guards, with a
  comment. Do not hold it during I/O or a callback.
- **Every goroutine has an end.** The function that starts one knows how it stops
  and waits for it, normally with `sync.WaitGroup` or `errgroup`.
- **Bound the number of goroutines** when input controls it.
- **`context.Context` is the first parameter** of anything that blocks. Do not
  store it in a struct. Every external call has a deadline.
- **Give channel parameters a direction.** Only the sender closes a channel.
- **Never rely on `time.Sleep` to tell when another goroutine has finished.**
  In a test run by `synctest.Test`, use it only to advance simulated time.
  Use [`synctest.Wait`](https://go.dev/blog/testing-time) to wait until all other
  goroutines in the test have finished or are blocked waiting for the test to
  make progress.

All tests run with the race detector. A reported race is a defect, never noise.

## 13. Logging

Use `log/slog` with a constant message and structured fields. Inject the logger.

```go
logger.InfoContext(ctx, "job claimed",
	slog.String("queue", job.Queue),
	slog.Duration("duration", elapsed),
)
```

The call does not mention `request_id`. The handler adds it from `ctx`, as
[Execution lineage](#execution-lineage) explains.

- Log at the boundary, once per operation: its name, outcome, duration and, on failure, a
  safe error category.
- Every record holds the time, level, component, message and process ID. A boundary
  operation adds who asked for it, when known.
- For a new `WARN` or `ERROR`, say what the failure affects. State a cause or fix only if
  it is verified; otherwise mark it as a hint.
- Use `DEBUG` for progress, `INFO` for completion, `WARN` for a rejected or
  degraded outcome and `ERROR` for a failure that needs action.
- Never log sensitive data. See [Sensitive data](#sensitive-data).
- Guard costly rendering with `logger.Enabled`.
- A program whose standard output is a protocol never logs to standard output.

### Sensitive data

**Replace sensitive data before the log record is written, never afterwards.** Once a
secret reaches a file, every copy and backup of that file holds it too. Sensitive data is
defined in [SECURITY.md](../../system/SECURITY.md#leak-prevention): credentials, personal
information, account details and confidential content. A path under a home directory
counts, because it contains the user's name.

Two layers protect every record:

1. **The type hides itself.** Make [`LogValue`](https://pkg.go.dev/log/slog#LogValuer)
   and `String` show `[REDACTED]` for sensitive values. For `MarshalJSON`,
   return the encoded string `"[REDACTED]"` including the quotes.
2. **The logger checks the full field name.** Approving `request_id` at the top
   of a record must not also approve `request_id` inside a group such as `job`.
   List each approved field with its group names, for example `job.count`.

```go
// redactUnlisted checks each field against a private copy of the approved names.
// Fields on the safe list pass unchanged. Every other value becomes "[REDACTED]".
//
//	field ──► on the safe list? ── yes ──► written as it is
//	                │ no
//	                └──► written as "[REDACTED]"
func redactUnlisted(safe map[string]bool) func([]string, slog.Attr) slog.Attr {
	allowed := maps.Clone(safe)
	return func(groups []string, field slog.Attr) slog.Attr {
		name := field.Key
		if len(groups) > 0 {
			name = strings.Join(groups, ".") + "." + field.Key
		}
		if allowed[name] {
			return field
		}
		return slog.String(field.Key, "[REDACTED]")
	}
}
```

Pass the function to [`slog.HandlerOptions.ReplaceAttr`](https://pkg.go.dev/log/slog#HandlerOptions).
It also checks the built-in fields `time`, `level` and `msg`. Include them and
the [request fields](#execution-lineage) in the approved names.

- Use constant messages and fixed `snake_case` field and group names. Reserve
  dots for separating names. `ReplaceAttr` never sees a group name on its own.
- Check the value before assigning it to an approved field. The name alone
  cannot tell whether an identifier, operation, outcome, code, count or time
  contains sensitive data. Leave out any value whose safety is unclear.
- Log an error code, not the text of an error. The text may quote the input.
- Log named fields, never a whole struct. `slog` does not call `LogValue` on a value
  nested inside a struct.
- To recognise the same person or item across records, log a random ID assigned to it.
  Do not log a hash: a short value such as an email address can be guessed from it.

Run the [dummy-value checks](../../system/SECURITY.md#verify-sensitive-data-handling-with-dummy-values)
on success, failure and retry. Include an unapproved group containing a field
named `request_id`. Check that the top-level value survives and the nested value
is replaced.

### Execution lineage

**One `request_id` must reveal everything that one request caused.** An
**operation** is one piece of work in one component. Record which operations
caused it, called its **parents**, so a reader can follow work as it divides
and joins across functions, goroutines, queues and processes.

```text
request_id = R, on every record below

submit (op 1)
   ├──► search  (op 2, parents [1]) ──┐
   ├──► analyse (op 3, parents [1]) ──┼──► combine (op 5, parents [2 3 4])
   └──► verify  (op 4, parents [1]) ──┘
```

Every log record that serves a request carries these fields:

| Field | Meaning | Rule |
|---|---|---|
| `request_id` | The whole round trip | Created once at the origin; never changed or replaced |
| `operation_id` | One operation | New for each call, branch and retry |
| `parent_operation_ids` | The operations that caused this one | One after a call or branch, several after a join, none only where work begins |

Carry these fields in `context.Context`. Use the `Context` logging methods.
The log handler adds the fields to each record. Only the handler may set them.

```go
// StartRequest starts a request only where no request is already in progress.
func StartRequest(ctx context.Context, requestID string) (context.Context, error) {
	if _, ok := LineageFrom(ctx); ok || requestID == "" {
		return nil, ErrInvalidLineage
	}
	return withLineage(ctx, Lineage{RequestID: requestID, OperationID: newOperationID()}), nil
}

// StartOperation returns a context for work caused by the given operations. One
// parent is a call or branch, several are a join, and any may be in another process.
func StartOperation(ctx context.Context, requestID string, parentIDs ...string) (context.Context, error) {
	if requestID == "" || len(parentIDs) == 0 || slices.Contains(parentIDs, "") {
		return nil, ErrNoLineage
	}
	if current, ok := LineageFrom(ctx); ok && current.RequestID != requestID {
		return nil, ErrInvalidLineage
	}
	return withLineage(ctx, Lineage{
		RequestID:   requestID,
		OperationID: newOperationID(),
		ParentIDs:   slices.Clone(parentIDs),
	}), nil
}

type lineageHandler struct{ slog.Handler }

// WithAttrs keeps the request fields when logger.With adds other fields.
func (h lineageHandler) WithAttrs(attrs []slog.Attr) slog.Handler {
	return lineageHandler{h.Handler.WithAttrs(attrs)}
}

// Handle adds the request, operation and parent identifiers to the record.
func (h lineageHandler) Handle(ctx context.Context, record slog.Record) error {
	if lineage, ok := LineageFrom(ctx); ok {
		record = record.Clone()
		record.AddAttrs(
			slog.String("request_id", lineage.RequestID),
			slog.String("operation_id", lineage.OperationID),
			slog.Any("parent_operation_ids", lineage.ParentIDs),
		)
	}
	return h.Handler.Handle(ctx, record)
}
```

- Do not call `WithGroup` on a logger. In this example it would bypass
  `lineageHandler` and lose the request fields. Group individual fields with
  `slog.Group` so `request_id` stays at the top level.
- Give each goroutine of a parallel branch a context with its own `operation_id`
  before it starts.
- Send `request_id` and `operation_id` in every message and remote call. The receiver
  starts a new operation whose parent is the sender's.
- Store both identifiers with data needed to resume the request after a restart.
  Use the stored `operation_id` as a parent when resuming.
- Check incoming identifiers against the agreed format before logging them.
  Reject a message missing either identifier. Join only parents from the same request.
- Prefer 32 hexadecimal characters for `request_id` and 16 for `operation_id`. These
  are the sizes of OpenTelemetry trace and span IDs.

Test it: run two requests at the same time, each with parallel branches. Filter the
logs by one `request_id`. Every operation must appear, every parent must exist in the
result, and nothing from the other request may be present. See
[Traceability](../../system/DESIGN.md#traceability).

---

# Verification

Run the checks from the Go module directory containing `go.mod`. Use Go 1.25
or later for [`testing/synctest`](https://go.dev/doc/go1.25)
and a version of [`golangci-lint` v2](https://golangci-lint.run/docs/linters/configuration/)
that supports your Go version. Copy [golangci.yml](golangci.yml) there as
`.golangci.yml` before running the checks.

| Dimension | Question | Checked by |
|---|---|---|
| Conformance | Does the code follow the rules? | `gofmt`, `go vet`, `golangci-lint` |
| Correctness | Does it express the intended meaning? | Compiler, tests, race detector |
| Completeness | Does it handle every required case? | Tests, coverage, `exhaustive` |

```bash
gofmt -l .                      # no hand-written files listed
go vet ./...
golangci-lint config verify
golangci-lint run ./...
go test -race -cover ./...
go mod tidy -diff               # prints nothing
```

Run `go tool govulncheck ./...` when the module includes that tool. Run the
project's scans for secrets and unsafe code, using `script/check_security.sh`
where the project provides it.

Review the cases the tools cannot decide. Check that each `cmd/<name>`
directory is a declared composition root, that only `main` exits and that every
`default` for a fixed set of values rejects unknown input. Check test length,
shared state and uses of `time.Sleep` in tests by hand.

Suppress a warning only when you can show the reported problem cannot occur.
Explain why on the line concerned.

```go
//nolint:gosec // G304: configPath returns one of two fixed paths in /etc/review.
```

## 14. Tests

Use the [test standard's scenario format](../../test/STANDARD.md#test-function-docstring)
as the test's doc comment. Each `Then` must have a corresponding check.

```go
// Scenario:  Two reviewers compete for one job.
// Given:     One waiting job and two reviewers.
// When:      Both claim at the same time.
// Then:      Exactly one claim succeeds, and the other returns ErrNoJob.
// Mechanism: The claim is a conditional update, so the second write fails.
// Test Condition: for one job and two concurrent claims, successes = 1 and ErrNoJob = 1.
func TestClaimJob_CompetingReviewers(t *testing.T) {
```

- Name a test `Test<Function>_<Scenario>`.
- Test every function, on success and on failure. Give each file its own test file.
- Test one condition per test.
- Test every numeric limit at one below, at, and one above its minimum and maximum. Name
  the limit; do not repeat the number.
- Reject an input only when accepting it would be wrong or unsafe. Pair every rejection
  test with a neighbouring input that must be accepted.
- Use a table and `t.Run` when cases differ only in data.
- Use the `testing` package without assertion libraries. Report what was called,
  its input, then got before want: `ClaimJob(%q) = %v, want %v`. Compare
  structures with [`cmp.Diff`](https://pkg.go.dev/github.com/google/go-cmp/cmp#Diff).
- Call `t.Helper` in helpers, `t.Cleanup` for teardown and `t.TempDir` for files.
- Test time-dependent concurrent code with `testing/synctest`.
- When an interface has several implementations, run the same tests against each.
- Test a provider against the real technology when it can run inside the test.
  Mark tests that need an external service and keep them out of the default run.
- Fuzz functions that parse untrusted input.

## 15. Coverage

Aim to exercise every line, branch and error path. [`go test -cover`](https://go.dev/doc/build-cover)
reports the percentage of statements executed. Even 100% can miss a branch or
a wrong result. Review each decision and error path against the test checks.
State why any remaining gap is acceptable.

---

# Review Checklist

1. Is each package's responsibility stated in one sentence without "and"?
2. Do imports follow the [layer rules and their exceptions](#2-package-dependency-direction)?
3. Is every dependency visible in a constructor or parameter?
4. Do names say what a thing is or does, without opening its body? Can someone who does
   not know Go well follow each file from its opening comment and diagram?
5. Does each function meet the [length and nesting limits](#5-function-and-block-length)
   and does each coordinator read as a sequence of named steps?
6. Is every read-then-write on shared data one atomic step?
7. Does every goroutine have a known end, and every external call a deadline?
8. Is each error handled once and translated at its provider's boundary?
9. Does the handler add the request fields exactly once per record? Can you follow
   every operation and its parents across goroutines and processes with one
   `request_id`? Are sensitive values replaced before writing?
10. Do all verification commands pass?
