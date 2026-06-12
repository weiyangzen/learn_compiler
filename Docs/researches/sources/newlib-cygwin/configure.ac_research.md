# Research: sources/newlib-cygwin/configure.ac

## Purpose
Top-level Autoconf input for the combined newlib-cygwin/GNU toolchain tree. It generates the root `configure` script that decides which build, host, and target subdirectories are configured, how cross/native/bootstrap builds are parameterized, and which tool and library variables are passed into recursive Makefile rules.

## Important APIs/Data Structures
- Autoconf entry points: `AC_INIT`, `AC_DISABLE_OPTION_CHECKING`, `AC_CANONICAL_SYSTEM`, `AC_ARG_PROGRAM`, `AC_PROG_INSTALL`, `AC_PROG_CC`, `AC_PROG_CXX`, `AC_CONFIG_FILES([Makefile])`, `AC_OUTPUT`.
- Included macro files: `config/acx.m4`, `config/override.m4`, `config/proginstall.m4`, `config/elf.m4`, `config/gcc-plugin.m4`, Libtool macros, and `config/isl.m4`.
- Directory lists: `build_libs`, `build_tools`, `host_libs`, `host_tools`, `target_libraries`, `target_tools`, then normalized into `build_configdirs`, `configdirs`, and `target_configdirs`.
- Exclusion and support lists: `skipdirs`, `noconfigdirs`, `notsupp`, `unsupported_languages`, `enabled_target_libs`, `disabled_target_libs`.
- Build argument variables: `TOPLEVEL_CONFIGURE_ARGUMENTS`, `build_configargs`, `host_configargs`, `target_configargs`, `baseargs`, `tbaseargs`, `extra_host_args`.
- Tool variables: `AR_FOR_BUILD`, `CC_FOR_BUILD`, `AR`, `LD`, `CC_FOR_TARGET`, `CXX_FOR_TARGET`, `AR_FOR_TARGET`, `COMPILER_AS_FOR_TARGET`, `FLAGS_FOR_TARGET`, and plugin options for `ar`/`ranlib`.
- Bootstrap variables: `enable_bootstrap`, `bootstrap_suffix`, `BUILD_CONFIG`, `stage1_languages`, `bootstrap_target_libs`, `stage1_cflags`, `stage1_checking`, `stage2_werror_flag`, `compare_exclusions`.

## Control Flow
The file starts by preserving and quoting the original configure arguments for sub-configures, canonicalizing build/host/target triples, and initializing installation and shell tool probes. It then declares the possible build, host, and target modules and computes initial recursive configure lists.

Target and host policy is built through many `case` blocks. These blocks handle unsupported modules, options such as `--enable-gold`, `--enable-ld`, `--with-system-zlib`, `--with-newlib`, `--enable-libquadmath`, language selections, target-specific library disables, bootstrap mode, LTO, offloading, and platform-specific makefile fragments.

The middle of the file probes compilers and prerequisite libraries. It checks for usable host C/C++ compilers, optional static libstdc++/libgcc flags, GNAT, GMP/MPFR/MPC, isl, LTO support, and GCC language front ends through `gcc/*/config-lang.in`.

After unsupported and absent directories are stripped, it builds recursive configure command lines for build, host, and target modules. It optionally generates serialization dependencies in `serdep.tmp`, computes target flags for newlib, libgloss, Cygwin, MinGW, installed sysroots, and in-tree linker scripts, then substitutes all selected variables into the generated root `Makefile`.

The final `AC_CONFIG_FILES` step filters conditional `@if`/`@unless` blocks out of `Makefile` according to selected modules and bootstrap mode before `AC_OUTPUT` writes the configured file.

## Dependencies
- Requires Autoconf-compatible shell processing plus the included GCC/newlib macro files.
- Uses standard build utilities: `sed`, `awk`, `grep`, `egrep`, `tar`, `install-sh`, `missing`, compilers, linkers, binutils, and optional tools such as `bison`, `flex`, `makeinfo`, `expect`, and `runtest`.
- Depends on source subdirectories having their own `configure` scripts; non-present directories are removed from recursive build lists.
- GCC-related paths add dependencies on `gcc/configure`, `gcc/*/config-lang.in`, `gcc/DEV-PHASE`, `contrib/compare-debug`, and prerequisite libraries such as GMP, MPFR, MPC, and isl.

## Integration Points
- Generates the root `Makefile`, including module-specific recursive configure/build/install/check targets.
- Feeds target library configuration for `newlib`, `libgloss`, `libgcc`, `libstdc++-v3`, `libgomp`, and other runtime libraries.
- Passes `--with-newlib`, `--with-gnu-as`, `--with-gnu-ld`, sysroot flags, debug-prefix-map flags, and target tool paths into nested configure scripts.
- Integrates host tools such as GCC, binutils, GDB, sim, DejaGNU, and `etc` into the combined tree.
- Uses makefile fragments under `config/` to inject host/target-specific make behavior.

## Risks
- Directory list ordering is significant; duplicate or reordered entries can create circular recursive dependencies or configure modules before their prerequisites.
- Cross, Canadian cross, and native builds follow different tool and flag paths, so small substitutions can break only one build class.
- Quoting of configure arguments and make-expanded dollar signs is delicate because values are expanded by Autoconf, make, and the shell.
- Feature gates are interconnected: disabling C++ can remove sanitizer/ITM/VTV/offload libraries; disabling newlib removes libgloss; LTO and gold affect language and plugin requirements.
- Regenerating `configure` with mismatched Autoconf or macro versions can produce broad, hard-to-review diffs.

## Test/Build Signals
- `autoconf` should regenerate `configure` without macro or quoting errors when the expected macro set is available.
- Running the generated top-level `configure` should produce a root `Makefile`, valid `config.log`, and correctly filtered module targets for the selected build/host/target.
- Native GCC-like builds should pass the compiler executable probe and prerequisite GMP/MPFR/MPC checks.
- Cross newlib builds should show `--with-newlib` propagation and `FLAGS_FOR_TARGET` entries for newlib/libgloss include and library search paths.
- Recursive `make configure-*`, `make all`, and relevant `make check` targets are the practical integration signals.
