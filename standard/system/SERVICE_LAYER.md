# Service Layer — Standard

## Architecture

Encapsulate each application service in the service layer behind a stable,
technology-independent interface. The service layer follows the **Ports &
Adapters** (Hexagonal Architecture) pattern.

Reusable application workflow depends on abstract service interfaces.
Executable composition roots may import a concrete provider to construct and
inject it; provider imports in application code are otherwise rejected by
static boundary tests. Changing a provider must not change the application
workflow or the meaning of the service contract.

```mermaid
flowchart TD
    Root["Executable composition root"] -->|constructs and injects| Provider
    Root -->|invokes workflow| App["Reusable application workflow"]
    App -->|depends on| Port["service/interface: service contract"]
    Provider["service/provider: concrete adapter"] -->|implements| Port
    Provider -->|uses| Infra["lib: cross-cutting infrastructure"]
    Provider -->|calls| SDK["Technology SDK / external system"]
    Infra -->|uses| SDK
```

The interface describes **what** a service provides; its provider implements
**how** that service is fulfilled. The application owns business meaning,
policy and use-case orchestration. A provider owns technology-specific
implementation, not business decisions.

## Source Tree

```
src/
├── app/
│   └── <application>/
│       ├── workflow.py          — reusable use case; consumes service ports
│       └── director.py          — example explicit composition root
├── service/
│   ├── interface/
│   │   └── <capability>/
│   │       ├── model.py         — provider-independent immutable value objects
│   │       └── interface.py     — abstract service contract
│   └── provider/
│       └── <capability>/
│           ├── <technology_a>/
│           │   └── adapter.py   — concrete implementation of the contract
│           └── <technology_b>/
│               └── adapter.py   — alternative implementation, when required
└── lib/
    └── <technology>/
        ├── errors.py           — technology-specific error classification
        └── retry.py            — reusable infrastructure mechanism
```

The structure describes responsibility and dependency direction, not a
requirement to create empty packages or speculative implementations. Add
another provider when there is a real need.

## Dependency Rules

| Layer | May import | Must not import |
|---|---|---|
| `service/interface/` | Standard library and other stable service interface contracts | Provider SDKs, `lib/`, providers, application code |
| `service/provider/` | Standard library, provider SDKs, `lib/`, `service/interface/` | Application code, unrelated provider implementations |
| `lib/` | Standard library and the infrastructure dependencies appropriate to its responsibility | `service/*`, application code |
| Reusable application workflow | Standard library, its own application/domain modules, `service/interface/` | `service/provider/`, provider SDKs, provider-specific infrastructure |
| Explicit executable composition roots | `service/interface/`, `service/provider/` and dependencies required for wiring | Unrelated provider internals and business-policy implementation |

The interface layer has no third-party package dependencies. Interfaces may
reference other contracts in the same interface layer, never providers or
applications.

The boundary is enforced by static dependency tests that pin the sanctioned
composition roots by exact module path and reject every additional application
importer. An arbitrary entry point, filename or directory is not an exemption.
For Python, enforce the rule through AST tests, including relative imports and
imports inside functions. Do not hide an illegal dependency behind a factory,
re-export or dynamic import.

## service/interface — Ports

Each interface describes one coherent service capability and a stable
contract for its inputs, outputs, errors and service semantics.

- Use abstract interfaces and provider-independent value objects.
- Define the meaning, constraints and ownership of data crossing the boundary.
  Use immutable value objects where possible, including their contained data.
- Express unknown, invalid data, unsupported operations and failures explicitly.
- Select a contract from capabilities actually required by callers, not from
  the methods exposed by a particular SDK.
- Do not force unlike technologies to implement an operation that has different
  semantics or cannot be supported. Isolate optional capabilities behind
  separate contracts when necessary.

For example, a queue interface can expose four operations: send, receive,
delete and change visibility. A concrete queue provider implements these
operations without callers knowing its SDK or endpoint. Likewise, a database
query port may expose a read-query operation while transaction support belongs
to a separate capability if not every provider supports it.

## service/provider — Adapters

A provider implements a service contract using a specific technology. It owns:

- Provider SDK calls, protocol, transport, connection and client lifecycle.
- Technology-specific query syntax or API mapping, resource resolution and
  conversion between native representations and interface value objects.
