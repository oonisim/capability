# Bash Function Implementation Knowledge

This document defines the **standard rules for implementing reusable Bash
functions**. The goal is to ensure that all utility functions are predictable,
composable, testable, and safe to reuse across scripts.

## Core Principles

1. **Code tells a Story**
    - Every executed script must implement all steps as pure functions.
    - A blocks including `main()` calls them in sequence -- it reads like a story of what the script does.
    - Function names must describe the action they perform (verb-noun form).
    - A reader must understand the full script intent by reading only the block.
    - No inline logic in `main()` -- only function calls and `main "$@"` at the end.

   Example:
    ```bash
    main() {
        parse_arguments "$@"
        print_run_banner
        discover_agent_ec2_instance
        fetch_tls_secret_arn_from_ssm
        handle_dry_run_preview
        build_remote_certificate_refresh_script
        send_certificate_refresh_command_via_ssm
        wait_for_ssm_command_to_complete
    }
    main "$@"
    ```

2. **Keep each file easy to follow**
    - Give each file one job. Keep each function to 25 lines of code or fewer.
    - Keep every Bash file, including tests, **under 1,000 lines**.
      Count all lines, including comments and blank lines.
    - At about 20 functions, check whether the file still has one job.
      Split it sooner if it becomes hard to follow.
    - Keep related functions together. Move a separate job into its own
      script or library with a matching test file. Keep useful comments and spacing.

3. **Informative**
    - Have block/function comments what they do clearly but succinct.
    - Developers must not spend time to reverse-engineer what codes do.

4. **Proportional**
    - A small function must stay small.
    - Do not turn one narrow requirement into many functions, large wrappers,
      or broad abstractions unless the extra structure clearly reduces real
      risk or repeated complexity.
    - Prefer the simplest readable script that solves the current problem.

5. **Robust**
    - 100% pass Shellcheck


## Mandatory Rules
1. **Pure Functions**
    - Functions should avoid modifying global state.
    - All configuration should be passed via arguments.
    - Only well‑known system defaults may be assumed (e.g. `~/.aws`).

2. **Explicit Inputs**
    - Every configurable parameter must be passed as an argument.
    - Avoid reading environment variables unless explicitly documented.

3. **Deterministic Output**
    - Use **exit codes** for execution status, stdout for result data, and
      stderr for diagnostics. Keep stdout minimal or document its format.

4. **No Side Effects**
    - Functions should not change directories.
    - Functions should not export environment variables.

5. **Safe**
    - Confirm the user upon any destructive actions to get the yes/no input.

6. **Secure**
    - Variable to hold sensitive information must be cleared after use, e.g. unset.
    - Consider injection attacks and verify the input is limited to specific formats or length and not executable.

7. **Fast Failure**
    - Validate inputs early.
    - Return non‑zero on invalid arguments.

8. **ATOMIC Guard**
    - An atomic sequence of work must be guarded from TERM, INT signals.
      (For instance, mktemp and do work in the mktemp and delete the temp should not be aborted by INT or TERM)

9. **Keep external programs external.**
    - An external program’s implementation belongs in its own source file.
    - The shell script invokes it through a stable interface so the program can change independently.

10. **Eliminate Anti Patterns**
    - Handle expected failures explicitly. Avoid `|| true` where it would
      hide an unexpected failure.

---

# Naming Conventions

## Sourced Files (prefixed with `_`)

Files that are sourced (not executed directly) **must** be prefixed with
`_<service>_` or `_<abbreviation>_` for namespace safety. This prevents
function name collisions when multiple libraries are sourced into the
same shell session.

| Service          | Prefix           | File example               | Function example                      |
|------------------|------------------|----------------------------|---------------------------------------|
| EC2              | `_aws_ec2_`      | `_aws_ec2.sh`              | `_aws_ec2_get_lifecycle_state`        |
| SSM              | `_aws_ssm_`      | `_aws_ssm.sh`              | `_aws_ssm_command_run`                |
| Secrets Manager  | `_aws_sm_`       | `_aws_sm_rotate_secret.sh` | `_aws_sm_read_secret`, `_aws_sm_rotate_secret` |
| S3               | `_aws_s3_`       | `_aws_s3_common.sh`        | `_aws_s3_bucket_exists`               |
| Bedrock          | `_aws_bedrock_`  | `_aws_bedrock_api.sh`      | `_aws_bedrock_get_apikey`             |
| Session mgmt     | `_aws_session_`  | `_aws_session_utility.sh`  | `_aws_session_is_role_matched`        |
| Profile mgmt     | `_aws_profile_`  | (same file)                | `_aws_profile_is_token_valid`         |

Rules:

1. **Filename**: `_<vedor/product>_<service>_<purpose>.sh` — the service prefix makes the
   file's domain immediately obvious in `source` statements.
2. **Functions**: All functions in the file must share the same
   `_<service>_` prefix (or `_aws_<service>_` for AWS-specific utilities).
   This prevents collisions when sourced alongside other libraries.
3. **Internal helpers**: Nested or file-private functions should also use
   the service prefix: `_bedrock_load_key_file`, not `_load_key_file`.
4. **No bare names**: Never define a sourced function without a namespace
   prefix (e.g. `check_bucket_exists` is wrong; `_s3_bucket_exists` is
   correct).

## Executed Scripts (no `_` prefix)

Scripts that are executed directly (not sourced) use descriptive names
without the `_` prefix: `aws_login_example.sh`, `empty_bucket.sh`,
`bedrock_monitor_models.sh`.

Functions inside executed scripts may use any naming scheme since they
are not exposed to other scripts' namespaces.

---

# Required Function Documentation Format

