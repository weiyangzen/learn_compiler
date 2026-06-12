# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/bits/sigcontextinfo.h

## Purpose
Provides SPARC64 libc internal `<bits/sigcontextinfo.h>` ABI definitions that back public headers while matching Linux/SPARC64 kernel values and uClibc type conventions.

## Important APIs/Data Structures
Key macros/constants: `STACK_BIAS=2047`, `SIGCONTEXT=struct sigcontext *`, `SIGCONTEXT_EXTRA_ARGS=#define GET_PC(__ctx)	((void`, `ADVANCE_STACK_FRAME`, `GET_STACK`, `GET_FRAME`, `CALL_SIGHANDLER. Data structures/types include sigcontext`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<signal.h>`, `<sys/stat.h>`, `<sys/types.h>`, or syscall wrappers; applications should not include it directly unless the guard permits it.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
