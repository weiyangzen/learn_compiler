# Research: sources/llvm-project/openmp/runtime/src/kmp_debugger.h

## Purpose

`kmp_debugger.h` is a small debugger-support header compiled only when `USE_DEBUGGER` is enabled. It exposes a debugger-visible flag and a query hook that let debugger tooling detect and influence OpenMP runtime behavior while a program is being inspected.

The file is intentionally declarative. It does not implement debugger behavior; it defines the C-linkage surface that debugger-aware runtime code and external debuggers can use to coordinate OpenMP thread/team/task visibility.

## Important APIs and Data Structures

- `extern int __kmp_debugging` is a boolean-like global that a debugger may set to indicate that the OpenMP runtime is executing under debugger control.
- `int __kmp_omp_num_threads(ident_t const *ident)` returns a debugger-requested thread count for a parallel region identified by compiler source-location metadata.
- `ident_t const *ident` is the only data-structure dependency in the public function signature. The header relies on `ident_t` being declared before this header is included, normally through `kmp.h`.
- The `extern "C"` block preserves C ABI names for debugger tools and runtime code compiled as C++.

## Control Flow

At compile time, the entire header body is excluded unless `USE_DEBUGGER` is true. When enabled, including runtime code sees the `__kmp_debugging` declaration and can branch on it.

At runtime, a debugger can set `__kmp_debugging`. Runtime code can then assign unique identifiers to teams and tasks and expose internal structure metadata to the debugger, according to the comments. When a parallel region is encountered, code can call `__kmp_omp_num_threads(ident)` to ask whether the debugger requested a source-location-specific thread-count override.

## Dependencies

The header depends on:

- `USE_DEBUGGER` feature configuration.
- `ident_t` from the OpenMP runtime's internal metadata model.
- C++ linkage guards so the declarations remain callable from C-style debugger integrations.

It has no direct includes and therefore assumes the including file has already provided required type definitions.

## Integration Points

The main integration point is `kmp.h`, which conditionally includes debugger support and defines the broader OpenMP runtime data structures referenced by debugger tooling. Runtime initialization and fork/join paths can use `__kmp_debugging` to decide whether to maintain debugger-friendly team/task identifiers.

External debuggers integrate by locating the exported global and documented runtime debug structures. Compiler-generated source locations integrate through `ident_t`, allowing a debugger to target a specific parallel region rather than changing every region globally.

## Risks

- The header has an implicit dependency on `ident_t`; including it in isolation would not compile.
- `__kmp_debugging` is a global mutable flag visible outside the runtime, so changes to its type, name, or linkage would break debugger tooling.
- `__kmp_omp_num_threads` is source-location sensitive. Any change to how `ident_t` encodes source locations can affect debugger thread-count overrides.
- Since the whole file is feature-gated, changes may be missed by ordinary builds that do not enable `USE_DEBUGGER`.

## Test and Build Signals

Useful build signals are OpenMP runtime builds with `USE_DEBUGGER` enabled and disabled. The disabled build should not expose this header's declarations; the enabled build should compile all consumers that reference `__kmp_debugging` or `__kmp_omp_num_threads`.

Runtime signals should include starting an OpenMP program under a supported debugger, verifying that team/task identifiers become available when debugging is enabled, and confirming that a per-parallel-region thread-count override through `ident_t` is honored.

No build or test command was run for this report; the file was inspected directly.
