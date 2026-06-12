# Research: sources/llvm-project/openmp/runtime/src/kmp_platform.h

## Purpose

`kmp_platform.h` is the OpenMP runtime's compile-time operating-system and architecture detector. It normalizes preprocessor symbols from compilers and targets into `KMP_OS_*`, `KMP_ARCH_*`, 32-bit/64-bit, MIC, and support macros used by the rest of the runtime. It also enforces that exactly one supported OS and one supported architecture are recognized.

## Important APIs and Data Structures

- OS macros: `KMP_OS_LINUX`, `KMP_OS_DRAGONFLY`, `KMP_OS_FREEBSD`, `KMP_OS_NETBSD`, `KMP_OS_OPENBSD`, `KMP_OS_DARWIN`, `KMP_OS_WINDOWS`, `KMP_OS_HAIKU`, `KMP_OS_HURD`, `KMP_OS_SOLARIS`, `KMP_OS_WASI`, `KMP_OS_EMSCRIPTEN`, `KMP_OS_AIX`, and aggregate `KMP_OS_UNIX`.
- Architecture macros: `KMP_ARCH_X86`, `KMP_ARCH_X86_64`, `KMP_ARCH_AARCH64`, `KMP_ARCH_AARCH64_32`, `KMP_ARCH_ARM64EC`, PowerPC ABI variants, `KMP_ARCH_PPC`, `KMP_ARCH_MIPS`, `KMP_ARCH_MIPS64`, `KMP_ARCH_RISCV64`, `KMP_ARCH_LOONGARCH64`, `KMP_ARCH_VE`, `KMP_ARCH_S390X`, `KMP_ARCH_SPARC`, and derived `KMP_ARCH_SPARC32`/`KMP_ARCH_SPARC64`.
- ARM generation macros: `KMP_ARCH_ARMV7` down through `KMP_ARCH_ARMV2` are derived from compiler-provided ARM architecture macros, with `KMP_ARCH_ARM` set for recognized ARM generations.
- MIC macros: `KMP_MIC`, `KMP_MIC1`, `KMP_MIC2`, and `KMP_MIC_SUPPORTED` describe Intel Many Integrated Core support.
- Aggregate helpers: `KMP_32_BIT_ARCH` identifies 32-bit target classes, and `KMP_ARCH_PPC64` combines PPC64 ABI variants.

## Control Flow

The header starts by defining every OS macro to `0`, then selectively undefines/redefines exactly one based on target predefines such as `_WIN32`, `__APPLE__`, `__linux__`, `__FreeBSD__`, `__wasi__`, and `_AIX`. It then checks the sum of OS macros and emits `#error Unknown OS` unless exactly one OS is active. Unix-like targets set `KMP_OS_UNIX`.

Architecture detection follows the same pattern. All architecture macros are initialized to `0`, then Windows and Unix branches inspect compiler target predefines to set x86, x86_64, AArch64, ARM, PowerPC ABI, MIPS, RISC-V, LoongArch, VE, S390X, SPARC, or wasm. Derived ARM and SPARC generation macros are then computed. Finally, aggregate architecture checks emit `#error Unknown or unsupported architecture` unless exactly one supported architecture family is active.

## Dependencies

This header has no includes and depends directly on compiler/target predefined macros. It is expected to be included before headers such as `kmp_os.h` that consume `KMP_OS_*`, `KMP_ARCH_*`, `KMP_32_BIT_ARCH`, and MIC support macros.

It assumes build configurations provide the usual target predefines for each platform. For FreeBSD-version-sensitive logic elsewhere, this header only sets `KMP_OS_FREEBSD`; consumers such as `kmp_os.h` may additionally rely on version macros supplied by system headers or the compiler environment.

## Integration Points

`kmp_platform.h` feeds nearly every platform decision in the OpenMP runtime. `kmp_os.h` uses these macros to select typedefs, atomics, barriers, affinity support, page-size helpers, quad support, TSX support, and formatting strings. `kmp_lock.h` uses them to select futex availability, inline TAS fast paths, lock object sizes, and dynamic lock variants.

The file also controls whether a target is considered Unix-like, 32-bit, MIC-capable, or PowerPC64. Those derived decisions affect runtime ABI, scheduling/affinity support, and low-level synchronization behavior.

## Risks

The exact-one checks are useful but brittle for hybrid or emerging targets. Emscripten deliberately sets both Linux and Emscripten macros in this file, yet the OS sum check excludes `KMP_OS_EMSCRIPTEN`; this special case must remain consistent with downstream code that treats Emscripten as Linux-like but distinct.

New architectures or compiler predefines require careful integration. Missing or renamed target macros will stop the build with `Unknown or unsupported architecture`; incorrect detection can be worse by selecting the wrong pointer width, atomic implementation, or ABI path downstream.

Several architecture families have derived or ABI-specific forms, especially ARM, AArch64_32, ARM64EC, PPC64 ELFv1/ELFv2/XCOFF, and SPARC32/SPARC64. A change that makes more than one aggregate architecture expression true will trigger the final error or confuse consumers expecting a single family.

## Test/Build Signals

Build signals are mostly compile-matrix based. The runtime should compile on every supported OS target and representative architecture, verifying that exactly one OS and architecture family are selected. Important cases include Linux, Darwin, Windows, FreeBSD, NetBSD, OpenBSD, DragonFly, Haiku, Hurd, Solaris, WASI, Emscripten, AIX, x86, x86_64, ARM generations, AArch64, ARM64EC, PPC/PPC64 ABI variants, MIPS/MIPS64, RISC-V64, LoongArch64, VE, S390X, SPARC, and wasm32.

Preprocessor-only tests or configuration probes can validate the resulting macro set for each target triple. Downstream build failures in `kmp_os.h` or `kmp_lock.h` are strong signals that platform detection selected an incompatible branch.
