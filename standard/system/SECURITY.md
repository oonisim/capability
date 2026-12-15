# Security Standard

## Credential and Session Lifecycle

Permanent credentials and temporary session material are different security
objects. They must have separate owners, lifecycles, and interfaces.

### Permanent credentials

Long-lasting passwords, API keys, client secrets, and private keys must:

- reside in a managed secret service protected by encryption, authentication,
  authorization, audit logging, and rotation;
- never be stored in source code, local credential files, shared filesystems,
  command arguments, application configuration, logs, traces, or databases;
- be resolved only inside a downstream authentication provider authorized for
  the exact secret;
- remain contained within that provider while it exchanges the credential for
  temporary session material;
- have provider-owned references released immediately after the exchange, on
  both success and failure;
- never cross the application-user contract or appear in returned dictionaries,
  models, exceptions, or diagnostic representations.

The managed-secret technology is an infrastructure responsibility. Reusable
domain and application libraries must not know its vendor, resource name, ARN,
path, SDK, or retrieval protocol. The downstream composition root constructs
and injects the provider.

### Temporary sessions

After successful authentication, the provider may return a narrowly scoped,
short-lived session containing only what the downstream user needs, such as an
endpoint and bearer token. The session must:

- exclude every permanent credential field;
- redact tokens from `repr`, logs, traces, and exceptions;
- use TLS for every network operation;
- carry the minimum permissions and lifetime supported by the external system;
- be invalidated or discarded when expired, rejected, or no longer needed;
- never be persisted unless the protocol explicitly requires a protected
  session store with an expiry.

The lifecycle is:

```text
managed secret service
        ↓ authorized provider retrieval
contained permanent credential
        ↓ immediate TLS authentication exchange
release permanent credential references
        ↓
temporary session
        ↓ injected application user
discard or invalidate at expiry/end of use
```

### Contract boundary

The reusable contract is a session source, not a credential loader:

```python
class SessionSource(Protocol):
    def acquire(self) -> Session: ...
```

This one boundary allows managed-secret implementations to change without
exposing permanent credentials or secret-management technology to users.

### Session acquisition is privileged composition

Acquiring or renewing a session is a security authority distinct from using an
already issued session. Apply the dependency-injection rule from [DESIGN.md](../system/DESIGN.md):

```text
executable composition root
        ↓ construct the one approved SessionSource adapter
authentication provider
        ↓ acquire a narrowly scoped temporary Session
reusable transport/workflow
        ↓ use the injected Session only
```

Rules:

- Only an executable composition root or its authentication adapter may locate
  a provider, call `SessionSource.acquire()`, or invoke a token endpoint.
- Reusable application, domain, transport, and workflow functions receive the
  typed session explicitly through an argument or constructor. They must not
  import a provider factory, call `get_session_token()`-style helpers, or repeat
  credential discovery.
- Inject a `Session`, not a `SessionSource`, unless the consumer explicitly owns
  a reviewed renewal responsibility. A source grants authority to mint or renew
  credentials; most consumers need only the narrower authority of one session.
- Independent executables may each have their own composition root. Repetition
  across those roots is not hidden lookup; acquisition inside reusable modules is.
- Enforce the acquisition allowlist with dependency/AST tests so new call sites
  cannot silently widen credential access.

This pattern does not reduce the permissions carried by a bearer token if that
token itself is compromised. It reduces the number of components authorized to
obtain or renew tokens, makes those privileged paths reviewable, and limits the
code and diagnostics through which credential material can propagate.

Expiration has two permitted mechanisms; choose one explicitly:

1. Fail closed on expiry/rejection, discard the session, and rerun the
   executable root so it acquires a new session.
2. Inject a provider-opaque renewal callback or port with the session. The
   consumer may request renewal but must not know credential storage, token
   endpoints, or provider classes. Bound and test renewal attempts, replace the
   expired token atomically, and surface terminal renewal failure.

Do not let arbitrary consumers reacquire sessions as an incidental retry
helper. That converts a narrow use capability into uncontrolled credential
issuance authority and obscures who can access session material.

