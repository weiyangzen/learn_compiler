# Research: sources/rust/tests/ui/offload/check_config.rs

## Purpose
- This UI test is a MIR regression case covering construction, validation, optimization, or codegen-facing MIR behavior.
- Inline `//~` annotations make this a diagnostic-locking test as well as a semantic regression case.

## Important APIs/Data Structures
- Functions: `main`, `kernel_1`, `_kernel_1`.

## Control Flow
- Execution or checking enters `main`, which constructs the minimal receiver/value pattern needed for the test.

## Dependencies
- Unstable features enabled: `core_intrinsics`.
- Standard/core library touchpoints include `core::intrinsics`.

## Integration Points
- Revision and `cfg` handling make this one source contribute multiple expected outcomes to compiletest.

## Risks
- The main risk is over-broad refactoring: this compact file may look redundant but preserves a precise compiler behavior at a narrow edge.

## Test/Build Signals
- `//@ build-pass` means successful compilation is the signal; runtime execution is not required.
- Failure-mode directives require the listed diagnostics or failure status rather than a successful build.
- The compile flags are `-Zunstable-options -Zoffload=Enable -Clto=fat --emit=metadata`, `-Clto=thin`, which are part of the behavior under test.
- Revision directives run the same source under these configurations: `pass fail`.
- Target or environment filters constrain where this test is meaningful: `//@ needs-enzyme`.
- Inline annotations expect diagnostics including `ERROR : using the offload feature requires -Z offload=Enable`, `ERROR : using the offload feature requires -C lto=fat`.
