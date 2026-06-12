# Research: sources/nasm/test/aouttest.c

## Purpose

`aouttest.c` is the C harness for the a.out assembly tests. It validates that NASM-produced a.out objects expose callable functions and data symbols with the expected ABI, relocations, and common/BSS behavior.

## Important APIs/Data Structures

- External functions: `lrotate(int32_t, int)` and `greet(void)`.
- External data: `asmstr[]`, `selfptr`, `textptr`, `integer`, and `commvar`.
- Standard headers: `<stdio.h>` for output and `<inttypes.h>` for fixed-width integer types.

## Control Flow

`main()` prints expected values, calls `lrotate()` twice with different counts, prints the assembly-owned string, initializes `integer` and `commvar`, calls `greet()` to print assembly-side data access, and finally compares exported pointer data against C addresses for `greet` and `selfptr`.

## Dependencies

The harness depends on an a.out-capable C toolchain, matching 32-bit C calling conventions, and the assembly file's symbol naming conventions. It expects the linker to resolve C names to the assembly symbols emitted in the a.out object.

## Integration Points

It integrates directly with `aouttest.asm` and can also be used with the shared-object variant from `aoutso.asm`. The comments document manual builds with NASM followed by a C compiler link step.

## Risks

The code assumes `%lx` is suitable for printing `int` return values promoted through the call expression, which is historically tolerated in this test context but not ideal for portable C. The harness is also platform-specific because modern ELF toolchains generally cannot link or execute a.out artifacts without compatibility support.

## Test/Build Signals

Successful execution should print two known rotate results, the `hello, world` string from assembly, the integer values `1234`, `1235`, and `4321`, and two pointer-comparison lines where the paired addresses are equal.
