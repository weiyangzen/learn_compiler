# Research: sources/newlib-cygwin/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c98cca86e7a5_0001: lines 1-8976
- chunk_a1bde3d6aa14_0002: lines 8977-16382

## Synthesized Findings

### chunk_c98cca86e7a5_0001 lines 1-8976

# Chunk Research: chunk_c98cca86e7a5_0001

Source path: `sources/newlib-cygwin/configure`  
Line range: 1-8976

## Scope And Role

This chunk is the first 8976 lines of a generated GNU Autoconf 2.69 top-level `configure` shell script for the newlib-cygwin combined source tree. It covers the portable shell bootstrap, option parsing, source-tree discovery, `config.log` setup, canonical build/host/target selection, initial module-list pruning, compiler and dependency probes, language selection, recursive configure argument construction, target flag construction, and the start of repeated host tool discovery.

The chunk does not reach `config.status` generation or final output emission. It is therefore mostly about deciding what can be configured and preparing state consumed by later chunks.

## Visible APIs And Entry Points

- Command-line interface: standard Autoconf options such as `--help`, `--help=recursive`, `--version`, `--prefix`, `--exec-prefix`, `--srcdir`, `--build`, `--host`, `--target`, `--cache-file`, `--no-create`, `--no-recursion`, plus package-specific `--enable-*` and `--with-*` switches listed in `ac_user_opts`.
- Environment override interface: precious variables include `CC`, `CFLAGS`, `LDFLAGS`, `LIBS`, `CPPFLAGS`, `CXX`, `CXXFLAGS`, build/host/target tool variables such as `AR`, `AS`, `LD`, `NM`, `RANLIB`, and target tool variables such as `CC_FOR_TARGET`, `AR_FOR_TARGET`, `LD_FOR_TARGET`.
- Internal shell helper functions:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
  - Compile/link test helpers `ac_fn_c_try_compile`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, and `ac_fn_c_try_link`.
- Generated output variables advertised through `ac_subst_vars` include directory substitutions, build/host/target canonical triples, module lists (`build_configdirs`, `configdirs`, `target_configdirs`), recursive configure arguments, compiler/tool selections, dependency flags, bootstrap flags, and target flags.
- Generated file substitutions visible in this chunk include `serialization_dependencies`, `host_makefile_frag`, `target_makefile_frag`, `alphaieee_frag`, and `ospace_frag`.

## Control Flow

1. Lines 1-559 perform M4sh initialization. The script normalizes shell behavior, selects a portable `echo` implementation, sets `PATH_SEPARATOR`, finds its own path, sanitizes interfering environment variables, may re-exec under `CONFIG_SHELL`, defines portable shell functions, determines `as_me`, and initializes host information.
2. Lines 560-1432 initialize Autoconf state and parse all command-line options. Directory options are validated as absolute paths unless intentionally left as `NONE`. Unrecognized options are accumulated and warned or rejected depending on `enable_option_checking`.
3. Lines 1433-1757 implement help and version behavior. Long help prints generic Autoconf options plus package-specific feature/package options; recursive help descends into subdirectories that contain `configure.gnu` or `configure`.
4. Lines 1758-2270 define C/C++ compile/link helper functions, create `config.log`, install traps to write cache/output/confdefs diagnostics, initialize `confdefs.h`, load site files and cache files, and validate that precious cached environment variables have not changed incompatibly.
5. Lines 2271-2749 begin the main body. The script records top-level configure arguments, finds auxiliary scripts such as `install-sh`, validates `config.sub`, canonicalizes build/host/target with `config.guess` and `config.sub`, chooses program transform defaults, locates install/ln/sed/awk tools, and normalizes `srcdir`.
6. Lines 2757-4035 define top-level build, host, and target module inventories, then prune them based on build/host/target triples and options such as `--with-system-zlib`, `--with-newlib`, `--enable-gold`, `--enable-ld`, `--enable-libquadmath`, `--enable-libstdcxx`, `--enable-liboffloadmic`, and target support scripts.
7. Lines 4036-4125 choose host Makefile fragments and build-side tools. Cygwin gets a CRLF-sensitive `cat` sanity check; build tools default either to native make variables or concrete tool names depending on whether `build != host`.
8. Lines 4126-5549 locate and validate `CC`, `CXX`, GNAT tools, compiler executable/object suffixes, cross-compiling status, GNU compiler status, debug flag support, C89 mode, `LD`, static libstdc++/libgcc support, Ada capability, object comparison command, bootstrap eligibility, and libtool object directory.
9. Lines 5562-6280 check GCC mathematical and optimizer dependencies. GMP/MPFR/MPC include and library paths can come from explicit `--with-*` options or in-tree directories; external headers and libraries are compiled/linked for minimum versions. ISL setup supports explicit paths, in-tree `isl`, optional version checks, and disables GRAPHITE/`isl` when unusable.
10. Lines 6195-6575 handle LTO and language selection. LTO defaults depend on target object format; `lto-plugin` may be added. GCC languages are read from `gcc/*/config-lang.in`, language requirements can auto-enable other languages, Ada requires GNAT, unsupported languages are filtered, and language-specific target libraries/directories are enabled or added to `noconfigdirs`.
11. Lines 6570-6730 apply generic `--disable-<component>`, Boehm GC, C++-dependent runtime pruning, removal of `skipdirs` and `noconfigdirs` from all module lists, source-tree existence filtering, linker-plugin special handling, and extra configure flags for shared libiberty/zlib cases.
12. Lines 6731-7795 report unsupported but present subdirectories, compute tool prefixes and target search paths, handle `--with-build-sysroot`, debug prefix maps, target flags, copied headers/libs for cross builds, GNU as/ld/zlib/newlib defaults, tool directory and Makefile fragment paths, bootstrap build config, vtable verification, bootstrap target libraries, GDB Tk dependencies, generated sed deletion snippets for Makefile conditionals, serialization dependencies, and recursive `build_configargs`, `host_configargs`, and `target_configargs`.
13. Lines 7810-8976 find build tools (`YACC`, `BISON`, `M4`, `LEX`, `FLEX`, `MAKEINFO`, `EXPECT`, `RUNTEST`) and begin the repeated host tool discovery pattern for `AR`, `AS`, `DLLTOOL`, `LD`, `LIPO`, and `NM`. The `NM` lookup is incomplete at the end of this chunk.

