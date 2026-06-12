# Research: sources/rustc_codegen_gcc/triagebot.toml

## Purpose

This configuration enables triagebot issue-link normalization checks for the rustc_codegen_gcc repository.

## Important APIs and Data Structures

The important data is the `[issue-links]` table, with comments explaining that uncanonicalized issue links are prevented to avoid linking wrong issues in rust-lang/rust.

## Control Flow

Triagebot reads the TOML configuration and applies its default issue-link rules for repository interactions.

## Dependencies

It depends on triagebot's TOML schema and the Rust project infrastructure that runs triagebot.

## Integration Points

It integrates with PR and issue automation rather than compiler codegen.

## Risks

Risks are low; an empty table relies on triagebot defaults and could become ambiguous if the schema changes.

## Test and Build Signals

The signal is triagebot accepting the configuration and enforcing canonical issue links.
