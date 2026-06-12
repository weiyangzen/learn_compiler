# Research: sources/rust/tests/ui/extern/bad-external-async-fn-issue-146754.rs

## Purpose
This report covers only the listed source file. The file checks that async qualifiers inside extern blocks are rejected even with additional type errors.

## Important APIs/Data Structures
Key source-level items detected:
- `async fn function() -> [(); || {}];`
Expected diagnostic markers include:
- `//~^ ERROR functions in \`extern\` blocks cannot have \`async\` qualifier`
- `//~^^ ERROR mismatched types`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- edition:2024

## Integration Points
- Expected diagnostics are embedded with compiletest annotations (2 diagnostic marker lines detected).

## Risks
- Diagnostic wording, labels, and span placement are part of the test contract and can fail after otherwise-correct compiler changes.

## Test/Build Signals
- //@ edition:2024
- #![crate_type = "lib"]
- Diagnostic markers counted in source: errors/explicit error text=2, warnings=0, notes/help=0.
