# Research: sources/valgrind/none/tests/ppc32/test_touch_tm.c

## Purpose

`test_touch_tm.c` is an instruction-coverage smoke test for PPC transactional memory builtins. It intentionally causes the compiler to emit each supported TM instruction so Valgrind can verify that the decoder recognizes them, even where Valgrind treats most of them as no-ops.

## Important APIs and Data Structures

- Build guard: all TM builtins are compiled only under `SUPPORTS_HTM`.
- Builtins exercised include `__builtin_tabort`, optional PPC64 `__builtin_tabortdc` and `__builtin_tabortdci`, `__builtin_tabortwc`, `__builtin_tabortwci`, `__builtin_tbegin`, `__builtin_tend`, `__builtin_trechkpt`, `__builtin_treclaim`, and `__builtin_tsr`.
- `main()` is the only function and returns success.

## Control Flow

When HTM is supported, `main()` executes the TM builtins sequentially. The comment notes that only `tbegin` currently has meaningful Valgrind behavior and the rest are treated as no-ops for the purpose of recognition. Without HTM support, the program prints `No HTM support.`.

## Dependencies

The file depends on compiler support for PPC HTM builtins and the `SUPPORTS_HTM` macro. PPC64-only abort variants are additionally guarded by `__PPC64__`. It otherwise only depends on `<stdio.h>`.

## Integration Points

This program integrates with Valgrind's PPC instruction decoder regression tests. It is less about result computation and more about ensuring the generated executable contains TM opcodes that Valgrind can translate or ignore intentionally.

## Risks

Some builtins are unavailable on older compilers or older hardware, as noted by the comments around `tcheck`, `trechkpt`, and `treclaim`. Executing abort and reclaim-like operations outside a real transaction can be environment-sensitive, so expected behavior depends on how Valgrind models or suppresses those instructions.

## Test and Build Signals

The main build signal is successful compilation on a toolchain that defines `SUPPORTS_HTM` and knows the listed builtins. Runtime success is process exit code 0 with no unexpected illegal-instruction or translation failures under Valgrind. Unsupported builds should print `No HTM support.`.