Every function **must include a documentation header** immediately before the
function definition.

Example format:

```
#----------------------------------------------------------------------
# Verify VPC endpoints: count, restrictive policies, availability.
#
# Checks that at least 9 endpoints exist, none have unrestricted
# Principal:* without conditions, and all are in 'available' state.
#
# Args:
#   $1  log_file — path to the debug log file
#   $2  vpc_id   — VPC ID
#   $3  region   — AWS region
#----------------------------------------------------------------------
verify_vpc_endpoints() {
    ...
}
```

Rules:

- Header delimiter must use `#----------------------------------------------------------------------`
- A short one‑line description is required.
- A longer explanation is recommended when behaviour is non‑obvious.
- All arguments must be documented.
- Arguments must follow `$1 $2 $3` ordering.
- Use a dash (-) to describe parameters.

---

# Bash Function Design Rules

## Argument Handling

Check the argument count before assigning required parameters to local
variables, so the function can return a usage error under `set -u`.

```
my_function() {
    [[ "$#" -eq 2 ]] || return 2
    local -r arg1="${1}"
    local -r arg2="${2}"
}
```

Never access positional parameters deep inside the function body.

## Return Codes

Use `return` in reusable functions so the caller can handle the status.

Use standard semantics:

| Code | Meaning           |
|------|-------------------|
| 0    | Success           |
| 1    | General failure   |
| 2    | Invalid arguments |

Example:

```
[[ -d "$cache_dir" ]] || return 2
```

## Safety Practices

- Always quote variables and enclose with braces as "${VAR}".
- Use `local` for function variables
- Avoid unbounded globbing
- Redirect expected errors to `/dev/null`
- Use `local -r` for a local variable whose value should stay fixed.
- Declare a local variable separately from command substitution so you can
  check the assignment's status.

Example:

```
local cache_file
cache_file="$(find_newest_cache_file "${cache_dir}")" || return 1
local -r cache_file
```

---

# Multi-line Statement Formatting

When a single statement spans multiple lines, prioritize **readability and clear alignment** over
line count. Complex expressions should be broken into logical chunks with visible enclosure
nesting (e.g., `do...done`, `then...fi`, or process substitutions `<(...)`).

## Preferred Style: Clear Alignment and Enclosure

Multi-line loops and conditionals should use clear indentation and alignment to show the
structure. The opening and closing keywords are visually paired.

Check the command that produces required input before consuming it. A loop
can succeed even when a command inside process substitution `<(...)` fails.
This excerpt assumes the function has already bound `TF_OUTPUT_FILE` from
its arguments.

```bash
local keys key val
keys="$(jq -r 'keys[] | select(startswith("ecr_image_"))' "${TF_OUTPUT_FILE}")" || return 1
while IFS= read -r key; do
  [[ -n "${key}" ]] || continue
  val="$(jq -r --arg k "${key}" '.[$k].value // empty' "${TF_OUTPUT_FILE}")" || return 1
  [[ -n "${val}" ]] || {
    echo "Error: Terraform output ${key}.value is empty - ECR push may not have completed." >&2
    return 1
  }
done <<< "${keys}"
```

Key points:
- The `do...done` pair is visually clear.
- The `{ ... }` block is indented and its purpose is obvious.
- The input query succeeds before the loop starts.

## Non-preferred Style: Over-cramped Lines

Avoid pushing multiple statements onto fewer lines just to reduce line count:

```bash
# AVOID THIS:
local keys key val
keys="$(jq -r 'keys[] | select(startswith("ecr_image_"))' "${TF_OUTPUT_FILE}")" || return 1
while IFS= read -r key; do
  [[ -n "${key}" ]] || continue
  val="$(jq -r --arg k "${key}" '.[$k].value // empty' "${TF_OUTPUT_FILE}")" || return 1
  [[ -n "${val}" ]] || { echo "Error: Terraform output ${key}.value is empty - ECR push may not have completed." >&2; return 1; }
done <<< "${keys}"
```

Problems with over-cramped style:
- The `||` handler is buried on a single line, making it hard to spot error handling.
- Readability suffers when multiple logical steps are squeezed together.
- The error message becomes part of an unclear chain.

## Rule of Thumb

If a statement is long enough that it requires a backslash continuation or spans multiple logical
operations, use natural line breaks with clear indentation. Developers should be able to scan
code vertically and understand the control flow at a glance.

---

# Example: AWS Credential Cache Check

```
#----------------------------------------------------------------------
# Check AWS CLI cached credential validity.
#
# Reads the newest AWS CLI cache JSON file and verifies whether the
# temporary credentials are still valid with an optional safety margin.
#
# Args:
#   $1  cache_dir         — directory containing AWS CLI cache files
#                          (default: ~/.aws/cli/cache)
#   $2  safety_margin_sec — seconds before expiration to treat token
#                          as expired
#----------------------------------------------------------------------
_aws_session_is_cli_cache_valid() {
    local cache_dir="${1:-$HOME/.aws/cli/cache}"
    local margin_sec="${2:-0}"
}
```

---

# When to Create a Utility Function

Create a reusable function when:

- Logic appears in **2+ scripts**
- Logic interacts with **external systems** (AWS, Azure, Git, etc.)
- Logic requires **structured error handling**
- Logic is **non‑trivial** (>10 lines)

---

# Repository Usage Pattern

Shared utilities should live in:

```
aws/authentication/_aws_session_utility.sh
```

Scripts should load utilities using:

```
source "$(dirname "$0")/_aws_session_utility.sh"
```

---
# Summary

All Bash utilities must:

- include standardized documentation
- behave like pure functions
- accept configuration via arguments
- avoid global side effects
- use clear exit codes