## State And Data

- Canonical platform state: `build`, `host`, `target`, their `{cpu,vendor,os}` parts, and noncanonical aliases are central to almost every decision after line 2315.
- Module state:
  - Initial inventories: `build_libs`, `build_tools`, `host_libs`, `host_tools`, `target_libraries`, `target_tools`.
  - Active lists: `build_configdirs`, `configdirs`, `target_configdirs`.
  - Pruning lists: `skipdirs`, `noconfigdirs`, `notsupp`, `unsupported_languages`.
- Bootstrap/language state: `enable_bootstrap`, `stage1_languages`, `bootstrap_target_libs`, `enable_languages`, `potential_languages`, `missing_languages`, `have_gnat`, `BUILD_CONFIG`, `bootstrap_suffix`.
- Dependency state: `gmplibs`, `gmpinc`, `have_gmp`, `isllibs`, `islinc`, `islver`, `gcc_cv_isl`, and extra configure flag variables for GMP/MPFR/MPC/ISL propagation.
- Tool state: `INSTALL`, `LN`, `LN_S`, `SED`, `AWK`, compiler variables, build tools, host tools, `ncn_tool_prefix`, `ncn_target_tool_prefix`, `gcc_cv_tool_dirs`.
- Recursive configuration state: `TOPLEVEL_CONFIGURE_ARGUMENTS`, `ac_configure_args`, `baseargs`, `tbaseargs`, `build_configargs`, `host_configargs`, `target_configargs`, `cache_file_option`, `serialization_dependencies`, `extrasub_build`, `extrasub_host`, `extrasub_target`.
- Target flag state: `FLAGS_FOR_TARGET`, `SYSROOT_CFLAGS_FOR_TARGET`, `DEBUG_PREFIX_CFLAGS_FOR_TARGET`, `CFLAGS_FOR_TARGET`, `CXXFLAGS_FOR_TARGET`, and fragment variables such as `host_makefile_frag`, `target_makefile_frag`, `alphaieee_frag`, `ospace_frag`.
- Files created or modified during execution include `config.log`, `confdefs.h`, `conftest*`, `serdep.tmp`, possible `.gdbinit`, `cygwin-cat-check`, copied header/library directories with `COPIED` sentinels, and temporary sed/config files.

## Dependencies

- Generated-script runtime depends on a Bourne-compatible shell plus standard POSIX-ish tools: `sed`, `expr`, `grep`, `sort`, `dirname`, `basename`, `mkdir`, `rm`, `mv`, `cat`, `diff`, `cmp`, `tail`, `tar`, and `uname`-style platform commands.
- Source-tree dependencies include `move-if-change`, auxiliary scripts `install-sh`/`install.sh`/`shtool`, `config.guess`, `config.sub`, optional `config/` Makefile fragments, `gcc/BASE-VER`, `gcc/*/config-lang.in`, component `configure` scripts, and target support snippets such as `libatomic/configure.tgt`.
- Compiler probes depend on working C and C++ compilers and optionally GNAT (`gnatbind`, `gnatmake`) for Ada.
- Library probes depend on GMP, MPFR, MPC, and optionally ISL either installed externally or present in-tree.
- Target- and host-specific behavior depends heavily on canonical triplet pattern matching, especially for Cygwin, MinGW, Darwin, Linux/GNU, AIX, HP-UX, embedded ELF targets, and newlib/libgloss combinations.

