# Research: sources/llvm-project/polly/include/polly/Support/GICHelper.h

## Purpose

`Support/GICHelper.h` declares helper functions and RAII guards for working with ISL objects in Polly. It covers APInt/ISL value conversion, ISL object stringification and dumping, raw-stream operators, ISL-compatible naming, diagnostic streaming, and ISL operation quotas.

## Important APIs and Data Structures

- `isl_valFromAPInt`, `valFromAPInt`, `APIntFromVal` convert between LLVM `APInt` and ISL integer values with explicit signedness semantics.
- `stringFromIslObj` overloads are generated for many ISL C and C++ object types.
- Debug-only `dumpIslObj` overloads wrap ISL dump functions and schedule-node dumping to raw streams.
- `operator<<` overloads print raw ISL pointers through `stringFromIslObj`.
- `getIslCompatibleName` builds stable ISL-safe names from prefixes, values/names, numbers, and suffixes.
- `operator<<(DiagnosticInfoOptimizationBase &, const isl::union_map &)` supports optimization diagnostics.
- `IslQuotaScope` and `IslMaxOperationsGuard` limit ISL operations and manage `ISL_ON_ERROR_CONTINUE` behavior.

## Control Flow

Conversion helpers are called when moving scalar integer values between LLVM and ISL. String/dump helpers provide common debug output. Quota guards are stack objects: `IslMaxOperationsGuard` resets ISL errors and starts an operation counter, optionally entering an `IslQuotaScope`; `IslQuotaScope` temporarily sets ISL's on-error mode and max operations, then restores state on destruction.

## Dependencies

The header depends on LLVM `APInt`, diagnostic info, raw streams, and ISL context/options/no-exception wrappers.

## Integration Points

These helpers support most Polly code that emits ISL, builds ISL identifiers, reports optimization diagnostics, or protects expensive ISL operations during detection, dependence analysis, simplification, and schedule optimization.

## Risks

Signedness conversion is subtle; wrong APInt interpretation changes parameter bounds or constants. ISL raw pointer stream overloads are convenient but rely on valid pointer lifetimes. Quota guards disallow nested max-operation scopes and assert on incorrect nesting, so callers must coordinate. Changing ISL error mode inside a quota scope can break restoration assumptions.

## Test and Build Signals

Tests should cover signed and unsigned APInt conversions, negative values, string output for null and non-null ISL objects, stable naming with and without instruction names, and quota-exceeded behavior. Build signals include ISL API changes or LLVM diagnostic/raw-stream changes.
