# Research: sources/rust/compiler/rustc_builtin_macros/src/lib.rs

## Purpose
This is the crate root for `rustc_builtin_macros`. It declares feature gates/modules and registers built-in macro expanders, built-in attributes, built-in derives, quote expansion, and contracts attributes with the compiler resolver.

## Important APIs/data structures
The key exported function is `register_builtin_macros(resolver: &mut dyn ResolverExpand)`. Local helper macros `register_bang`, `register_attr`, and `register_derive` convert symbol-to-expander mappings into `SyntaxExtensionKind` registrations. The file also publicly exposes modules such as `asm`, `cmdline_attrs`, `contracts`, `proc_macro_harness`, `standard_library_imports`, `test_harness`, and `util`.

## Control flow
`register_builtin_macros` creates a `register` closure over the resolver, registers legacy bang macros in alphabetical order, registers legacy attributes, registers built-in derives using `BuiltinDerive`, then registers the proc-macro `quote` bridge and contracts attributes. There is no runtime expansion logic here beyond the registration table.

## Dependencies
The file depends on `rustc_expand::base` resolver and syntax extension types, `rustc_expand::proc_macro::BangProcMacro`, `rustc_proc_macro::bridge::client`, and `rustc_span::sym`. It imports all deriving implementations through `crate::deriving::*`.

## Integration points
This function is the integration boundary between rustc's resolver/expansion engine and the individual macro modules. Any missing or incorrect registration makes a built-in macro unavailable or routes it to the wrong expander. Public modules are used by other compiler passes, such as test and proc-macro harness injection.

## Risks
The registration map is broad and user-facing. Symbol mismatches, wrong `SyntaxExtensionKind`, or accidental removal can break language features. The crate uses several internal feature gates, so changes to rustc internals may require synchronized updates here and in registered modules.

## Test/build signals
Crate compilation checks that all referenced module functions exist and have compatible types. Rustc bootstrap and UI tests validate that registered macros and derives are recognized and expand correctly.
