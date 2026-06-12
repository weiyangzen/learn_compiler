# Research: sources/rust-clippy/clippy_lints/src/methods/format_collect.rs

## Purpose
`format_collect.rs` detects mapping with `format!` before collecting into `String` and recommends a direct string-building pattern. The file is part of Clippy's `methods` lint area and reports through `FORMAT_COLLECT`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `peel_non_expn_blocks`. Diagnostics are emitted with `span_lint_and_then`.

## Control Flow
The control path starts from `check`, then layers guards for closure-body inspection, type-checking results, and macro-expansion filtering. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: builds richer diagnostics with notes, help, or multipart suggestions, opens closure bodies and compares parameters, returned expressions, or captures, and skips macro-expanded code where source edits may not map cleanly.

## Dependencies
Top-level dependencies come from `super`, `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span`. The file relies on diagnostic symbols such as no prominent `sym::` diagnostic names. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `format_collect`. It reports through `FORMAT_COLLECT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Closure-shape tests should include simple closures, block bodies, captures, and parameter patterns that almost match but should be rejected. Build signals are successful resolution of `super`, `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_span` and continued availability of the diagnostic symbols no prominent `sym::` diagnostic names.
