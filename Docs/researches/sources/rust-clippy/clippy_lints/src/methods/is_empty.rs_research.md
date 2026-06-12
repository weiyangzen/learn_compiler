# Research: sources/rust-clippy/clippy_lints/src/methods/is_empty.rs

## Purpose
`is_empty.rs` detects `is_empty` calls whose result can be constant-evaluated. The file is part of Clippy's `methods` lint area and reports through `CONST_IS_EMPTY`.

## Important APIs/Data Structures
Entry points: `check`. Notable helpers: `is_under_cfg`, `expr_or_init`. Diagnostics are emitted with `span_lint`.

## Control Flow
The control path starts from `check`, then layers guards for constant evaluation, type-checking results, and parent-expression inspection. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: evaluates literal or local constant arguments before linting.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_hir`, `rustc_lint`, `super`. The file relies on diagnostic symbols such as no prominent `sym::` diagnostic names. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `is_empty`. It reports through `CONST_IS_EMPTY`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
Macro-origin spans are filtered or treated conservatively because source edits may not map to user code. Constant-evaluation based matches only cover values rustc can evaluate in this local context.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Const-eval tests should include literal values, local constants, and nonconstant expressions. Build signals are successful resolution of `clippy_utils`, `rustc_hir`, `rustc_lint`, `super` and continued availability of the diagnostic symbols no prominent `sym::` diagnostic names.
