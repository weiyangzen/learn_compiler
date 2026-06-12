# Research: sources/newlib-cygwin/libtool.m4

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_99d0390974cd_0001: lines 1-7354
- chunk_c9d3a549e630_0002: lines 7355-7461

## Synthesized Findings

### chunk_99d0390974cd_0001 lines 1-7354

# Chunk Research: chunk_99d0390974cd_0001

Source path: `sources/newlib-cygwin/libtool.m4`  
Line range: 1-7354

## Scope

This chunk contains almost all of the vendored GNU Libtool Autoconf macro implementation used to configure and generate a project-local `libtool` script. It starts with license/copying text, defines the `LT_INIT` entry point, declares the internal variable registry used to emit libtool configuration state, implements toolchain and platform probes, configures language tags for C, C++, Fortran 77, Fortran, GCJ, and Windows resources, and begins the generated shell-function template used in the emitted `libtool` script.

The source file has 7461 lines. This chunk ends at line 7354 inside `_LT_PROG_XSI_SHELLFNS`, immediately after the XSI-shell implementation of helper functions has been appended to the generated `libtool` file. The non-XSI fallback branch and final helper append macro are outside this chunk.

## Autoconf and M4 APIs

### Public entry points and compatibility aliases

- `LT_PREREQ(VERSION)` checks `LT_PACKAGE_VERSION` at m4 expansion time and aborts if the bundled libtool macros are too old.
- `LT_INIT([OPTIONS])` is the main entry point. It requires Autoconf 2.58, pulls in auxiliary `ltmain.sh`, sets shell initialization, parses libtool options through `_LT_SET_OPTIONS`, exports `LIBTOOL`, and runs `_LT_SETUP`.
- `LT_OUTPUT` supports early generation of `config.lt`, allowing configure-time tests to use the generated libtool stub before `AC_OUTPUT`.
- `LT_SUPPORTED_TAG(TAG)` is a traceable no-op used to expose supported libtool tags to `autoconf --trace`.
- `LT_LANG(LANG)` enables tag-specific libtool support for `C`, `C++`, `Java`, `Fortran 77`, `Fortran`, and `Windows Resource`, with fatal error handling for unsupported languages.
- `LT_CMD_MAX_LEN`, `LT_SYS_DLOPEN_SELF`, `LT_PATH_LD`, `LT_PATH_NM`, `LT_LIB_M`, `LT_PROG_GCJ`, and `LT_PROG_RC` are user-visible or historically visible libtool support macros.
- Obsolete aliases are kept with `AU_ALIAS` and `AU_DEFUN`, including `AC_PROG_LIBTOOL`, `AM_PROG_LIBTOOL`, `AC_LIBTOOL_CXX`, `AC_LIBTOOL_F77`, `AC_LIBTOOL_FC`, `AC_LIBTOOL_GCJ`, `AC_LIBTOOL_RC`, `AC_LIBTOOL_SYS_MAX_CMD_LEN`, `AC_LIBTOOL_DLOPEN_SELF`, `AM_PROG_LD`, `AC_PROG_LD`, `AM_PROG_NM`, `AC_PROG_NM`, `AC_CHECK_LIBM`, `LT_AC_PROG_GCJ`, `LT_AC_PROG_RC`, and `LT_AC_PROG_SED`.

### Generation and declaration internals

