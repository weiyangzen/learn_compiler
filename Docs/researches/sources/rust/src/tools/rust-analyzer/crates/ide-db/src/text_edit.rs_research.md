# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/text_edit.rs

## Purpose
This file defines rust-analyzer's core text edit representation. It models edits as non-overlapping `Indel` operations and packages them into `TextEdit`, which can be applied to source text or sent through source-change infrastructure.

## Important APIs/Data Structures
`Indel` stores inserted text plus the original `TextRange` to delete, with constructors for insert, delete, and replace. `TextEdit` owns a sorted, disjoint vector of `Indel`s and an optional `ChangeAnnotationId`. `TextEditBuilder` accumulates edits, checks invariants, coalesces adjacent edits, and can test whether an offset is invalidated.

## Control Flow
Single-edit application directly calls `Indel::apply`; multi-edit application first computes final and maximum text size, reserves capacity, then applies edits in reverse order so original offsets remain valid. `finish` sorts and validates edits, then merges adjacent changes. `union` merges two sorted edit streams and rejects overlaps.

## Dependencies
The module depends on `span` text types, `itertools` for merge/dedup/coalesce behavior, and `ChangeAnnotationId` from `source_change`.

## Integration Points
Diagnostics and assists build `TextEdit`s for `SourceChange`, including files in this work item such as field shorthand, generic-argument removal, JSON conversion, missing fields, and missing unsafe fixes.

## Risks
All ranges are byte offsets into the original text; applying invalid ranges can panic. The overlap invariant is enforced by assertions, so callers must not construct conflicting edits. Insertions at the same offset are intentionally not deduplicated, which is important but can surprise merge callers.

## Test/Build Signals
The file contains unit tests below the implementation. Broader signals come from any assist or diagnostic fix tests that apply `TextEdit` through `SourceChange`.
