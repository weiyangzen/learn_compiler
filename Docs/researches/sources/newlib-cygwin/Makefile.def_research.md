# Research: sources/newlib-cygwin/Makefile.def

## Purpose

`Makefile.def` is an AutoGen definition file for generating the top-level `Makefile.in` from `Makefile.tpl`. It describes which build, host, and target modules exist in the combined source tree; which recursive make targets are generated uniformly; which variables are passed down into subdirectories; inter-module ordering constraints; language-to-test mappings; and bootstrap stages. For newlib-cygwin, the key target modules include `newlib`, `winsup`, and `libgloss`, but the file preserves the broader combined-tree build model shared with GCC, Binutils, GDB, and related runtime libraries.

## Important APIs and Data Structures

- `build_modules` entries define tools built for the build machine, such as `libiberty`, `bison`, `flex`, `m4`, `texinfo`, `fixincludes`, and `libcpp`.
- `host_modules` entries define packages built for the host machine. Examples include `bfd`, `opcodes`, `binutils`, `gas`, `gcc`, `gdb`, `ld`, `libcpp`, `libiberty`, `lto-plugin`, `libcc1`, and many helper libraries.
- `target_modules` entries define packages built for the target runtime environment, including `newlib`, `winsup`, `libgloss`, `libgcc`, `libstdc++-v3`, sanitizer/runtime libraries, `zlib`, `libffi`, and language runtimes.
- Module attributes act as structured metadata consumed by AutoGen templates: `bootstrap`, `lib_path`, `raw_cxx`, `no_install`, `no_check`, `no_check_cross`, `missing`, `module_srcdir`, `extra_configure_flags`, `extra_make_flags`, `host`, and `target`.
- `recursive_targets` defines common recursive targets such as `info`, `dvi`, `pdf`, `html`, `TAGS`, documentation install targets, `installcheck`, and cleaning targets. Some targets declare dependencies like `configure`, `info`, `pdf`, or `html`.
- `flags_to_pass` defines make/configure variables propagated into module builds. These cover install directories, build tools, host compiler flags, target tools, target flags, and miscellaneous controls such as `BUILD_CONFIG`, `LANGUAGES`, and `LEAN`.
- `dependencies` entries declare ordering constraints between generated top-level targets. The `hard=true` marker is used where the dependency is required rather than merely ordered.
- `lang_env_dependencies` entries describe default target runtime dependencies, with modifiers such as `cxx`, `no_c`, and `no_gcc`.
- `languages` entries map front-end languages to GCC check targets and library check targets.
- `bootstrap_stage` entries define staged bootstrap IDs, previous stages, comparison targets, bootstrap targets, cleanstrap targets, profile/autoprofile stages, and profile data.

## Control Flow

The file starts by binding AutoGen to `Makefile.tpl`, then enumerates modules grouped by build, host, and target role. AutoGen uses these declarations to generate top-level configure, build, install, check, documentation, and clean rules for each module where those targets are available. The `missing` attribute suppresses generation or invocation of recursive targets that a module does not provide.

After module enumeration, `recursive_targets` defines common recursive operations and uniform dependencies. Documentation targets require `configure`; install documentation targets also require the corresponding generated documentation; cleaning targets have no explicit configure dependency.

The `flags_to_pass` section establishes the variables that top-level make invocations forward to sub-makes. This keeps install layout, compiler selection, target tools, build tools, and language/runtime options consistent across modules.

The dependency section then orders the generated targets. Build tools are ordered first, followed by host-module dependencies for GCC, GDB, Binutils, and other tools. Target-module dependencies establish language runtime ordering and target library sequencing. Near the end, language mappings drive check target aggregation, and bootstrap-stage definitions describe multi-stage compiler bootstrap flows.

## Dependencies