- `_LT_CHECK_BUILDDIR` warns when the build directory path contains whitespace.
- `_LT_CC_BASENAME` normalizes the compiler executable name, skipping wrappers such as `compile`, `ccache`, `distcc`, and `purify`, and removing the host alias prefix.
- `_LT_FILEUTILS_DEFAULTS` initializes `CP`, `MV`, and `RM`.
- `_LT_SETUP` is the central configure-time driver. It requires canonical build/host tuples, echo/sed/shell helpers, C compiler, linker, nm, ln, command-length checks, reload commands, old archive commands, dependency-library recognition, and global-symbol parsing before configuring the default C tag.
- `_LT_PREPARE_SED_QUOTE_VARS` defines shell sed fragments for quote escaping, double-quote escaping, delayed variable expansion, delayed single quotes, and glob suppression.
- `_LT_PROG_LTMAIN` requires or records `ltmain.sh` and stores its path in `ltmain`.
- `_LT_CONFIG_LIBTOOL_INIT`, `_LT_CONFIG_LIBTOOL`, and `_LT_CONFIG_SAVE_COMMANDS` accumulate shell fragments that are later emitted through `AC_CONFIG_COMMANDS`.
- `_LT_DECL`, `_LT_TAGDECL`, `lt_decl_*`, and `_lt_decl_filter` maintain an m4 dictionary of variables that should be copied from configure state into the generated `libtool` script. This registry records the emitted name, quoting mode, description, and whether a variable is tag-specific.
- `_LT_CONFIG_STATUS_DECLARATIONS`, `_LT_LIBTOOL_CONFIG_VARS`, and `_LT_LIBTOOL_TAG_VARS` expand the registry into quoted shell assignments for config.status/config.lt and the generated `libtool` file.
- `_LT_CONFIG_COMMANDS` installs the `libtool` `AC_CONFIG_COMMANDS` action. If `LT_OUTPUT` was used, config.status runs `$CONFIG_LT`; otherwise, the accumulated commands are embedded directly.
- `_LT_GENERATED_FILE_INIT` abstracts Autoconf generated-script initialization, using `AS_INIT_GENERATED` when available and a fallback script prologue otherwise.
- `_LT_CONFIG(TAG)` emits the actual `libtool` script for the default C tag or appends later tag sections. It writes the libtool prologue, copying text, available tag list, global config variables, tag config variables, zsh option setup, selected shell functions, and most of `ltmain.sh`.
- `_LT_TAGVAR(VARNAME, TAGNAME)` is the central naming helper for tag-qualified shell variables.

### Tool and feature probes

- `_LT_PROG_ECHO_BACKSLASH` selects an echo implementation that preserves backslashes, preferring `print -r`, then `printf`, then a here-doc fallback function. It declares `SHELL` and `ECHO`.
- `_LT_ENABLE_LOCK` implements `--disable-libtool-lock`, sets `need_locks`, and adjusts `LD`/compiler flags for ABI-sensitive hosts including HP-UX IA64, IRIX, x86_64 Linux/kFreeBSD, PPC Linux, s390, sparc, SCO, and Solaris.
- `_LT_CMD_OLD_ARCHIVE` finds `ar`, `strip`, and `ranlib`, optionally injects GCC LTO plugin support into `AR`/`RANLIB`, and defines old archive creation/postinstall commands.
- `_LT_COMPILER_OPTION` and `_LT_LINKER_OPTION` are reusable cache-check helpers that test whether compiler or linker flags work without generating warnings beyond captured boilerplate.
- `LT_CMD_MAX_LEN` determines maximum command-line length, with hardcoded platform values for systems where probing is slow or dangerous and a doubling fallback loop elsewhere.
- `_LT_HEADER_DLFCN`, `_LT_TRY_DLOPEN_SELF`, and `LT_SYS_DLOPEN_SELF` detect dlopen support, the required dlopen library, and whether programs can dlopen themselves dynamically or statically.
- `_LT_COMPILER_C_O` checks whether the current language compiler supports `-c -o`.
- `_LT_COMPILER_FILE_LOCKS` checks whether hard links can be used as compilation locks when `-c -o` is unavailable.
- `_LT_CHECK_OBJDIR` chooses `.libs` or `_libs` and defines `LT_OBJDIR`.
- `_LT_LINKER_HARDCODE_LIBPATH` derives `hardcode_action` and adjusts `enable_fast_install` based on hardcode capabilities and runtime path behavior.
- `_LT_CMD_STRIPLIB` chooses shared-library stripping commands for GNU strip and Darwin.
- `_LT_PATH_TOOL_PREFIX`, `_LT_PATH_MAGIC`, `LT_PATH_LD`, `_LT_PATH_LD_GNU`, `LT_PATH_NM`, `_LT_DECL_EGREP`, `_LT_DECL_OBJDUMP`, and `_LT_DECL_SED` locate and declare `file`, `ld`, `nm` or `dumpbin`, grep variants, objdump, and sed.
- A fallback `AC_PROG_SED` implementation is provided when Autoconf does not define it, searching `sed`, `gsed`, and Solaris `/usr/xpg4/bin/sed` and testing truncation behavior.
- `_LT_CHECK_SHELL_FEATURES` detects XSI shell parameter/arithmetic support, `+=` assignment support, `unset` behavior, and ASCII/EBCDIC transformations used by generated scripts.

