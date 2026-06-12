# Research: sources/rust/tests/ui/extern/auxiliary/extern-types-inherent-impl.rs

## Purpose
This report covers only the listed source file. The file tests inherent impl support on extern opaque types, including a cross-crate extern type.

## Important APIs/Data Structures
Key source-level items detected:
- `pub type CrossCrate;`
- `impl CrossCrate {`
- `pub fn foo(&self) {}`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- feature gate(s): extern_types

## Integration Points
- The file integrates with the UI suite by being compiled directly and matching the resulting success or diagnostic output.

## Risks
- Extern opaque types interact with unstable feature gates, layout rules, pointer metadata, and auto-trait assumptions.

## Test/Build Signals
- #![feature(extern_types)]
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
