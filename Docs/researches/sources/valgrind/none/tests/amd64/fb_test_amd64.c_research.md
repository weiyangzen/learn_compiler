# Research: sources/valgrind/none/tests/amd64/fb_test_amd64.c

## Purpose

This is a broad amd64 CPU instruction regression test derived from Fabrice Bellard's x86 CPU test. It generates many integer, flag, shift, multiply/divide, LEA, floating-point, FPU environment, and conditional-move checks, then hashes the textual trace with an embedded MD5 implementation to produce a compact final signature.

## Important APIs/Data Structures

- Embedded MD5 implementation: `MD5_CTX`, `MD5_Init`, `MD5_Update`, `MD5_Final`, and helper macros such as `F`, `G`, `H`, `I`, `STEP`, `SET`, and `GET`.
- Trace sink: `xxprintf_start()`, `xxprintf()`, and `xxprintf_done()` hash formatted test output instead of printing every line.
- Condition-code definitions: `CC_C`, `CC_P`, `CC_A`, `CC_Z`, `CC_S`, `CC_O`, and `CC_MASK`.
- Macro inclusion points instantiate `fb_test_amd64.h`, `fb_test_amd64_shift.h`, and `fb_test_amd64_muldiv.h` for specific instructions.
- Test functions include `test_lea`, `test_fops`, `test_fcmp`, `test_fcvt`, `test_fconst`, `test_fenv`, `test_fcmov`, `test_floats`, `test_mul`, and disabled/commented test families such as some `jcc`, `bsx`, and string tests.

## Control Flow

Compilation first expands included template headers repeatedly under different `OP` and feature macros, creating instruction-specific helper functions. At runtime, `main()` starts the MD5 accumulator, calls selected test families in a fixed order, finalizes and prints the digest, and returns zero. The chosen test families execute inline assembly and C math operations, formatting each result through `xxprintf()` so the final checksum reflects the full behavioral trace.

## Dependencies

- Standard C headers: `<stdlib.h>`, `<stdio.h>`, `<string.h>`, `<inttypes.h>`, `<math.h>`, `<stdarg.h>`, and `<assert.h>`.
- Local template headers: `fb_test_amd64.h`, `fb_test_amd64_shift.h`, and `fb_test_amd64_muldiv.h`.
- Requires GNU inline assembly and amd64 instruction support for the instantiated operations, including condition-code manipulation via `pushfq`/`popfq`.
- Floating-point tests depend on libm functions such as `fmod`, `sqrt`, `sin`, `cos`, `tan`, `log`, `exp`, `atan2`, `asin`, `acos`, and `atan`.

## Integration Points

- Serves as the harness owner for the three listed template headers.
- Exercises Valgrind's amd64 instruction semantics at scale while reducing output comparison to a final MD5 line.
- The expected digest is documented in a source comment: `66802c845574c7c69f30d29ef85f7ca3`.
- The `xxprintf` hashing layer is the key integration between each test helper and the observable output.

## Risks

- Because only the final MD5 is printed, a mismatch requires extra tracing to locate the exact instruction family that changed.
- `TEST_INTEGER_VERBOSE` is set to `1`, making integer coverage very large and runtime-sensitive.
- Some inline assembly is noted as optimization-level-sensitive and left disabled; re-enabling those paths risks nondeterministic output.
- Math library and FPU formatting behavior can vary across platforms, which can change the hash even if instruction semantics are acceptable.
- Template-header macro state must be carefully reset between includes.

## Test/Build Signals

- Build signal: successful compilation requires all three local template headers, GNU amd64 inline assembly, and libm linkage.
- Runtime pass signal: stdout prints `final MD5 = 66802c845574c7c69f30d29ef85f7ca3` according to the in-file expected checksum comment.
- Failure signal: assertion failure in `xxprintf`, crashes in inline assembly, or a different final MD5 indicates a semantic, formatting, or platform drift.
