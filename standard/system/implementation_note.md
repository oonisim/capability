# One Step at a time
Implementation is slice by slice within the review workflow.

# Right Problem
Always ask. Is it the Right Problem Framing?
Tackling a wrong problem will result in wasted effort and time.
It is better to ask and clarify than to assume and conclude from memory.

1. 本当に解くべき問題は何か
2. 原因はどの境界にあるか
3. 既存設計を変える必要があるか
4. 変更が問題の範囲を越えていないか
5. より小さく一般的な解決方法がないか

# Isolation

Isolate the responsibility in a boundary. Be able to plug-in/out the responsibility.
A responsibility in a separate file. Do not mix. Create a test file for each code file.
Be able to plug-in/out the file to the main workflow without embedding into the main workflow.
It enforces clear isolation of responsibility and makes it easier to test and maintain.

Keep Simple. No over-engineering. complexity is evil.

# Right Responsibility

The right problem must be handled by the right owner. Act only within your
responsibility boundary. Source problems belong to the source owner. when you
are not the source owner, it is not the right problem for you.

For instance, AI MUST NOT try to solve the fidelity or sufficiency problems.

- **Semantic infidelity:** the source does not faithfully or unambiguously express
  the intended requirement. AI must not choose an interpretation or guess intent.
- **Data insufficiency:** information needed to apply the requirement is missing,
  implicit or lacks authority. AI must not invent it or combine separate records
  to fill the gap.

**Source-meaning decisions remain with the source owner.**
This applies to source data, requirements, instructions and design intent.

Before acting, verify the authoritative source and the responsible owner.
If meaning, fidelity, sufficiency or authority is unclear, stop the affected work,
state the uncertainty and evidence, and ask that owner to clarify or rectify it.
If the owner is unknown, ask the user to identify the owner; do not assume ownership.

AI must not resolve an unclear source by guessing intent, filling gaps, combining
records, or changing semantics, policy, code or workflows to fit an assumed meaning.
Resume the affected work only after the responsible owner supplies authoritative
clarification or corrected source information.


# Correct Authority

Identify the source of truth, decision authorities. Do not follow non-authoritative.

# Fact Based, Data Supported

Do not assume or conclude from memory. Do go through the code line by line to verify the truth, verify the logs what exactly occurred so far and the issues match what logs say.
Go through all the data and verify the plan/code/fix/changes will work.

### Concrete Example
Do not go after issues that do not exist.

For a real issue, create a concrete use case or failure mode example
with the real data to detail the cause/effect mechanism and
what is the consequence (issue, error).

No concrete example, no such case. Do not go after issues that do not exist.


# No Patch Work but Hit the Root Solution

If we start patching issues to workaround case by case, it will result in messy Frankenstein patch works.
Think like Ken Thompson. Think deeper to condense the idea and come up with concise hit-the-root-cause right solution.

Look for opportunities to simplify and reduce redundancy. The goal is not
reduction for its own sake; the goal is condensation without losing function or
information.

## 80/20 Rule
80/20 rule. Find less than 20% can cover more than 80% solution.

## Simplicity
Ken Thompson approach.
Reduce and condense the ideas to the essences, identify a simple but genric core mechanism to address the issues.

Keep simple.
No patch work, get to the root/core mechanism. See doc/standards/system/ken_thompson.md.
Verify the solution is what Ken would do. If not, think harder and deeper.

complexity is evil.
do not be too strict, which has been the cause of false validation and damages.

---

# Prevent False Validation

Do not reject valid data merely because the current implementation cannot process it.
Overly strict validation can trigger unnecessary retries and damage previously correct
results. Verify the actual source contract and neighbouring valid cases before
adding strict rejection rules. Keep source comparison and downstream verification
as independent safeguards; do not resolve uncertainty by inventing a rule.

# Review

Request review at each implementation slice, using the applicable standards:

- [System Design](DESIGN.md)
- [Ken Thompson Approach](ken_thompson.md)
- [Python Implementation](../code/python/STANDARD.md)
- [Testing](../test/STANDARD.md)

A review must be fact-based. Inspect the actual authoritative source, implementation,
execution evidence and failure mechanism. Verify the proposed change will solve
the problem without crossing responsibility boundaries.

# Security

Test with dummy values before using real credentials or session material and whenever
the workflow changes where or how it writes logs, stdout, stderr or files.

See [Security Standard](SECURITY.md#verify-sensitive-data-handling-with-dummy-values).
