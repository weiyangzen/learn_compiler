# Research: sources/rust/tests/ui/extern/extern-types-inherent-impl.rs

## Purpose
This report covers only the listed source file. The file tests inherent impl support on extern opaque types, including a cross-crate extern type.

## Important APIs/Data Structures
Key source-level items detected:
- `extern crate extern_types_inherent_impl;`
- `type Local;`
- `impl Local {`
- `fn foo(&self) {}`
- `fn use_foo(x: &Local, y: &CrossCrate) {`
- `fn main() {}`

## Control Flow
The test entry point is `main`, which drives the targeted expression or extern scenario directly. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- aux-build:extern-types-inherent-impl.rs
- feature gate(s): extern_types
- extern crate extern_types_inherent_impl

## Integration Points
- Compiletest mode: check-pass.
- The test integrates with auxiliary crates named in directives and depends on compiletest building them first.

## Risks
- Auxiliary crate names and output filenames must stay aligned with compiletest conventions.
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- //@ check-pass
- //@ aux-build:extern-types-inherent-impl.rs
- #![feature(extern_types)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
