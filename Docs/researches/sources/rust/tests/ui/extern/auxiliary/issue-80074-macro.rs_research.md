# Research: sources/rust/tests/ui/extern/auxiliary/issue-80074-macro.rs

## Purpose
This report covers only the listed source file. The file provides auxiliary macros and a renamed macro for macro visibility tests.

## Important APIs/Data Structures
Key source-level items detected:
- `macro_rules! foo_ { () => {}; }`
- `macro_rules! bar { () => {}; }`

## Control Flow
The file is compiled as a library or auxiliary crate; downstream tests exercise the exported items. The central flow goes through extern item lowering, ABI validation, foreign-item checking, extern type layout, or runtime calls through extern function pointers.

## Dependencies
- edition:2018

## Integration Points
- The file integrates with the UI suite by being compiled directly and matching the resulting success or diagnostic output.

## Risks
- The main risk is accidental broadening or narrowing of the compiler behavior this small regression test is pinning down.

## Test/Build Signals
- //@ edition:2018
- Diagnostic markers counted in source: errors/explicit error text=0, warnings=0, notes/help=0.
