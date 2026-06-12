# Research: sources/rust/compiler/rustc_codegen_gcc/triagebot.toml

## Purpose

`triagebot.toml` configures Rust triagebot behavior for this subtree. The visible configuration enables issue-link canonicalization checks.

## Important APIs/Data Structures

The important data structure is the TOML table `[issue-links]`. The file is declarative and contains no executable code.

## Control Flow

Triagebot reads the TOML configuration when processing repository interactions. The control flow is external to the repo: bot rules apply to issue and PR comments or metadata.

## Dependencies

Dependencies are triagebot's configuration schema and the Rust project's issue-link policy.

## Integration Points

It integrates with repository automation and review hygiene, not with rustc_codegen_gcc compilation.

## Risks

Risks are configuration drift with triagebot's schema or unintentionally disabling/enabling bot behavior for issue references.

## Test/Build Signals

Signals are triagebot accepting the config and enforcing canonical issue links in relevant project interactions.
