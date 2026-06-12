# Research: sources/rust/src/tools/clippy/clippy_lints/src/let_if_seq.rs

## Purpose
This file implements `LET_IF_SEQ`, a style lint that detects a variable initialized and then immediately assigned in every branch of a following `if`/`else` sequence. It suggests turning the `if` expression into the initializer.

## Important APIs/Data Structures
The pass is `LetIfSeq`. It uses HIR block/statement/expression forms, resolution helpers, and source snippets. Core helpers are `check_block_inner`, which matches the statement sequence, and `check_assign`, which validates branch assignments to the same local.

## Control Flow
`check_block` scans adjacent statement pairs inside a block. For each local declaration followed by an `if`, it verifies the local is mutable, identifies assignment expressions in each branch, checks that assignments target the same local binding, and confirms the assignment value types match expectations. It then emits a multipart suggestion rewriting the let initializer and removing later assignments.

## Dependencies
The file depends on HIR block traversal, expression classification, local resolution, snippet extraction with context, and diagnostics with multipart suggestions.

## Integration Points
`lib.rs` registers `LetIfSeq` as a late pass. It is standalone but overlaps conceptually with other style lints that simplify conditional initialization.

## Risks
Control-flow equivalence is the key risk: missing `else` branches, side effects, diverging branches, or macro-generated spans can make suggestions unsafe. The implementation narrows matching to straightforward assignments in an adjacent `if` sequence to control that risk.

## Test/Build Signals
Tests should cover simple if/else assignment, nested else-if chains, missing else branches, assignments to different locals, macro expansions, type mismatches, and suggestion applicability. Build signals are successful local binding resolution and source text recovery.
