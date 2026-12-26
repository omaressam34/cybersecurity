# IAM Privilege Escalation Analyzer (`iam-pe`)

**An offline, read-only Python tool that analyzes AWS IAM snapshots and reports evidence-backed privilege-escalation paths to admin-equivalent permissions.**

## Project overview

`iam-pe` reads IAM users, groups, roles, managed and inline policies, trust policies, instance profiles, and Lambda trigger metadata from a JSON snapshot, or converts an offline `aws iam get-account-authorization-details` export into one. Every reported step explains the policy statement, trust statement, or modeled post-state that supports it.

The tool runs entirely locally. It needs no AWS credentials, makes no API calls, performs no exploitation, and uses only the Python standard library at runtime.

## What it does

- **Escalation analysis:** 20 rules covering `iam:PassRole` chains (Lambda, EC2, CloudFormation, Glue, ECS, SageMaker, and Data Pipeline), credential takeover, policy and trust modification, group membership, and permissions-boundary changes.
- **Three-valued condition evaluation:** string, ARN, `Bool`, `Null`, numeric, date, and IP operators, plus `ForAnyValue:` / `ForAllValues:` and `...IfExists` modifiers. An optional CLI context (`--context` / `--context-file`) resolves condition keys; unresolved or unsupported conditions stay `UNKNOWN`.
- **Trust-exposure analysis:** a separate `trust` command classifies per-role external trust exposure.
- **Offline AWS export importer:** `import` (alias `convert`) converts an authorization-details export into a snapshot and reports gaps or assumptions as warnings.
- **Practical outputs:** text, JSON, and Mermaid reports, plus `--fail-on-finding` for confirmed findings.
- **Frozen test corpus:** 148 scenarios with expected labels and written rationale, backed by 566 automated tests.

## Strengths

- **Evidence over alerts:** each edge cites its supporting policy statement, trust statement, or synthetic post-state, and explicit `Deny` statements and documented API preconditions are checked before a finding is confirmed.
- **Conservative uncertainty:** chains with no `Deny` and at least one `UNKNOWN` step are reported under `unconfirmed`, never as confirmed `findings`. `--fail-on-finding` exits non-zero only for confirmed findings.
- **Corpus-first development:** scenarios and labels are written and frozen before rules change; label changes go through `corpus/CHANGELOG.md` without changing scenario semantics.
- **Transparent benchmarking:** an offline benchmark against Cloudsplaining 0.9.1 and PMapper 1.1.5 is published scenario by scenario ([benchmark/results.md](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer/blob/main/benchmark/results.md)). The results are presented as scenario-level verdicts, not accuracy scores, because the tools answer different questions. IAM Access Analyzer is referenced in the trust/external-access table only and was not run.
- **Low-friction and safe to run:** stdlib-only Python 3.11+, deterministic output, no credentials, no network access, and no changes to the analyzed account.

## Measured benchmark snapshot

Measured offline on 2026-12-26 against the frozen 148-scenario corpus:

| Ground truth (n) | Cloudsplaining: flagged / not | Cloudsplaining `-aR`: flagged / not | PMapper: flagged / not |
| --- | --- | --- | --- |
| `confirmed` (60) | 41 / 19 | 46 / 14 | 38 / 22 |
| `none` (65) | 45 / 20 | 45 / 20 | 12 / 53 |
| `unconfirmed-only` (14) | 10 / 4 | 10 / 4 | 1 / 13 |
| `trust-exposure` (9) | not_applicable | not_applicable | not_applicable |

Full method, scenario notes, and the raw output layout are in [benchmark/README.md](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer/blob/main/benchmark/README.md).

## Scope and limitations

- Analysis is static and single-account: SCPs, session policies, and resource-based policies beyond trust policies are not modeled, and cross-account trust exposure is reported by `trust` rather than as an `analyze` edge.
- Condition support is limited to the documented operator set. The `trust` command classifies conditions structurally and does not use the CLI evaluation context.
- Several rules intentionally model only admin-equivalent targets, wildcard resource probes, or synthetic post-states (for example, rewriting a policy, boundary, or trust document). Per-rule limitations are documented in the project README.
- The tool is an offline analyzer, not an exploitation framework or a replacement for AWS IAM Access Analyzer. Findings should be reviewed by an authorized owner before remediation.

## Future direction

These are planned improvements, not current features:

- Broaden IAM evaluation depth (SCPs, session policies, and resource-based policies) without sacrificing the three-valued conservative semantics.
- Extend service chains and existing-resource modeling, and add more frozen corpus scenarios alongside each change.
- Add workflow-friendly outputs such as SARIF and a diff mode for comparing snapshots over time.
- Validate against more sanitized, real-world-style exports and expand the independent benchmark matrix.

## Links

- [Source code and full documentation](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer)
- [Design, rule semantics, and limitations](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer/blob/main/docs/design.md)
- [Benchmark results](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer/blob/main/benchmark/results.md)
- [Scenario corpus index](https://github.com/omaressam34/IAM-Privilege-Escalation-Analyzer/blob/main/corpus/INDEX.md)