## Risks And Edge Cases

- This is generated Autoconf shell code; manual edits are brittle and should normally be made in the originating `configure.ac`/M4 sources, not in this file.
- Path handling rejects `srcdir` values with spaces and expects many unquoted test paths, so unusual source/build paths can fail.
- Reusing a cache with changed precious variables is treated as an error; stale `config.cache` can block configuration even when current environment values are valid.
- Module pruning is order-sensitive. `skipdirs`, `noconfigdirs`, language dependencies, target OS rules, and source-existence filtering all mutate the same lists.
- Several checks source component scripts (`configure.tgt`, `config-lang.in`) into the current shell. Those scripts can set variables that affect later global state.
- Cross builds and Canadian crosses are particularly sensitive: target library arguments intentionally drop some host dependency paths, `--with-headers`/`--with-libs` are rejected for native builds, and `FLAGS_FOR_TARGET` changes depending on build/host/target relationships.
- Newlib/libgloss handling has special cases for Cygwin, Linux native, and missing `winsup/cygwin`; a missing or present subdirectory can flip whether `target-newlib` is skipped.
- The Cygwin `cat` check fails hard if text-mode mounts cause carriage-return behavior inconsistent with configure expectations.
- Library version checks for in-tree GMP/MPFR/MPC/ISL are partly skipped because the libraries may not be built yet; this assumes bundled versions are suitable.
- The chunk ends mid-pattern during `NM` discovery, so any analysis of final host tool selection is incomplete without the next chunk.

## Unresolved Cross-Chunk References

- The rest of the `NM` lookup and subsequent host tool discovery for tools after `NM` continue after line 8976.
- Final substitutions, generated `Makefile` handling, `config.status` creation, recursive configure invocation mechanics, and cleanup after configuration are outside this chunk.
- The source M4 origins for this generated script are not visible here; changes should be traced to files such as top-level `configure.ac`, `config/*.m4`, or imported Autoconf macros in other chunks/files.
- The actual values produced by `extrasub_*`, `*_configargs`, and all substituted variables are consumed later when output files are generated.
- Component-specific behavior from sourced `gcc/*/config-lang.in` and `*/configure.tgt` files is only visible by reference in this chunk; their contents require separate file reports.


### chunk_a1bde3d6aa14_0002 lines 8977-16382

# Chunk Research: chunk_a1bde3d6aa14_0002

Source: `sources/newlib-cygwin/configure`  
Line range: 8977-16382

## Scope

This chunk is generated GNU Autoconf shell code from the top-level newlib-cygwin `configure` script. It completes host/build tool discovery, detects optional LTO plugin support for archive tools, resolves target compilers and target binutils-style tools, rewrites those target tool variables to prefer in-tree just-built tools when available, configures bootstrap and maintainer-mode policy, writes the cache, and emits/runs `config.status` to instantiate `Makefile`.

## APIs and Generated Interfaces

- Host tool variables resolved or defaulted in this chunk include `NM`, `RANLIB`, `STRIP`, `WINDRES`, `WINDMC`, `OBJCOPY`, `OBJDUMP`, and `READELF`.
- Archive/LTO integration variables are produced as `PLUGIN_OPTION`, `AR_PLUGIN_OPTION`, and `RANLIB_PLUGIN_OPTION`.
- `--with-build-time-tools=PATH` is parsed and accepted only when `PATH` is absolute.
- Target compiler variables resolved include `CC_FOR_TARGET`, `CXX_FOR_TARGET`, `GCC_FOR_TARGET`, `GCJ_FOR_TARGET`, `GFORTRAN_FOR_TARGET`, and `GOC_FOR_TARGET`; `RAW_CXX_FOR_TARGET` preserves the pre-rewrite target C++ command for libstdc++ use.
- Target binutils-style variables resolved include `AR_FOR_TARGET`, `AS_FOR_TARGET`, `DLLTOOL_FOR_TARGET`, `LD_FOR_TARGET`, `LIPO_FOR_TARGET`, `NM_FOR_TARGET`, `OBJCOPY_FOR_TARGET`, `OBJDUMP_FOR_TARGET`, `RANLIB_FOR_TARGET`, `READELF_FOR_TARGET`, `STRIP_FOR_TARGET`, `WINDRES_FOR_TARGET`, and `WINDMC_FOR_TARGET`.
- Compiler-side target helper variables are set as `COMPILER_AS_FOR_TARGET`, `COMPILER_LD_FOR_TARGET`, and `COMPILER_NM_FOR_TARGET`.
- Bootstrap/configure policy variables set here include `USE_MAINTAINER_MODE`, `MAINTAINER_MODE_TRUE`, `MAINTAINER_MODE_FALSE`, `MAINT`, `stage1_cflags`, `stage1_checking`, `stage2_werror_flag`, `host_shared`, and `compare_exclusions`.
- `CONFIG_STATUS` defaults to `./config.status`; the chunk writes a complete generated config.status shell script that supports `--help`, `--version`, `--config`, `--quiet`, `--debug`, `--recheck`, and `--file=FILE[:TEMPLATE]`.