- Build-tool dependencies include relationships such as build `flex` depending on build `bison`, `m4`, and `texinfo`, and build `fixincludes` and `libcpp` depending on build `libiberty`.
- GCC host dependencies tie configure/build targets to `intl`, `gmp`, `mpfr`, `mpc`, `isl`, linker plugins, Binutils tools, `libelf`, `libiconv`, `zlib`, `libbacktrace`, `libcpp`, `libdecnumber`, `fixincludes`, and build tools.
- GDB host dependencies require `intl`, `sim`, `bfd`, `libiconv`, `libiberty`, `opcodes`, `readline`, build `bison`, and `libtermcap`.
- Binutils-related dependencies order `bfd`, `opcodes`, `binutils`, `gas`, `gprof`, `ld`, and `gold`. Comments document important ordering constraints, such as building `gas` before several tools to avoid a race in a combined-tree bootstrap and installing `opcodes` before `binutils`.
- Target language/runtime dependencies include `libstdc++-v3`, `libgo`, `libjava`, `libobjc`, `libsanitizer`, `libvtv`, `libcilkrts`, `liboffloadmic`, `libgfortran`, `libquadmath`, and `libgcc`.
- Newlib-cygwin-specific target integration appears through `target_modules = { module= newlib; }`, `target_modules = { module= winsup; }`, `target_modules = { module= libgloss; no_check=true; }`, default language-environment dependencies for `newlib`, `libgloss`, and `winsup`, `all-target-libgloss` depending on `all-target-newlib`, `all-target-winsup` depending on `all-target-libtermcap`, and `configure-target-newlib` depending on `all-binutils` and `all-ld`.

## Integration Points

- The file is consumed by `autogen Makefile.def` with `Makefile.tpl` to generate the top-level `Makefile.in`; manual changes here affect generated make rules rather than direct build commands.
- It integrates Newlib and Winsup into the same top-level orchestration used for GCC, Binutils, GDB, and target runtime libraries. That matters for combined-tree builds where target libraries depend on host tools and target toolchain components.
- The `flags_to_pass` contract connects top-level configure/make invocations with module-level makefiles. Changes here can alter how install directories, compiler variables, and target tools propagate into `newlib`, `winsup`, and other subdirectories.
- The dependency graph integrates target Newlib configuration with host Binutils and `ld`, ensuring target C library configuration runs only after required toolchain pieces are available.
- The `languages` section integrates library check targets into language-specific GCC test workflows, while target module definitions expose target libraries to generic generated all/check/install targets.
- Bootstrap stage definitions integrate this build tree with GCC bootstrap flows, including ordinary, profile-guided, and autoprofiled bootstrap variants.

## Risks

- This file is declarative input to code generation. Incorrect syntax or unsupported attributes can break `autogen Makefile.def` or produce invalid `Makefile.in`.
- Dependency changes can introduce parallel build races. Existing comments indicate that ordering around `gas`, Binutils, and install targets has been adjusted to avoid known races and runtime linker/library mismatches.
- Module metadata has broad blast radius. For example, changing `no_install`, `no_check`, `missing`, `bootstrap`, or `lib_path` can silently remove targets, include unwanted install artifacts, or break bootstrap comparisons.
- The file encodes behavior for many projects beyond Newlib and Cygwin. A change made for `newlib` or `winsup` can affect GCC, GDB, Binutils, or other target libraries if it touches shared flags, recursive targets, or default language-environment dependencies.
- Some entries intentionally work around external module quirks, such as GMP configure behavior with `LEX="touch lex.yy.c"`, forced `NO_ASM`, disabled shared builds, and libiconv install suppression. Simplifying these fields risks reintroducing historical build failures.
- Generated build systems are sensitive to variable propagation. Removing or renaming a `flags_to_pass` entry can break cross builds only in specific host/target configurations.

## Test and Build Signals

- The first validation signal after editing is successful regeneration of `Makefile.in` with `autogen Makefile.def`.
- A top-level configure should still generate module configure targets for `newlib`, `winsup`, `libgloss`, host tools, and target runtime libraries according to the selected source tree and configure options.
- Parallel top-level `make` is an important signal because many dependencies exist specifically to prevent races in combined-tree builds.
- Newlib-cygwin-specific build signals include successful `configure-target-newlib`, `all-target-newlib`, `all-target-winsup`, and installation of target Newlib/Winsup artifacts in the configured build.
- Documentation and recursive target signals include `info`, `pdf`, `html`, `install-info`, `install-pdf`, `install-html`, and cleaning targets for modules that are not marked as missing those operations.
- Bootstrap-related signals include successful GCC bootstrap stages and compare targets when this file is used in a combined tree that includes GCC.