### Platform configuration APIs

- `_LT_REQUIRED_DARWIN_CHECKS` probes Darwin tools (`dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`) and linker features (`-single_module`, `-exported_symbols_list`, `-force_load`). It derives Darwin allow-undefined behavior from host version and deployment target.
- `_LT_DARWIN_LINKER_FEATURES` applies Darwin shared-library and bundle command templates, install names, exported-symbol handling, `dsymutil`, and `-force_load` whole-archive support.
- `_LT_SYS_MODULE_PATH_AIX` links a test program and parses AIX import-file strings from `dump -H` or `dump -HX64` to determine the default libpath.
- `_LT_SYS_DYNAMIC_LINKER` is the main dynamic-loader table. It sets `version_type`, `library_names_spec`, `soname_spec`, `shrext_cmds`, install/uninstall/finish commands, runtime search variables, `shlibpath_overrides_runpath`, `hardcode_into_libs`, system library search paths, and `dynamic_linker` across AIX, AmigaOS, BeOS, BSDs, Cygwin/MinGW/CEGCC/PW32, Darwin, DG/UX, Haiku, HP-UX, Interix, IRIX, Linux/GNU/kBSD/kOpenSolaris, NetBSD, QNX, OpenBSD, OS/2, OSF, Solaris, SunOS, SysV, SCO/UnixWare, TPF, UTS, and unsupported hosts.
- `_LT_CHECK_MAGIC_METHOD` chooses how libtool recognizes dependent shared libraries: `pass_all`, `unknown`, `file_magic`, `match_pattern`, or objdump-based checks, depending on host and available tools.
- `_LT_CMD_GLOBAL_SYMBOLS` determines how to transform `nm`/`dumpbin` output into exported C symbol declarations and symbol-address maps. It compiles and links a probe to verify the selected symbol pipe.
- `_LT_COMPILER_PIC` computes compiler wrapper flags (`wl`), PIC flags, and static-link flags for each tag and host/compiler combination, then verifies PIC and static flags with `_LT_COMPILER_OPTION` and `_LT_LINKER_OPTION`.
- `_LT_LINKER_SHLIBS` determines whether the linker can build shared libraries and emits the command templates for shared archives, module archives, export-symbol variants, whole-archive options, hardcode flags, undefined-symbol policy, and dependency-linking behavior. It has separate logic for GNU ld interfaces and native linkers.

### Language tag configuration

- `_LT_LANG_C_CONFIG` sets C test extensions and snippets, captures compiler/linker boilerplate, runs the ordered probe sequence, reports `enable_shared`/`enable_static`, applies AIX static/shared namespace rules, and emits the default C libtool config.
- `_LT_LANG_CXX_CONFIG` validates C++ availability, swaps `CC`, `LD`, `GCC`, and cached linker state into C++-specific values, builds many C++ host/linker command templates, calculates hidden C++ runtime dependencies, runs the common probe sequence, emits the C++ tag config, then restores C state.
- `_LT_SYS_HIDDEN_LIBDEPS` compiles a language-specific shared-library probe, parses verbose compiler output for pre-object dependencies, post-object dependencies, object files, and compiler library search directories, and declares those values for the tag. It has overrides for Interix and Sun C++/Solaris STL library behavior.
- `_LT_LANG_F77_CONFIG` and `_LT_LANG_FC_CONFIG` configure Fortran 77 and modern Fortran tags, with language-specific source extensions, compiler variable swapping, GNU compiler state, shared/static reporting, common probe ordering, and config emission.
- `_LT_LANG_GCJ_CONFIG` configures GNU Java Compiler support using `LT_PROG_GCJ`, Java source/link tests, forced GCC-like behavior, common compiler/linker probes, and config emission.
- `_LT_LANG_RC_CONFIG` configures Windows resource compiler support using `LT_PROG_RC`, minimal resource test input, a forced positive `-c -o` result, and config emission without shared-linker probing.
- `LT_PROG_GCJ` delegates to `AC_PROG_GCJ` or Automake's `AM_PROG_GCJ` when available, otherwise uses `AC_CHECK_TOOL(GCJ, gcj,)` and defaults `GCJFLAGS`.
- `LT_PROG_RC` finds `windres` via `AC_CHECK_TOOL`.

