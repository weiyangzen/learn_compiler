# Research: sources/nasm/include/error.h

## Purpose
`error.h` defines NASM's diagnostic API, severity encoding, warning state machinery, debug/info gating, and callbacks required by the assembler and standalone tools.

## Important APIs/Data Structures
- `errflags` is a 32-bit severity/flag/warning field.
- Diagnostic functions include `nasm_error`, `nasm_warn_`, `nasm_nonfatal`, `nasm_fatal`, `nasm_critical`, `nasm_panic`, and varargs counterparts.
- Severity constants range from listing messages through warnings, nonfatal errors, fatal errors, critical errors, and panics.
- Warning bits use `WARN_SHR`, `WARN_IDX`, `WARNING(x)`, and `warning_state`.
- `struct errinfo erropt` stores output file, worst severity, suppression mask, debug/info levels, and panic policy.
- Error hold stack API supports tentative diagnostics.

## Control Flow
The header provides inline `warn_active()`, `debug_level()`, and `info_level()` checks and variadic macros that avoid calling diagnostic functions unless enabled. Runtime implementation is external except for these gates.

## Dependencies
It includes `compiler.h` for printf/no-return attributes and then `warnings.h` for generated warning identifiers and `warning_state`.

## Integration Points
Parser, preprocessor, assembler, output backends, and ndisasm stubs all use this API. `diserror.c` implements a minimal subset for the standalone disassembler.

## Risks
Severity ordering is semantically important because fatal thresholds rely on numeric comparison. Warning index encoding must match the generated warning table. Variadic macro and compile-out behavior must not evaluate expensive arguments unexpectedly in unsupported configurations.

## Test/Build Signals
Tests should cover warning enable/disable/error promotion, held diagnostics, debug/info level filtering, fatal no-return behavior, and standalone ndisasm linkage with the stub implementation.