## Control Flow

The opening block continues host-tool lookup from the previous chunk. Each host tool follows the same Autoconf pattern: honor an explicit environment variable, reuse an existing `ac_cv_prog_*` cache value, search `$PATH` for a prefixed tool when `ncn_tool_prefix` is available, fall back to an unprefixed tool when `build = host`, and finally assign either a guessed program name or `true` for optional tools such as `RANLIB` and `STRIP`.

The LTO plugin probe checks candidate plugin names with `${CC} ${CFLAGS} --print-prog-name` and `--print-file-name`. If a plugin path is found, the script validates that `ar` can run with `--plugin <path>` by creating `conftest.a`; unsupported plugin flags are dropped. It separately enables `AR_PLUGIN_OPTION` and `RANLIB_PLUGIN_OPTION` only if each tool's `--help` output advertises `--plugin`.

Target compiler lookup uses layered fallback order: cached/user-provided command, `with_build_time_tools`, `${ncn_target_tool_prefix}<tool>` from `$PATH`, unprefixed lookup when `build = target`, and finally a synthesized prefixed or unprefixed default. `GCC_FOR_TARGET` then gets a functional preprocessor test using a temporary `conftest.c`; if it cannot preprocess as GCC, the command is reset to `${ncn_target_tool_prefix}gcc` and `have_gcc_for_target=no`.

Target binutils-style tools first try absolute tools from `with_build_time_tools`, then ask `GCC_FOR_TARGET --print-prog-name=<tool>` in cross-build cases when a usable GCC-for-target exists, then search `gcc_cv_tool_dirs`, and finally use the generic target-tool lookup pattern. This repeated block covers `ar`, `as`, `dlltool`, `ld`, `lipo`, `nm`, `objcopy`, `objdump`, `ranlib`, `readelf`, `strip`, `windres`, and `windmc`.

After discovery, the script rewrites target tool variables according to where tools should come from. In Canadian cross mode (`build != host`), it keeps pre-installed results. Otherwise it prefers in-tree paths when relevant directories are present in `configdirs`: `binutils` for most binutils tools, `gas` for `as`, `ld` for `ld`, and `gcc` plus matching `enable_languages` entries for compilers. If no in-tree tool is available and `target = host`, it maps to host make variables such as `$(AR)`, `$(AS)`, `$(CC)`, `$(CXX)`, `$(RANLIB)`, and similar.

The later control flow switches to configure output generation. It appends target-specific extra flags to `AR_FOR_TARGET`, `RANLIB_FOR_TARGET`, and `NM_FOR_TARGET`, sets compiler helper tool variables, processes maintainer mode, derives bootstrap checking and `-Werror` behavior, enforces `--enable-host-shared` when `jit` is enabled, writes `confcache`, computes `DEFS`, expands `LIBOBJS`/`LTLIBOBJS`, creates `config.status`, and optionally executes it unless `no_create=yes`.

Inside the generated `config.status`, argument parsing dispatches options, `--recheck` reruns configure with `--no-create --no-recursion`, and the only recognized generated target in this chunk is `Makefile`. The file-generation machinery builds AWK substitution scripts, handles `@VAR@` substitution, datarootdir compatibility warnings, VPATH cleanup for in-place builds, `@INSTALL@` path adjustment, and a final Makefile post-pass through `extrasub_build`, `extrasub_host`, and `extrasub_target`.

## State and Data Dependencies

