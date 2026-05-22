# Linux Compiler and Toolchain Source Repository List

Generated from a 3-agent, 3-round review on 2026-05-22.

## Boundary

This list covers source repositories for the Linux compiler/toolchain ecosystem: compilers, assemblers, linkers, debuggers, libc/runtime components, kernel-adjacent compiler/build tooling, eBPF tooling, build systems, and optional broad instrumentation/build acceleration tools.

It does not attempt a full bootstrap closure. Generic dependencies such as GMP, MPFR, zlib, Python, Perl, OpenSSL, ncurses, and documentation tools are tracked as dependencies, not as core compiler/toolchain source.

## Core Compiler / Toolchain Repositories

| Repository | URL | Role |
|---|---|---|
| GCC | https://gcc.gnu.org/git/gcc.git | GNU compiler suite, libgcc, libstdc++, libgomp, libatomic, libquadmath, gcov, LTO, BPF backend. |
| LLVM Project | https://github.com/llvm/llvm-project.git | LLVM, Clang, LLD, LLDB, compiler-rt, sanitizers, libc++, libc++abi, libunwind, Flang, MLIR, Polly, OpenMP, BOLT, LLVM libc. |
| GNU binutils/GDB | https://sourceware.org/git/binutils-gdb.git | GAS, GNU ld, gold, BFD, opcodes, objdump, readelf, ar, nm, strip, GDB, gprof/gprofng. |
| glibc | https://sourceware.org/git/glibc.git | Primary GNU/Linux C library, dynamic loader, ABI/runtime interface. |
| musl | https://git.musl-libc.org/git/musl | Major alternative Linux C library. |
| Rust | https://github.com/rust-lang/rust.git | rustc, standard library, rustdoc, in-tree Rust tooling relevant to Linux builds. |
| Cargo | https://github.com/rust-lang/cargo.git | Rust package/build tool. |
| rustup | https://github.com/rust-lang/rustup.git | Rust toolchain installer/selector. |
| rust-bindgen | https://github.com/rust-lang/rust-bindgen.git | C-to-Rust binding generator used by Rust-for-Linux and userspace FFI workflows. |

## Kernel-Adjacent Compiler and Build Repositories

| Repository | URL | Role |
|---|---|---|
| Linux kernel | https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git | Kbuild, Kconfig, objtool, modpost, perf, headers, scripts, BPF verifier/JITs, in-tree bpftool/libbpf source, Rust integration. |
| bpf-next | https://git.kernel.org/pub/scm/linux/kernel/git/bpf/bpf-next.git | Active BPF/libbpf/bpftool development tree. |
| libbpf | https://github.com/libbpf/libbpf.git | Standalone libbpf mirror/package of kernel `tools/lib/bpf`. |
| bpftool | https://github.com/libbpf/bpftool.git | Standalone bpftool mirror/package of kernel `tools/bpf/bpftool`. |
| dwarves/pahole | https://git.kernel.org/pub/scm/devel/pahole/pahole.git | DWARF/BTF tooling for kernel debug metadata. |
| Device Tree Compiler | https://git.kernel.org/pub/scm/utils/dtc/dtc.git | `dtc` and libfdt for device-tree builds. |
| sparse | https://git.kernel.org/pub/scm/devel/sparse/sparse.git | Kernel-oriented C semantic checker/static analyzer. |
| Coccinelle | https://github.com/coccinelle/coccinelle.git | Semantic patching and source transformation used in kernel workflows. |
| BCC | https://github.com/iovisor/bcc.git | LLVM-backed BPF Compiler Collection and tracing tools. |
| bpftrace | https://github.com/bpftrace/bpftrace.git | High-level LLVM-backed eBPF tracing language. |
| elfutils | https://sourceware.org/git/elfutils.git | ELF/DWARF libraries, utilities, debuginfod. |
| libabigail | git://sourceware.org/git/libabigail.git | ABI analysis and comparison for ELF/DWARF artifacts. |

## Build Systems and Generators

