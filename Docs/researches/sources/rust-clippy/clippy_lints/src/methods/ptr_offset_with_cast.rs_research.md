# Research: sources/rust-clippy/clippy_lints/src/methods/ptr_offset_with_cast.rs

## Purpose
Flags pointer offset calls whose argument is cast to `isize` or `usize`, suggesting a method that takes the original unsigned distance where appropriate.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. A small `Method` enum represents pointer APIs and implements `Display` for diagnostics and suggestions.

## Control Flow
The check inspects the offset argument for cast expressions and determines whether the receiver method can be replaced by `add` or `sub`. It builds a suggestion that removes the cast and changes the method name.

## Dependencies
Uses HIR cast expressions, source snippets, diagnostic helpers, and method-name symbols from Clippy/Rust.

## Integration Points
Emits `PTR_OFFSET_WITH_CAST` and depends on the parent method lint pass to call it only for pointer offset candidates.

## Risks
Incorrectly removing casts could change semantics if the cast is not the simple pointer-distance conversion expected by the lint. Applicability must reflect snippet certainty.

## Test/Build Signals
Coverage should include `offset(x as isize)`, `wrapping_offset`, unsigned casts, negative-style cases, and non-cast arguments that must not lint.
