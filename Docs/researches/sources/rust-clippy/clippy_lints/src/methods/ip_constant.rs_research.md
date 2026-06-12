# Research: sources/rust-clippy/clippy_lints/src/methods/ip_constant.rs

## Purpose
`ip_constant.rs` detects hand-written well-known IP addresses and suggests associated constants. The file is part of Clippy's `methods` lint area and reports through `IP_CONSTANT`.

## Important APIs/Data Structures
Entry points: `check`. Diagnostics are emitted with `span_lint_and_then`. Suggestion applicability values used here include `MachineApplicable`.

## Control Flow
The control path starts from `check`, then layers guards for constant evaluation, and path and associated-item resolution. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: evaluates literal or local constant arguments before linting, builds richer diagnostics with notes, help, or multipart suggestions, and marks mechanically safe rewrites where the source pattern is fully recognized.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `super`. The file relies on diagnostic symbols such as `Ipv4Addr`, `Ipv6Addr`, `new`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `ip_constant`. It reports through `IP_CONSTANT`, so lint registration, levels, documentation, and UI tests are managed by the parent methods lint module.

## Risks
Constant-evaluation based matches only cover values rustc can evaluate in this local context.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Const-eval tests should include literal values, local constants, and nonconstant expressions. Suggestion tests should verify spans, snippets, and applicability markings, especially around comments and macro expansions. Build signals are successful resolution of `clippy_utils`, `rustc_data_structures`, `rustc_errors`, `rustc_hir`, `rustc_lint`, `super` and continued availability of the diagnostic symbols `Ipv4Addr`, `Ipv6Addr`, `new`.
