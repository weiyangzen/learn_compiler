# Research: sources/valgrind/none/tests/ppc64/test_touch_tm.c

## Purpose
Forces the compiler to emit a broad set of PowerPC Transactional Memory instructions so Valgrind can verify that it recognizes them. The comment notes that, at the time of the test, only `tbegin` performs meaningful behavior in Valgrind and the others are treated as no-ops.

## Important APIs/Data Structures
- `main` is the only function.
- HTM builtins exercised include `__builtin_tabort`, `__builtin_tabortwc`, `__builtin_tabortwci`, `__builtin_tbegin`, `__builtin_tend`, `__builtin_trechkpt`, `__builtin_treclaim`, and `__builtin_tsr`.
- On PPC64, it also emits doubleword abort compare builtins `__builtin_tabortdc` and `__builtin_tabortdci`.

## Control Flow
When `SUPPORTS_HTM` is defined, `main` executes each builtin sequentially, primarily to make the instructions appear in the binary. There is no result validation beyond completing without Valgrind decode failures. Without HTM support, the executable prints `No HTM support.`

## Dependencies
- Gated by `SUPPORTS_HTM`; PPC64-only builtins are additionally gated by `__PPC64__`.
- Requires compiler support for PPC HTM builtins. The source explicitly leaves `tcheck` disabled because the compiler did not recognize it.
- Uses `<stdio.h>` only for fallback output.

## Integration Points
- Complements `test_tm.c` by testing instruction recognition breadth rather than transaction success semantics.
- Integrated as a Valgrind PPC64 `none` test through basename-matched expected output.

## Risks
- Some builtins are noted as not recognized by early hardware, so runtime support may differ even when the compiler emits them.
- Because most instructions are expected to act as no-ops under Valgrind, semantic regressions beyond decode/dispatch may not be caught.
- Compiler builtin availability is version-sensitive.

## Test/Build Signals
- Supported runs normally complete silently with zero exit status.
- Unsupported builds print `No HTM support.`.
- Any unrecognized instruction under Valgrind would typically show up as a signal or stderr mismatch in the `.vgtest`.
