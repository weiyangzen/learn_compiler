# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/eager.rs

## Purpose
This file implements the support machinery for eagerly expanded built-in macros. Eager expansion expands macros inside the argument of an eager macro before the outer macro is evaluated, matching Rust's stable behavior for macros like `include!`, `concat!`, and `env!`.

## Important APIs/Data Structures
- `EagerCallBackFn` is a callback that reports discovered macro calls and their allocated `MacroCallId`s.
- `expand_eager_macro_input` creates an initial macro call for the raw argument, expands and parses it, recursively expands nested macros in the argument syntax, converts the resulting syntax back into token trees, and creates the final eager macro call with `EagerCallInfo`.
- `lazy_expand` expands a non-eager nested macro and reports it through the callback.
- `eager_macro_recur` walks syntax, resolves nested macro paths, recursively expands eager or lazy macros, edits the syntax tree with replacements, and builds a combined expansion span map.

## Control Flow
`expand_eager_macro_input` first creates a temporary macro call whose expansion target is an expression so the parent file exists for query purposes. It obtains the raw macro arg and parsed expansion, then calls `eager_macro_recur`. The recursive walker scans macro calls in preorder, resolves each path with the supplied resolver, and either recursively handles another eager builtin or lazily expands ordinary macros before continuing recursion inside their output. Replacements are collected and applied in reverse order through `SyntaxEditor`. Finally, the expanded syntax is converted to an invisible token tree and stored as `EagerCallInfo` on a new macro call for the original eager builtin.

## Dependencies
The file depends on crate data, syntax pointers and editing APIs, syntax_bridge token conversion, local macro IDs/kinds/defs, `ExpandDatabase`, `ExpansionSpanMap`, `ExpandTo`, `ExpandResult`, `ExpandError`, `InFile`, and `ModPath`. Name resolution is delegated to a caller-provided `resolver`.

## Integration Points
`db.rs` recognizes `MacroCallKind::FnLike { eager: Some(...) }` and uses the stored eager argument when expanding `MacroDefKind::BuiltInEager`. Macro collection code can use the callback to register eager and nested macro calls. `builtin/fn_macro.rs` supplies the actual eager builtin expander functions once the input has been prepared.

## Risks
Eager expansion has intentionally non-module-building semantics and resolves names at the root eager macro location. This can diverge from later name availability and must not use speculative module structure. Span-map composition is delicate because the recursion replaces syntax while preserving offsets into expanded maps. The implementation reports only one error inside eager expansions, so secondary errors can be lost. Whole-root replacement exits early, and partial replacements rely on reverse application order.

## Test/Build Signals
There are no local tests. Useful signals are tests for nested `concat!`, `include!`, `env!`, eager macros containing ordinary macros, unresolved nested macro diagnostics, and span mapping from eagerly expanded inputs. Build checks catch API drift in syntax editing and macro call structures.