Security basis: NIST defines [least privilege](https://csrc.nist.gov/glossary/term/least_privilege)
as restricting users or processes to the minimum resources and authorizations
needed. OWASP recommends centralized, standardized secret handling, fine-grained
access, short-lived/dynamic credentials, auditing of request/use/expiry, and
architectural adapters that decouple applications from secret-management
technology in its [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html).

### Memory limitation

An application using password-based authentication necessarily creates a
transient plaintext representation for the upstream protocol. In managed
languages, application code cannot guarantee erasure of interpreter, TLS, or
HTTP-library copies. Do not add reversible obfuscation, readable symmetric
keys, DES, XOR, or custom encryption to claim memory protection. Reduce risk by
containing the exchange, minimizing lifetime, preventing propagation and
logging, restricting process inspection/core dumps, and preferring workload
identity or mutual TLS when the external system supports it.

## Verify sensitive-data handling with dummy values

Before real credentials or session material enter a workflow, test
with dummy values. Include the credential and session fields handled
by the workflow, such as authorization codes and OAuth state in a
sign-in callback. Repeat the test whenever the workflow changes how it
produces, stores, or delivers logs, output, or files.

1. Use a unique, searchable dummy for each field. Match the real
   value's format and send it through the same input path and effective
   configuration. Exercise the normal path and applicable error and
   recovery paths.
2. Check the actual logs, stdout, stderr, and files. Include audit logs,
   other shipped logs, and generated, temporary, or state files where
   applicable. Confirm the test reached each output boundary before
   treating an absent dummy value as a pass.
3. If a dummy appears outside its authorised destination, block real
   use until the leak is fixed and the test passes. Record the paths
   exercised, destinations checked, and result.

Ask the security owner for explicit approval each time an exception
is needed. Record the approved scope for that instance.

* [OWASP logging and sensitive fields](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#data-to-exclude)
* [OpenTelemetry data minimisation](https://opentelemetry.io/docs/security/handling-sensitive-data/#data-minimization)
* [OpenTelemetry URL field redaction](https://opentelemetry.io/docs/specs/semconv/url/#sensitive-information)
* [Google Apigee field masking](https://docs.cloud.google.com/apigee/docs/api-platform/security/data-masking)
* [GitHub Actions redaction limits](https://docs.github.com/en/actions/reference/security/secure-use#use-secrets-for-sensitive-information)
* [AWS CloudTrail event fields](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
* [AWS CloudWatch log masking](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html)

# Leak Prevention

Code must send sensitive values only to recipients authorised to receive them.
Keep them out of console output, logs, errors, traces, reports and artifacts on
success, failure and retry. Before formatting or exporting an event, select
safe fields such as its name, outcome and an opaque correlation ID.

| Category | Examples to exclude from output |
| --- | --- |
| Credentials and session data | Passwords, private keys, API keys, access and refresh tokens, identity tokens, session cookies and credential-bearing headers or URLs. |
| Personal information (PII) | Names, email addresses, government identifiers, health records and combinations of fields that identify a person. |
| Account and financial information | Private user, tenant or customer account identifiers, bank account numbers and payment card data. |
| Confidential system or business data | Connection strings, private infrastructure identifiers, restricted records and request or response bodies that contain them. |

Use these categories when selecting output fields. If a field’s sensitivity
is unclear, omit it until its data owner confirms what may be disclosed.
[OWASP logging exclusions](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html#data-to-exclude) · [NIST guidance on identifying PII](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-122.pdf)

- **Prevent disclosure at the source.** Give credentials only to the process
  that needs them, through a protected input channel. Keep them out of command
  arguments, shell tracing, debug output, command history and container build
  layers. Remove required temporary files on success and error.
  [CWE-214](https://cwe.mitre.org/data/definitions/214.html) · [OpenTelemetry data minimisation](https://opentelemetry.io/docs/security/handling-sensitive-data/#data-minimization)
- **Scan code and outputs proactively.** Scan source and configuration changes
  in CI. Check pipeline and service logs, infrastructure plans and state,
  automation output, temporary files, caches, artifacts and images. Include
  application logs, audit trails, telemetry and their exported or archived
  copies. Recheck when output paths change and periodically within retention.
- **Verify and respond.** Exercise the [dummy-value checks](#verify-sensitive-data-handling-with-dummy-values)
  before inspecting restricted evidence. Use approved read-only access.
  Record locations, time windows, counts and gaps. Never copy matched values or
  fragments into scan output. On confirmed disclosure, restrict access, notify
  the responsible owner, revoke or rotate affected credentials where applicable,
  and verify the fix across affected copies.
  [OWASP secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
