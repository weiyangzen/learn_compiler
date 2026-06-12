# Research: sources/rust-clippy/clippy_lints/src/methods/str_splitn.rs

## Purpose
Detects needless `splitn`/`rsplitn` calls and manual `split_once`/`rsplit_once` implementations.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Important types include `IterUsageKind`, `UnwrapKind`, `IterUsage`, and `IndirectUsage`. Helpers include `parse_iter_usage`, `check_manual_split_once`, `check_manual_split_once_indirect`, `indirect_usage`, and `lint_needless`.

## Control Flow
The check requires a count of at least two and a string receiver. It parses parent iterator usage to see whether only `next`, `nth`, `skip(...).next`, or `itertools::next_tuple` is consumed. Counts larger than needed produce `NEEDLESS_SPLITN`; count two plus supported MSRV can produce direct or indirect `split_once` suggestions, including multipart rewrites for `let mut iter = ...; let a = iter.next()?; let b = iter.next()?;`.

## Dependencies
Uses constant evaluation, MSRV for `str::split_once`, HIR parent iteration, local-use analysis, visitor traversal, diagnostic multipart suggestions, and `itertools` path matching.

## Integration Points
Emits `NEEDLESS_SPLITN` and `MANUAL_SPLIT_ONCE`. It relies on method-call dispatch to supply method name, receiver, pattern argument, count, and MSRV.

## Risks
This module rewrites across statements for indirect usage, so it carefully checks mutability, matching unwrap styles, local use after the second access, syntax context, and binding names.

## Test/Build Signals
Tests should cover direct `nth(1)`, `skip(1).next`, `next_tuple`, `rsplitn` reversal, indirect two-statement extraction, mixed unwrap styles, later iterator reuse, and MSRV gating.