- The tool search loops depend on shell helpers and globals initialized before this chunk, especially `as_fn_executable_p`, `$PATH_SEPARATOR`, `$ac_executable_extensions`, `$as_echo`, `$as_echo_n`, `$as_me`, `$LINENO`, `build`, `host`, `target`, `ncn_tool_prefix`, and `ncn_target_tool_prefix`.
- LTO plugin detection depends on `CC`, `CFLAGS`, `AR`, `RANLIB`, `ac_tool_prefix`, and tool behavior from the host environment.
- Target tool resolution depends heavily on `with_build_time_tools`, `gcc_cv_tool_dirs`, `GCC_FOR_TARGET`, `have_gcc_for_target`, and cache variables named `ac_cv_prog_*_FOR_TARGET` or `ac_cv_path_*_FOR_TARGET`.
- In-tree target tool rewrites depend on `configdirs`, `enable_languages`, `HOST_SUBDIR`, `TARGET_SUBDIR`, and make-time variables such as `$$r`.
- Bootstrap policy depends on `GCC`, `BUILD_CONFIG`, `enable_checking`, `${srcdir}/gcc/DEV-PHASE`, `enable_werror`, `enable_host_shared`, `enable_languages`, and `target`.
- Config output generation depends on `cache_file`, `confdefs.h`, `LIBOBJS`, `ac_objext`, `CONFIG_FILES`, `CONFIG_HEADERS`, `CONFIG_LINKS`, `CONFIG_COMMANDS`, `ac_subst_vars`, `ac_subst_files`, `extrasub`, `extrasub_build`, `extrasub_host`, `extrasub_target`, `srcdir`, `INSTALL`, and `AWK`.

## External Commands and Files

- Uses command discovery through `$PATH`, `test -x`, and `as_fn_executable_p`.
- Invokes compiler/tool commands including `${CC}`, `$AR`, `$RANLIB`, and `$GCC_FOR_TARGET`.
- Uses portable shell utilities: `grep`, `sed`, `sort`, `diff`, `mv`, `rm`, `touch`, `cat`, `chmod`, `expr`, `dirname`, `basename`, `mkdir`, `mktemp`, `ln`, `cp`, `tr`, `hostname`, `uname`, and `awk`.
- Reads `${srcdir}/gcc/DEV-PHASE` when GCC sources exist.
- Writes or updates transient/generated files such as `conftest.c`, `conftest.a`, `confcache`, `$cache_file`, `config.status`, `conf$$files.sh`, `conf$$subs.sh`, `conf$$subs.awk`, temporary `confXXXXXX` directories, and generated `Makefile`.

## Risks and Edge Cases

- Most tool path checks are unquoted (`test -x $with_build_time_tools/tool`, `dirname $TOOL`, tool invocations), so paths containing spaces or shell metacharacters are fragile.
- Some fallback assignments synthesize tool names without proving executability. This is intentional for later make-time resolution, but configure may report success even when the eventual build tool is missing.
- The plugin probe executes `$AR $plugin_option rc` against a temporary archive. Broken or wrapper archive tools can disable plugin support globally by failing this probe.
- `AR_PLUGIN_OPTION` and `RANLIB_PLUGIN_OPTION` rely on `--help | grep -- --plugin`; tools that support plugins but do not document them this way will be treated as unsupported.
- `GCC_FOR_TARGET` is tested by preprocessing a sentinel file. A command that works only with extra flags or whose output format hides the sentinel may be incorrectly rejected.
- The generated cache writer explicitly drops variables containing newlines and warns for `_cv_` cache variables, so unusual cache values are lossy.
- Config.status generation uses delimiter retry logic for substitutions; pathological `ac_subst_vars` values can still fail with `could not make config.status`.
- The `jit` language hard error when `host_shared=no` is a deliberate configure stop and can surprise callers that enable all languages without also passing `--enable-host-shared`.
- The host-tool mapping for target `gcc` in the `target = host` branch assigns `GCC_FOR_TARGET='$()'`, which is unusual in isolation and likely depends on surrounding generated make substitution semantics or source-generation context.

## Unresolved Cross-Chunk References

- The start of this chunk is mid-probe for `NM`; the setup of the surrounding `for ncn_progname in nm` loop and earlier host tools belongs to the previous chunk.
- Definitions and initial values for `ncn_tool_prefix`, `ncn_target_tool_prefix`, `gcc_cv_tool_dirs`, `extra_arflags_for_target`, `extra_ranlibflags_for_target`, `extra_nmflags_for_target`, `configdirs`, `enable_languages`, `extrasub*`, and `ac_subst_*` are outside this line range.
- The template content for `Makefile.in` and the meaning of the `extrasub_build`, `extrasub_host`, and `extrasub_target` sed programs are outside this chunk.
- The generated `config.status` continues only through the end of the configure script here; earlier Autoconf initialization and option parsing that feed its variables are in previous chunks.