### Generated shell functions at the chunk boundary

- `_LT_PROG_XSI_SHELLFNS` starts by selecting on `xsi_shell`.
- In the `yes` branch visible in this chunk, it appends shell functions to `$cfgfile`:
  `func_dirname`, `func_basename`, `func_dirname_and_basename`, `func_stripname`, `func_opt_split`, `func_lo2o`, `func_xform`, `func_arith`, and `func_len`.
- These implementations use XSI shell parameter expansion and arithmetic expansion for speed and simplicity.

## Control Flow

The main configure-time flow starts with `LT_INIT`. It enforces ordering before `LT_LANG`, `LT_OUTPUT`, and `LTDL_INIT`, loads libtool option/version support macros from companion files, records `ltmain.sh`, sets up the shell, parses options, substitutes `LIBTOOL`, then calls `_LT_SETUP`.

`_LT_SETUP` performs global setup in a strict order: canonical host/build, quote helpers, echo helper, host/build declarations, C compiler, linker, nm, symlink command, max command length, shell/file utilities, reload command, dependency-library recognition, old archives, global-symbol parsing, object directory selection, compiler declaration, AIX special handling, global defaults, file-magic lookup, C tag setup, default-language hooks, and final config command registration.

Libtool script generation is accumulated rather than emitted immediately. `_LT_CONFIG_LIBTOOL_INIT` and `_LT_CONFIG_LIBTOOL` append fragments into m4 variables, and `_LT_CONFIG_COMMANDS` later attaches them to config.status or config.lt. `LT_OUTPUT` changes the route by generating `config.lt` early and making config.status invoke it later.

Language support flows through `LT_LANG` -> `_LT_LANG` -> `_LT_LANG_<TAG>_CONFIG`. The default configuration wraps Autoconf language macros so calling `AC_PROG_CXX`, `AC_PROG_F77`, `AC_PROG_FC`, `AC_PROG_GCJ`, `AM_PROG_GCJ`, `LT_PROG_GCJ`, or `LT_PROG_RC` can trigger the corresponding libtool tag.

For C, C++, Fortran, and related compiled tags, the critical probe order is intentionally documented as fragile: compiler identity, boilerplate capture, no-builtin/RTTI handling where relevant, PIC flag selection, `-c -o` support, file locking, shared-linker support, dynamic-linker characteristics, hardcode behavior, optional dlopen and strip support, then `_LT_CONFIG`.

Most platform behavior is driven by nested `case $host_os`, `case $host_cpu`, `case $host_vendor`, `case $cc_basename`, and `case $with_gnu_ld` blocks. These tables choose shell command strings that will be stored in the generated `libtool` script and later interpreted by `ltmain.sh`.

Runtime control flow in the generated libtool script is only partially present in this chunk. `_LT_CONFIG` emits an initial shell script and splices in `ltmain.sh`; `_LT_PROG_XSI_SHELLFNS` emits a block of helper shell functions. The generated script's main runtime behavior mostly lives in `ltmain.sh`, not in this m4 chunk.

## State and Outputs

Major configure-time state variables initialized or mutated here include:

