# Research: sources/rust-clippy/clippy_lints/src/methods/skip_while_next.rs

## Purpose
Detects `.skip_while(...).next()` patterns and suggests `.find(...)`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, which receives the final expression in the chain.

## Control Flow
The check emits a help diagnostic when it sees the chain shape, explaining that `find` can express the same intent more directly.

## Dependencies
Uses Clippy diagnostic helpers, HIR expressions, and the parent method-chain matcher.

## Integration Points
Emits `SKIP_WHILE_NEXT`. The central method lint pass is responsible for recognizing that the receiver of `next` is a `skip_while` call.

## Risks
The predicate for `skip_while` is logically inverted relative to some `find` uses, so this module provides help rather than an aggressive machine replacement.

## Test/Build Signals
Tests should cover simple chains, longer iterator chains, non-iterator methods named `skip_while`, and cases where no direct suggestion should be emitted.
