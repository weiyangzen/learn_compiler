# Research: sources/valgrind/configure.ac

## Purpose

`configure.ac` is Valgrind's Autoconf entry point. It turns host, compiler, SDK, libc, and optional feature probes into `config.h`, generated makefiles, generated scripts, substitution variables, and Automake conditionals. The file is especially important for multi-architecture builds: it decides primary and secondary Valgrind platforms, load addresses, OS families, platform variants, suppression files, compiler flags, and which tests or helper libraries can be built.

## Important APIs/Data Structures

- Autoconf/Automake macros are the main API surface: `AC_INIT`, `AC_CONFIG_HEADERS`, `AC_PROG_CC`, `AC_CANONICAL_HOST`, `AC_SUBST`, `AC_DEFINE`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, and `AC_OUTPUT`.
- Version macros `v_major_ver`, `v_minor_ver`, `v_micro_ver`, `v_suffix_ver`, `v_rel_date`, and `v_version` define the package version and feed `VG_VER_MAJOR`, `VG_VER_MINOR`, and documentation entities.
- Build identity variables use a `VGCONF_` namespace: `VGCONF_OS`, `VGCONF_ARCH_PRI`, `VGCONF_ARCH_SEC`, `VGCONF_PLATFORM_PRI_CAPS`, `VGCONF_PLATFORM_SEC_CAPS`, and `VGCONF_PLATVARIANT`.
- Darwin-specific constants are generated through `AC_ADD_DARWIN_VERS`, `DARWIN_VERS`, `DARWIN_10_8` through newer version constants, and SDK version defines such as `SDK_10_14_6`, `SDK_15_0`, and `SDK_26_0`.
- Load address substitutions `VALT_LOAD_ADDRESS_PRI` and `VALT_LOAD_ADDRESS_SEC` are derived from normal versus inner-Valgrind platform addresses.
- Feature conditionals drive downstream makefiles: examples include `VGCONF_OS_IS_DARWIN`, `VGCONF_HAVE_PLATFORM_SEC`, `HAVE_PTHREAD_BARRIER`, `BUILD_AVX_TESTS`, `BUILD_MPIWRAP_PRI`, `HAVE_OPENSSL`, and many OS-specific Solaris/FreeBSD probes.

## Control Flow

The script starts with package/version setup, tool discovery, C11 compiler enforcement, archiver/ranlib discovery, Perl/GDB discovery, assembler setup, `diff -u` detection, and compiler family/version validation.

It then canonicalizes the host and handles Darwin SDK discovery early. On Darwin, `--with-darwin-platform`, `--with-darwin-version`, `--with-xcode-path`, `DEVELOPER_DIR`, and `xcrun` are used to resolve SDK include/lib directories and target platform naming.

The core platform flow is a sequence of case analyses. `host_cpu` maps to `ARCH_MAX`; `host_os` maps to `VGCONF_OS` and OS-specific defaults; the CPU/OS combination maps to primary/secondary architectures, platform conditionals, and Valgrind load addresses. Darwin is treated specially: `x86-darwin` and `amd64-darwin` are normalized toward amd64-capable builds unless `--enable-only32bit` or `--enable-only64bit` is requested.

After the platform matrix, the file selects normal or inner Valgrind load addresses, handles `--enable-ubsan`, `--with-tmpdir`, and GDB script installation, detects libc family, appends suppression files, and sets platform variants such as Android.

The remainder is a long feature-probe phase. It checks headers, libc functions, pthread details, compiler and linker flags, assembler instruction support, C++ features, TLS, MPI, static libc, Boost, OpenMP, libaio, OpenSSL, atomic builtins, Linux/FreeBSD/Solaris syscall surfaces, and test-enabling instruction support. Finally it lists all generated makefiles and scripts in `AC_CONFIG_FILES`, runs `AC_OUTPUT`, and prints a build summary.

## Dependencies

- Requires Autoconf 2.69-era behavior and Automake support.
- Depends on shell utilities and build tools such as `sed`, `diff`, `perl`, `gdb`/`ggdb`, compiler drivers, archivers, and assemblers.
- Darwin paths depend on `xcrun`, Xcode SDK layout, optional `DEVELOPER_DIR`, Mach SDK include directories, and Darwin kernel/SDK version strings.
- Many probes depend on platform headers and libraries: glibc/musl/Bionic/Darwin/FreeBSD/Solaris libc headers, pthreads, `rt`, `dl`, OpenSSL, MPI, Boost, OpenMP, libaio, Linux `auxv`, and architecture-specific assembler support.
- Outputs are consumed by `config.h`, all generated `Makefile`s, coregrind link scripts, test filters, and scripts such as `coregrind/vgstack`.

## Integration Points

- `coregrind/Makefile` receives substitutions and conditionals used by `sources/valgrind/coregrind/Makefile.am`, including `VGCONF_OS_IS_DARWIN`, `VGCONF_PLATFORM_*`, `SDK_INC_DIR`, `VALT_LOAD_ADDRESS_*`, LTO variables, warning flags, and preload flags.
- Darwin-specific settings integrate with `launcher-darwin.c` through `VG_PLATFORM`, `VG_LIBDIR`, and installed `vgpreload_core-<arch>-darwin.so` naming.
- Darwin load-address and version settings integrate with `coregrind/link_tool_exe_darwin` and the Darwin Mach-O fixup helper built from `fixup_macho_loadcmds.c`.
- Suppression file selection feeds installed/default runtime suppressions for Memcheck, Helgrind, DRD, Darwin, FreeBSD, Solaris, glibc, musl, and Bionic.
- Test makefiles use Automake conditionals generated here to include or skip ISA, C++, MPI, OpenMP, and platform-specific tests.

## Risks

- Darwin support is tightly coupled to SDK and kernel version mapping. The file defines modern SDK constants, but the kernel-version acceptance case shown here accepts only Darwin 12.x through 22.x before erroring, so newer targets can require careful updates in more than one place.
- Cross-compiling without `--with-darwin-version` produces a warning and may choose incorrect Darwin behavior.
- Multi-arch state is duplicated across CPU/OS cases, Automake conditionals, and load-address variables; inconsistent edits can produce a build that configures but links or runs the wrong platform.
- Many feature probes temporarily mutate `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `LIBS`, or `CC`; missing restoration would leak flags into unrelated checks.
- Several checks execute test programs, so cross-compilation paths either assume defaults or disable capabilities.
- The final `AC_CONFIG_FILES` list is broad; omitted or stale generated files can break builds far from the configure logic that caused the issue.

## Test/Build Signals

- A successful `./configure` should end with the summary showing version, maximum build arch, primary/secondary build arch, build OS, LTO status, platform targets, platform variant, and default suppression files.
- Darwin-specific configure logs should report SDK path, Darwin platform, kernel version mapping, minimum OS version flags, and SDK version.
- Build signals include generated `config.h`, `coregrind/Makefile`, `coregrind/link_tool_exe_darwin`, and executable filter scripts with `chmod +x`.
- For coregrind integration, inspect whether `VGCONF_OS_IS_DARWIN`, `VGCONF_HAVE_PLATFORM_SEC`, `SDK_INC_DIR`, `CLANG_OS_MIN_VERS_ARG`, `LD_OS_MIN_VERS_ARG`, `VALT_LOAD_ADDRESS_PRI`, and `VALT_LOAD_ADDRESS_SEC` are set as expected.
- Regression test availability is visible through generated Automake conditionals such as `BUILD_AVX_TESTS`, `BUILD_MPIWRAP_PRI`, `HAVE_CXX17`, and platform-specific syscall conditionals.