- Tool variables: `SHELL`, `ECHO`, `SED`, `Xsed`, `GREP`, `EGREP`, `FGREP`, `OBJDUMP`, `MAGIC_CMD`, `LD`, `NM`, `DUMPBIN`, `AR`, `AR_FLAGS`, `STRIP`, `RANLIB`, `GCJ`, `GCJFLAGS`, and `RC`.
- Host/build variables: `host_alias`, `host`, `host_os`, `build_alias`, `build`, `build_os`, `host_cpu`, `host_vendor`, `build_os`.
- Generated-file variables: `LIBTOOL`, `LIBTOOL_DEPS`, `ltmain`, `ofile`, `cfgfile`, `CONFIG_LT`, `PACKAGE`, `VERSION`, `TIMESTAMP`, and `available_tags`.
- Build mode variables: `can_build_shared`, `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `enable_dlopen_self`, `enable_dlopen_self_static`, `need_locks`, and `with_gnu_ld`.
- Archive/link variables: `libext`, `shrext_cmds`, `old_archive_cmds`, `old_postinstall_cmds`, `old_postuninstall_cmds`, `archive_cmds`, `archive_expsym_cmds`, `module_cmds`, `module_expsym_cmds`, `reload_flag`, `reload_cmds`, `whole_archive_flag_spec`, `export_symbols_cmds`, `export_dynamic_flag_spec`, `extract_expsyms_cmds`, and `file_list_spec`.
- Dynamic-linker variables: `dynamic_linker`, `version_type`, `library_names_spec`, `soname_spec`, `libname_spec`, `need_lib_prefix`, `need_version`, `shlibpath_var`, `runpath_var`, `shlibpath_overrides_runpath`, `sys_lib_search_path_spec`, `sys_lib_dlsearch_path_spec`, `variables_saved_for_relink`, and `hardcode_into_libs`.
- Hardcode variables: `hardcode_action`, `hardcode_libdir_flag_spec`, `hardcode_libdir_flag_spec_ld`, `hardcode_libdir_separator`, `hardcode_direct`, `hardcode_direct_absolute`, `hardcode_minus_L`, `hardcode_shlibpath_var`, `hardcode_automatic`, and `inherit_rpath`.
- Per-tag variables generated through `_LT_TAGVAR`, including compiler, linker, PIC, static, shared-library, dependency, predependency, and postdependency state for `C`, `CXX`, `F77`, `FC`, `GCJ`, and `RC`.
- Probe cache variables such as `lt_cv_path_LD`, `lt_cv_prog_gnu_ld`, `lt_cv_path_NM`, `lt_cv_nm_interface`, `lt_cv_sys_max_cmd_len`, `lt_cv_deplibs_check_method`, `lt_cv_sys_global_symbol_pipe`, `lt_cv_dlopen_self`, `lt_cv_dlopen_self_static`, and many tag-specific `lt_cv_*` values.

The main filesystem outputs are:

- `config.lt`, when `LT_OUTPUT` is invoked.
- The generated `libtool` script, written through a temporary `${ofile}T` and installed as `$ofile`.
- Temporary configure probes such as `conftest.*`, `libconftest.*`, `conftest.sym`, `conftest.err`, `conftest.out`, and generated export/version files.

The m4 variable declaration registry is a key internal state mechanism. `_LT_DECL` records shell variables once, with quote and tag metadata, so config.status/config.lt and the generated libtool script can consistently emit non-tagged and tagged configuration sections.

## Dependencies

This chunk depends heavily on Autoconf and M4 infrastructure:

- Autoconf macros and shell helpers: `AC_DEFUN`, `m4_defun`, `m4_define`, `AC_REQUIRE`, `m4_require`, `AC_PREREQ`, `AC_BEFORE`, `AC_PROVIDE_IFELSE`, `AC_CONFIG_COMMANDS`, `AC_CONFIG_AUX_DIR_DEFAULT`, `AC_CANONICAL_HOST`, `AC_CANONICAL_BUILD`, `AC_PROG_CC`, `AC_PROG_LN_S`, `AC_CHECK_TOOL`, `AC_CHECK_TOOLS`, `AC_CHECK_HEADERS`, `AC_CHECK_FUNC`, `AC_CHECK_LIB`, `AC_LINK_IFELSE`, `AC_LANG_PUSH`, `AC_LANG_POP`, `AC_LANG_SAVE`, `AC_LANG_RESTORE`, `AC_SUBST`, `AC_DEFINE_UNQUOTED`, `AS_MESSAGE_LOG_FD`, `AS_MESSAGE_FD`, `AS_EXIT`, `AS_BOX`, `AS_HELP_STRING`, and related shell-preparation helpers.
- Libtool companion macro files: `ltoptions.m4`, `ltsugar.m4`, `ltversion.m4`, and `ltobsolete.m4`, referenced through `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION`, `_LT_SET_OPTIONS`, `lt_dict_*`, `lt_if_append_uniq`, `lt_combine`, and `lt_join`.
- `ltmain.sh`, required by `_LT_PROG_LTMAIN` and spliced into the generated libtool script by `_LT_CONFIG`.
- External build tools: C/C++/Fortran/Java/resource compilers, `ld`, `nm`, `dumpbin`, `ar`, `ranlib`, `strip`, `file`, `objdump`, `awk`, `sed`, `grep`, `egrep`, `fgrep`, `sort`, `uniq`, `diff`, `cmp`, `expr`, `tr`, `getconf`, `sysctl`, `ldconfig`, `dump`, `strings`, and platform-specific tools such as `dsymutil`, `nmedit`, `lipo`, `otool`, `otool64`, `a2ixlibrary`, `emxexp`, and `emximp`.
- Host OS facilities: `/etc/ld.so.conf`, `/usr/libexec/ld.so`, `/sbin/sysctl`, `/usr/sbin/sysctl`, `/sbin/sysconfig`, `/usr/bin/file`, `/usr/bin/objformat`, `/usr/xpg4/bin/sed`, and platform library directories.

## Risks and Edge Cases

- The file is intentionally generated-style shell/m4 code with deep quoting. Small quote, backslash, `m4_if`, or here-doc delimiter changes can silently corrupt generated configure or libtool scripts.
- Probe ordering is fragile. The C, C++, F77, FC, and GCJ configuration macros explicitly warn that the sequence of compiler, PIC, linker, dynamic-linker, and hardcode probes should not be moved casually.
- Many decisions are host-pattern tables. New or renamed platforms, compilers, linkers, or version strings may fall into unsupported defaults, disable shared libraries, or emit subtly wrong command templates.
- Some probes run compiler/linker commands and parse warning output. Compilers that emit unexpected boilerplate, localize diagnostics, or change verbose formats can cause false negatives.
- The C++ hidden-dependency parser is especially sensitive to verbose compiler output order and token formatting. Misparsed `predep_objects`, `postdep_objects`, `predeps`, or `postdeps` can cause generated shared libraries to omit runtime libraries or include inappropriate system objects.
- `LT_CMD_MAX_LEN` contains workarounds for systems where command-length probing is slow, unsafe, or kernel-crashing. Replacing hardcoded branches with generic probing could reintroduce historical failures.
- Windows/Cygwin/MinGW paths need special semicolon, drive-letter, CRLF, import-library, and DLL-install handling. Generic POSIX path edits are risky in these branches.
- Darwin logic depends on deployment target and linker feature probes. Incorrect `_lt_dar_allow_undefined`, `_lt_dar_export_syms`, or `dsymutil` decisions can produce loadable modules or dylibs with wrong symbol behavior.
- AIX behavior is high risk because static and shared libraries may share `.a` naming, runtime-linking mode changes command templates, and import-file parsing affects hardcoded libpaths.
- The old archive LTO plugin detection mutates `AR` and `RANLIB` by appending `--plugin`. Tools with unusual `--help` output or wrapper behavior may be misdetected.
- `LT_SYS_DLOPEN_SELF` executes a compiled test unless cross-compiling. Cross builds get `unknown` results, which may change downstream libtool behavior.
- Some branches intentionally disable shared libraries for old or unsupported linker/compiler combinations. Modernizing those branches without tests on the affected systems risks regressions in legacy targets.
- `_LT_PROG_XSI_SHELLFNS` is split by the chunk boundary. Any analysis of generated shell helper portability is incomplete without the non-XSI fallback outside this chunk.

## Unresolved Cross-Chunk References

- Lines after 7354 complete `_LT_PROG_XSI_SHELLFNS`, including the `no` branch for non-XSI shells and likely later helper code. This chunk only sees the XSI implementation.
- `LT_PACKAGE_VERSION`, `LTOPTIONS_VERSION`, `LTSUGAR_VERSION`, `LTVERSION_VERSION`, `LTOBSOLETE_VERSION`, `_LT_SET_OPTIONS`, `lt_dict_*`, `lt_if_append_uniq`, `lt_join`, and `lt_combine` are referenced but defined in companion libtool m4 files, not in this chunk.
- `ltmain.sh` provides the generated libtool script body and functions such as `func_win32_libid`; this chunk only inserts parts of it and configures variables consumed by it.
- Option variables such as `enable_shared`, `enable_static`, `enable_fast_install`, `enable_dlopen`, `aix_use_runtimelinking`, and `LT_MULTI_MODULE` are partially consumed here but can be set by option macros or user configure arguments outside this chunk.
- Runtime use of emitted variables such as `archive_cmds`, `hardcode_action`, `variables_saved_for_relink`, `global_symbol_pipe`, and `deplibs_check_method` is mostly in `ltmain.sh`, outside this source slice.
- The source file tail beyond line 7354 must be consulted before claiming complete coverage of generated shell helper behavior for non-XSI shells and append support.


### chunk_c9d3a549e630_0002 lines 7355-7461

# Chunk Research: chunk_c9d3a549e630_0002

Source path: `sources/newlib-cygwin/libtool.m4`
Line range: 7355-7461

## Scope

This chunk is the Bourne-compatible fallback half of `_LT_PROG_XSI_SHELLFNS`, plus the following `lt_shell_append` dispatch. The macro appends shell function definitions to the generated libtool configuration file referenced by `$cfgfile`. Lines 7355-7434 close the preceding XSI branch and emit fallback implementations that avoid XSI parameter expansion and arithmetic syntax. Lines 7436-7460 then emit one of two `func_append` implementations depending on whether the configure-time shell supports `+=`.

## APIs Emitted

- `func_dirname file append nondir_replacement`: computes a dirname into global result variable `func_dirname_result`. It pipes the input through `$SED "$dirname"`, compares the sed result with the original string, and returns the third argument when no directory component was removed; otherwise it appends the second argument to the computed directory.
- `func_basename file`: computes a basename into `func_basename_result` with `$SED "$basename"`.
- `func_stripname prefix suffix name`: strips a prefix and suffix from the third argument into `func_stripname_result`. It has a special branch for suffixes beginning with `.` so the emitted sed expression escapes the literal dot.
- `func_opt_split option`: splits an option containing `=` into `func_opt_split_opt` and `func_opt_split_arg`, using local sed scripts `my_sed_long_opt` and `my_sed_long_arg`.
- `func_lo2o object`: transforms a libtool object path into the corresponding object path via `$SED "$lo2o"`, storing the result in `func_lo2o_result`.
- `func_xform libobj-or-source`: changes the last dotted suffix of its input to `.lo`, storing `func_xform_result`.
- `func_arith arithmetic-term...`: evaluates arithmetic with `expr "$[@]"`, storing `func_arith_result`.
- `func_len string`: computes string length with `expr "$[1]" : ".*"` and falls back to `$max_cmd_len` if `expr` fails, storing `func_len_result`.
- `func_append var value`: appends the second argument to a variable named by the first argument. If `$lt_shell_append` is `yes`, it emits `eval "$[1]+=\$[2]"`; otherwise it emits the portable reassignment form `eval "$[1]=\$$[1]\$[2]"`.

All emitted helpers communicate through global `*_result` variables rather than stdout, matching libtool's generated shell helper convention.

## Control Flow

The chunk begins in the default arm of `case $xsi_shell in` from the enclosing `_LT_PROG_XSI_SHELLFNS` macro. When `xsi_shell` is not `yes`, the macro writes a heredoc to `$cfgfile` containing fallback helper definitions. The heredoc ends at line 7433, and line 7434 closes the `xsi_shell` case.

Afterward, a separate `case $lt_shell_append in` chooses the emitted body for `func_append`. The two arms produce the same public helper name but different implementation text. The final `])` at line 7461 closes the m4 definition.

## State and Data Dependencies

- Runtime state written by the generated shell code includes `func_dirname_result`, `func_basename_result`, `func_stripname_result`, `func_opt_split_opt`, `func_opt_split_arg`, `func_lo2o_result`, `func_xform_result`, `func_arith_result`, and `func_len_result`.
- Macro-generation state depends on `$cfgfile`, `$xsi_shell`, and `$lt_shell_append`.
- The fallback implementations depend on generated shell variables or commands from other parts of `libtool.m4`: `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len`.
- `lt_shell_append` is determined earlier by `_LT_CHECK_SHELL_FEATURES` and exported into the libtool configuration initialization, so this chunk assumes that probe already ran before `_LT_PROG_XSI_SHELLFNS` emits code.
- The `dnl` comments note that `func_dirname_and_basename` is not emitted here because a portable version is already supplied by `general.m4sh`.

## Dependencies

This chunk relies on Autoconf/m4 quoting semantics. The `$[1]`, `$[2]`, `$[@]`, and `$[*]` forms are m4-quoted shell positional parameters that should be emitted as ordinary shell `$1`, `$2`, `$@`, and `$*` in the generated script. The sed expressions also rely on libtool-provided sed fragments for dirname, basename, and `.lo` to object conversion.

The generated shell code requires standard Bourne shell constructs, command substitution, `case`, `test`, `eval`, `expr`, `sed`, and `echo` behavior mediated by `$ECHO`. It deliberately avoids XSI-only `${var%pattern}`, `${var#pattern}`, `$((...))`, and `${#var}` in this fallback path.

## Risks

- `func_append` uses `eval` with a variable name argument. Callers must pass trusted variable names; untrusted names or values with unexpected shell syntax could create command-injection behavior in generated libtool scripts.
- The fallback helpers use sed and echo pipelines for common string operations. This is slower than the XSI branch and can be sensitive to unusual filenames, embedded newlines, or echo portability edge cases.
- `func_stripname` assumes prefixes and suffixes do not contain globbing or regex special characters, hashes, or percent signs. The comments document this API contract, but misuse by callers would produce incorrect sed substitutions.
- `func_len` falls back to `$max_cmd_len` if `expr` fails. That prevents hard failure but can hide length-calculation problems and may make command-length decisions overly conservative or inaccurate.
- `func_arith` delegates directly to `expr`; malformed arithmetic terms or operators passed by callers will surface as `expr` failures or unexpected output.
- The sed scripts for long option splitting target `--option=value`-style inputs. Options without `=` will not be split in the same way as the XSI branch unless caller inputs match the expected contract.

## Unresolved Cross-Chunk References

- The opening of `_LT_PROG_XSI_SHELLFNS`, the `xsi_shell` case, and the XSI optimized implementations are above this range at lines 7259-7354.
- The feature probes that set `xsi_shell` and `lt_shell_append` are above this range in `_LT_CHECK_SHELL_FEATURES`, around lines 7214-7233.
- Definitions or declarations for `$ECHO`, `$SED`, `$dirname`, `$basename`, `$lo2o`, `$objext`, and `$max_cmd_len` are outside this chunk.
- Call sites for the emitted `func_*` helpers are expected in generated libtool script code or other m4 fragments, not in this specific line range.
- The portable `func_dirname_and_basename` mentioned in comments is provided by `general.m4sh`, outside this source chunk.

