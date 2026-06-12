# Research: sources/uclibc-ng/extra/scripts/gen_bits_syscall_h.sh

## Purpose
This script auto-generates a `bits/sysnum.h` header mapping kernel `__NR_*` and ARM private syscall numbers to uClibc `SYS_*` definitions.

## Important APIs/Data Structures
It uses `CC`, `KERNEL_HEADERS`, `INCLUDE_OPTS`, `and CC_SYSNUM_ARGS. It extracts preprocessor #define/#undef lines for __ARM_NR_ and __NR_`, `prefixes temporary marker names`, `re-preprocesses`, `and emits final #undef`, `#define`, `and SYS_name` macros.

## Control Flow
The script determines include options, chooses compiler dump flags based on compiler name, preprocesses `<asm/unistd.h>`, filters syscall macros with `sed`, preprocesses again, and wraps the result in a fixed include guard.

## Dependencies
It depends on shell, `sed -r`, a working C preprocessor in `$CC`, and kernel headers containing `asm/unistd.h`.

## Integration Points
The generated header is included through `<sys/syscall.h>` and establishes the syscall number namespace for uClibc.

## Risks
The header comment states there is no error checking. Compiler-specific preprocessor output differences or missing kernel headers can produce incomplete generated headers.

## Test/Build Signals
Valid output starts with `/* WARNING!!! AUTO-GENERATED FILE!!! */`, has `_BITS_SYSNUM_H`, and contains `#define SYS_*` mappings for the target architecture.