- Error translation, timeout, retry and resource cleanup appropriate to the
  contract, with shared infrastructure mechanisms delegated to `lib/`.

Providers must not import application code, determine business eligibility,
invent meaning for missing evidence or change the semantics of the contract.
Technology-specific SQL may implement or translate a stable operation, but
business rules and their configuration remain owned by the application/domain
and must not be embedded independently in each provider.

## lib — Cross-cutting Infrastructure

Keep reusable technology mechanisms separate from service adapters. Examples
include HTTP transport, error classification and retry handling for an SDK.

Use one common retry mechanism for genuinely transient failures. Translate
permanent failures before that mechanism can retry them. Reuse a common error
boundary instead of repeating equivalent exception handling in every method.

```
provider operation
    -> retry mechanism (bounded transient retry)
        -> error translation (permanent failure classification)
            -> SDK call
```

Provider-specific error codes and exceptions are internal implementation
details. Map failures to the stable error contract at the service boundary.
Do not expose raw SDK errors, credential values or sensitive provider payloads.
Retry only when the operation's semantics permit it.

## Composition Root Wiring

A named executable composition root constructs and injects a provider. It is
responsible for validated configuration, provider selection and authorized
client/session construction, not business logic.

```
1. Load and validate configuration
2. Resolve required resources and construct the authorized client
3. Construct the selected provider → interface
4. Inject the interface into the reusable application workflow
5. Execute the workflow and close resources according to their ownership
```

Below step 4, no caller needs to know which concrete provider exists.

Configuration is an input to the workflow, not an ambient global lookup.
Technology-specific resource names, regions, endpoints and credentials are
resolved and contained within the responsible boundary. Credential and
session acquisition, lifetime and renewal must follow [SECURITY.md](SECURITY.md).

## Example — Messaging Capability

The following is an illustrative implementation, not a requirement to use AWS
or a messaging service.

```
service/
├── interface/
│   └── messaging/
│       ├── message.py            — Message value object
│       └── queue.py              — Queue interface
└── provider/
    └── messaging/
        └── aws/
            └── sqs_queue.py      — SQSQueue(Queue)
lib/
└── aws/
    ├── common/
    │   └── retry.py              — common AWS retry
    └── sqs/
        ├── errors.py             — SQS error classification
        └── retry.py              — SQS error translation + common retry
```

| Symbol | Import (with `src/` on the Python path) |
|---|---|
| `Queue` | `from service.interface.messaging.queue import Queue` |
| `Message` | `from service.interface.messaging.message import Message` |
| `SQSQueue` | `from service.provider.messaging.aws.sqs_queue import SQSQueue` |

| Queue operation | SQS adapter operation |
|---|---|
| send | send_message |
| receive | receive_message |
| delete | delete_message |
| change_visibility | change_message_visibility |

The concrete adapter translates permanent SQS failures and delegates transient
retry to shared AWS infrastructure. The composition root injects `Queue` into
the messaging workflow. Neither the workflow nor the interface needs to
import `SQSQueue`.

## Verification

- Test the static import boundaries, including the exact composition-root
  allowlist. New imports must not silently expand provider access.
- Test each service contract and each concrete adapter against that contract,
  including success, failure and unsupported-capability paths.
- Test reusable application workflow with substituted interface
  implementations, without requiring a provider SDK or deployed service.
- Test provider-specific mappings, error translation, timeout and retry
  behaviour using injected test clients. Live integration tests are separate
  and opt-in.
- Verify configuration selection and resource ownership through the composition
  root. Verify that replacing a provider does not require changes to the
  application workflow.
- Document the responsibility, allowed dependencies, forbidden dependencies
  and boundary validation for each new module, as required by [DESIGN.md](DESIGN.md).

## Related Standards

- [System Design](DESIGN.md): boundary ownership, dependency direction,
  configuration injection and observability.
- [Security](SECURITY.md): credential and session lifecycle.
- [Implementation Notes](implementation_note.md): isolation, source authority
  and incremental implementation.
- [Ken Thompson Approach](ken_thompson.md): use the smallest orthogonal
  mechanisms that solve the problem without losing capability.