| Repository | URL | Role |
|---|---|---|
| GNU make | https://git.savannah.gnu.org/git/make.git | Make build executor; central to Kbuild and GNU projects. |
| CMake | https://gitlab.kitware.com/cmake/cmake.git | Cross-platform build generator. |
| Ninja | https://github.com/ninja-build/ninja.git | Fast low-level build executor. |
| Meson | https://github.com/mesonbuild/meson.git | Modern build system. |
| Autoconf | https://git.savannah.gnu.org/git/autoconf.git | `configure` script generator. |
| Automake | https://git.savannah.gnu.org/git/automake.git | Autotools Makefile generator. |
| Libtool | https://git.savannah.gnu.org/git/libtool.git | Portable library build/link helper. |
| GNU m4 | https://git.savannah.gnu.org/git/m4.git | Macro processor used by Autotools. |
| Bison | https://git.savannah.gnu.org/git/bison.git | Parser generator. |
| Flex | https://github.com/westes/flex.git | Lexer generator. |
| gperf | https://git.savannah.gnu.org/git/gperf.git | Perfect hash generator. |
| pkg-config | https://gitlab.freedesktop.org/pkg-config/pkg-config.git | Package metadata resolver. |
| pkgconf | https://github.com/pkgconf/pkgconf.git | pkg-config-compatible resolver. |

## Optional Broad Ecosystem

These are real Linux developer/toolchain-adjacent repositories, but not the core compiler/toolchain boundary.

| Repository | URL | Role |
|---|---|---|
| uClibc-ng | https://git.uclibc-ng.org/git/uclibc-ng.git | Embedded Linux C library. |
| newlib-cygwin | https://sourceware.org/git/newlib-cygwin.git | Bare-metal/Cygwin/cross-toolchain C library; mostly outside Linux userspace libc core. |
| NASM | https://github.com/netwide-assembler/nasm.git | x86 assembler. |
| YASM | https://github.com/yasm/yasm.git | x86 assembler. |
| mold | https://github.com/rui314/mold.git | Modern high-speed ELF linker. |
| Valgrind | https://sourceware.org/git/valgrind.git | Dynamic binary instrumentation and profiling. |
| GNU libunwind | git://git.sv.gnu.org/libunwind.git | Standalone stack unwinding library. |
| SystemTap | https://sourceware.org/git/systemtap.git | Linux tracing/instrumentation. |
| LTTng tools | https://git.lttng.org/lttng-tools.git | LTTng tracing control tools. |
| LTTng UST | https://git.lttng.org/lttng-ust.git | Userspace tracing library. |
| LTTng modules | https://git.lttng.org/lttng-modules.git | Kernel tracing modules. |
| Babeltrace | https://git.efficios.com/babeltrace.git | Trace format conversion/readers. |
| Perfetto | https://github.com/google/perfetto.git | Tracing/profiling platform. |
| Sysprof | https://gitlab.gnome.org/GNOME/sysprof.git | Linux profiler. |
| ccache | https://github.com/ccache/ccache.git | Compiler cache. |
| distcc | https://github.com/distcc/distcc.git | Distributed compilation. |
| icecream | https://github.com/icecc/icecream.git | Distributed compile scheduler. |
| rustfmt | https://github.com/rust-lang/rustfmt.git | Rust formatter source tracking when separate audit is needed. |
| clippy | https://github.com/rust-lang/rust-clippy.git | Rust linter source tracking when separate audit is needed. |
| rustc_codegen_gcc | https://github.com/rust-lang/rustc_codegen_gcc.git | GCC backend for Rust; forward-looking/kernel-relevant candidate. |
| QEMU | https://gitlab.com/qemu-project/qemu.git | Cross-toolchain validation/emulation; not core compiler source. |

## Excluded Bootstrap / Runtime Dependencies

These are important for building some toolchain components, but are not counted as core compiler/toolchain repositories in this boundary.

| Dependency | URL | Reason |
|---|---|---|
| GMP | https://gmplib.org/repo/gmp/ | GCC arithmetic prerequisite. |
| MPFR | https://gitlab.inria.fr/mpfr/mpfr.git | GCC floating-point prerequisite. |
| MPC | https://www.multiprecision.org/mpc/ | GCC complex arithmetic prerequisite. |
| ISL | https://repo.or.cz/isl.git | GCC Graphite/polyhedral prerequisite. |
| zstd | https://github.com/facebook/zstd.git | Compression dependency. |
| zlib, xz, lz4, ncurses, readline, expat, Python, Perl, Texinfo, Sphinx, OpenSSL, libffi, libxml2, Git | Various upstreams | Generic bootstrap/runtime/documentation dependencies. |

## Practical Study Order

1. GCC, LLVM, binutils/GDB, glibc, musl.
2. Linux kernel build and BPF-adjacent tooling.
3. Rust-for-Linux source path: Rust, Cargo, bindgen.
4. Build systems: Make, CMake, Ninja, Meson, Autotools.
5. Optional profiling, tracing, distributed-build, and alternative linker/assembler ecosystem.
