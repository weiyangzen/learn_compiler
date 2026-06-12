# Research: sources/newlib-cygwin/newlib/configure

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4cc2d2bb83c5_0001: lines 1-8440
- chunk_52c7d6fcc80f_0002: lines 8441-9489

## Synthesized Findings

### chunk_4cc2d2bb83c5_0001 lines 1-8440

# Chunk Research: chunk_4cc2d2bb83c5_0001

Source path: `sources/newlib-cygwin/newlib/configure`
Line range: 1-8440

## Scope

This chunk is the opening and most of the main body of the generated GNU Autoconf 2.69 configure script for `newlib 4.6.0`. It covers shell bootstrap, option parsing, help/version output, cache and log setup, compiler/tool detection, newlib-specific `--enable-*` option handling, target/machine conditional setup, generated `confdefs.h` feature definitions, cache writing, Automake conditional validation, and the beginning of `config.status` generation.

The requested range is not the full script. It ends while writing the generated `config.status` shell script, in the copied M4sh initialization/link-command detection block. The rest of `config.status` emission, substitutions, file/header generation, and final execution are outside this chunk.

## APIs And Data Defined

- Shell helper functions defined for the configure runtime:
  - `as_fn_unset`, `as_fn_set_status`, `as_fn_exit`, `as_fn_mkdir_p`, `as_fn_executable_p`, `as_fn_append`, `as_fn_arith`, and `as_fn_error`.
  - C test helpers `ac_fn_c_try_compile` and `ac_fn_c_try_cpp`, which compile or preprocess generated `conftest.c` snippets and report results through `config.log`.
- Public configure inputs accepted by this chunk include standard Autoconf options (`--prefix`, `--host`, `--build`, `--srcdir`, `--cache-file`, `--help`, `--version`, directory options) and newlib-specific feature options:
  - I/O formatting: `--enable-newlib-io-pos-args`, `--enable-newlib-io-c99-formats`, `--enable-newlib-io-long-long`, `--enable-newlib-io-long-double`, `--disable-newlib-io-float`.
  - Reentrancy/runtime behavior: `--enable-newlib-reent-small`, `--enable-newlib-reent-binary-compat`, `--enable-newlib-reent-thread-local`, `--enable-newlib-reent-check-verify`, `--enable-newlib-register-fini`, `--enable-lite-exit`.
  - Stdio and malloc footprint options: `--enable-newlib-nano-malloc`, `--enable-newlib-nano-formatted-io`, `--disable-newlib-fvwrite-in-streamio`, `--disable-newlib-fseek-optimization`, `--disable-newlib-wide-orient`, `--disable-newlib-unbuf-stream-opt`.
  - Iconv options: `--enable-newlib-iconv`, `--enable-newlib-iconv-encodings`, `--enable-newlib-iconv-from-encodings`, `--enable-newlib-iconv-to-encodings`, `--enable-newlib-iconv-external-ccs`.
  - Target/build controls: `--enable-multilib`, `--enable-target-optspace`, `--enable-malloc-debugging`, `--enable-newlib-multithread`, `--enable-newlib-elix-level`, `--disable-newlib-supplied-syscalls`, `--disable-newlib-fno-builtin`, `--enable-newlib-hw-misaligned-access`.
- Output substitution variables are declared in `ac_subst_vars`, including compiler/tool variables (`CC`, `CPP`, `CCAS`, `AR`, `RANLIB`, `READELF`), Automake conditionals, newlib feature conditionals, target directory selectors, CRT objects, version fields, and build-tool values such as `CC_FOR_BUILD` and `EXEEXT_FOR_BUILD`.
- Configuration headers are registered for later generation:
  - `newlib.h:newlib.hin`
  - `_newlib_version.h:_newlib_version.hin`
- Configuration output files/commands registered in this chunk include `Makefile`, `depfiles`, and `default-1`.
- Feature macros written into `confdefs.h` include version macros (`_NEWLIB_VERSION`, `__NEWLIB__`, `__NEWLIB_MINOR__`, `__NEWLIB_PATCHLEVEL__`) and option-derived macros such as `_ELIX_LEVEL`, `_REENT_CHECK_VERIFY`, `_WANT_IO_C99_FORMATS`, `_WANT_REGISTER_FINI`, `_WANT_IO_LONG_LONG`, `_WANT_IO_LONG_DOUBLE`, `_WANT_IO_POS_ARGS`, `_WANT_REENT_SMALL`, `_WANT_REENT_BACKWARD_BINARY_COMPAT`, `_WANT_REENT_THREAD_LOCAL`, `_MB_CAPABLE`, `_MB_LEN_MAX`, `_ICONV_ENABLED`, `_ICONV_ENABLE_EXTERNAL_CCS`, `_ATEXIT_DYNAMIC_ALLOC`, `_FVWRITE_IN_STREAMIO`, `_FSEEK_OPTIMIZATION`, `_WIDE_ORIENT`, `_NANO_MALLOC`, `_UNBUF_STREAM_OPT`, `_LITE_EXIT`, `_NANO_FORMATTED_IO`, `_RETARGETABLE_LOCKING`, `_WANT_USE_LONG_TIME_T`, `_WANT_USE_GDTOA`, `_EXECL_USE_MALLOC`, `_HAVE_HW_MISALIGNED_ACCESS`, `_HAVE_INITFINI_ARRAY`, `_HAVE_CC_INHIBIT_LOOP_TO_LIBCALL`, `_HAVE_LONG_DOUBLE`, and `_LDBL_EQ_DBL`.

## Control Flow

1. The script normalizes the shell environment: it handles zsh/POSIX mode, finds or re-executes under a suitable shell, sanitizes environment variables, sets locale and IFS, and determines portable implementations for echo, expr, basename, dirname, symlink/copy, mkdir, and executable tests.
2. It initializes package identity, default installation directories, substitution-variable lists, recognized user options, and precious environment variables.
3. Command-line parsing accepts abbreviated standard options, validates `--enable-*`/`--with-*` names, stores feature values in shell variables, rejects invalid variable names, and warns or errors on unrecognized options depending on `--enable-option-checking`.
4. It validates directory arguments, resolves `srcdir`, locates the unique source marker `libc`, records precious environment variables, and handles `--help`, recursive help, and `--version` early exits.
5. It opens `config.log`, records platform/path diagnostics, creates cleanup traps, initializes `confdefs.h`, loads optional site scripts and cache files, and rejects cache reuse when precious variables changed incompatibly.
6. The main body registers config headers, locates auxiliary scripts in `..` or `$srcdir/..`, parses newlib-specific feature options, computes multilib base paths, canonicalizes build and host triplets through `config.guess`/`config.sub`, and initializes Automake support.
7. Tool detection finds or defaults install helpers, `strip`, `mkdir -p`, `awk`, make include style, dependency mode, `CC`, `CPP`, `CCAS`, `AR`, `RANLIB`, and `READELF`. Compiler probes determine executable suffix, object suffix, whether the compiler is GNU, `-g` support, C89 mode, `-c -o` support, dependency-generation style, and preprocessor sanity.
8. Newlib target state is imported by sourcing `${newlib_basedir}/configure.host`. The imported values then drive `NEWLIB_CFLAGS`, `NO_INCLUDE_LIST`, directory conditionals, machine/libm machine conditionals, target warnings, `OBJEXT=o`, `CC_FOR_NEWLIB`, CRT object selection, and target-specific feature probes.
9. Target-specific probes check long double support, nds32 ISA/FPU macros, PowerPC Altivec/SPE triplet variants, SH5, SPU `__ea`, Xtensa PSRAM compiler flags, `_fpmath.h`, Xtensa `XCHAL_HAVE_FP_SQRT`, `.init_array` section support through `READELF`, loop-to-libcall inhibition support, and whether `long double` equals `double`.
10. Iconv encoding options are normalized, validated against `libc/iconv/encoding.aliases`, converted into `_ICONV_TO_ENCODING_*` and `_ICONV_FROM_ENCODING_*` shell variables, and then emitted as preprocessor defines for the supported encoding list.
11. The chunk writes the cache update script, finalizes `LIBOBJS`/`LTLIBOBJS`, validates many Automake conditionals, starts creating `./config.status`, and ends while writing the copied shell bootstrap for `config.status`.

## State And Data Effects

- Reads environment and command-line state: `CONFIG_SHELL`, `PATH`, `SHELL`, `CONFIG_SITE`, `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS`, `LIBS`, `CPP`, `CCAS`, `CCASFLAGS`, `AR`, `RANLIB`, `READELF`, `MAKE`, `STRIP`, `MISSING`, `INSTALL`, `MKDIR_P`, `CYGPATH_W`, `CC_FOR_BUILD`, and many `enable_*` variables.
- Mutates many shell variables used later by Makefile substitution, including build/host triplets, compiler command lines, feature booleans, Automake conditionals, machine directory selectors, CRT paths, and version fields.
- Creates, rewrites, or removes temporary files and directories such as `conf$$*`, `conftest*`, `confdefs.h`, `config.log`, `confcache`, `conftest.dir`, `confinc`, `confmf`, `ac_c_test.c`, and generated compiler test outputs.
- Writes persistent configure outputs in this range: `config.log`, `confdefs.h`, cache updates when `cache_file` is not `/dev/null`, and the beginning of `config.status`.
- Sets `DEFS=-DHAVE_CONFIG_H` and registers `Makefile` for later output, but the actual `Makefile`, `newlib.h`, and `_newlib_version.h` materialization is outside the visible range.
- Forces `OBJEXT=o` after `configure.host`, overriding the earlier compiler-detected object suffix because newlib uses target-selected `oext` semantics.

## Dependencies

- Generated-script dependencies: GNU Autoconf 2.69 shell conventions and Automake 1.15 support scripts.
- Auxiliary files expected in the parent source/build tree: `install-sh` or alternatives, `config.guess`, `config.sub`, `missing`, `depcomp`, `compile`, and `ar-lib`.
- Source files required by this chunk: `libc` as the unique source marker, `newlib.hin`, `_newlib_version.hin`, `${newlib_basedir}/configure.host`, `libc/iconv/encoding.aliases`, and for Xtensa probing `../machine/xtensa/include/xtensa/config/core-isa.h` relative to the configure build context.
- Host tools invoked directly include shell, `sed`, `grep`, `expr`, `sort`, `diff`, `mv`, `rm`, `mkdir`, `rmdir`, `ln`, `cp`, `chmod`, `hostname`, `uname`, `pwd`, `ls`, `sleep`, make, awk, compiler/preprocessor, archiver, ranlib, readelf, and optionally `cygpath`.
- Later output generation depends on substitution variables and conditionals populated here; the consuming templates and the remaining `config.status` machinery are in later lines.

## Risks And Invariants

- This is generated code. Manual edits are high risk because Autoconf/Automake expect exact shell quoting, trap behavior, cache semantics, and conditional definitions.
- Option parsing accepts only `yes`/`no` or documented enum/list values for most newlib options; invalid values abort through `as_fn_error`.
- Cache integrity depends on precious environment variables remaining stable across runs. The script intentionally aborts when cached values for variables such as `CC`, `CFLAGS`, or `CPPFLAGS` conflict with the current environment.
- `configure.host` is a critical external state injection point. Missing or unexpected values for `machine_dir`, `libm_machine_dir`, `sys_dir`, `newlib_cflags`, `noinclude`, `have_crt0`, `crt1`, `crt1_dir`, `mach_add_setjmp`, or target warning variables can cascade into wrong Makefile conditionals.
- Several conditionals depend on variables that may be unset for nonmatching targets; the script still validates every conditional later. The visible code usually assigns both true/false branches, but missing generated branches would become fatal in the conditional validation block.
- The iconv list path requires `--enable-newlib-iconv`; using encoding-list or external-CCS options while iconv is disabled aborts. Encoding names are lowercased and hyphens become underscores before lookup, so alias coverage in `encoding.aliases` is part of the contract.
- The build executable suffix probe appears to create `ac_c_test.c` but compile `am_c_test.c`. In this visible chunk that looks like a typo or generated-script defect; it affects only the cross-compiling path that computes `EXEEXT_FOR_BUILD`.
- The `.init_array` support check depends on `READELF -S conftest` and grepping for `INIT_ARRAY`; if `READELF` is `:` or incompatible, the feature may be reported as unavailable.
- Some target probes intentionally use preprocessor failure as success, for example nds32 ISA/FPU checks. Reading those tests without that convention can invert the meaning.
- The chunk ends before `config.status` is complete, so generated output behavior cannot be fully reasoned about from this range alone.

## Unresolved Cross-Chunk References

- Lines after 8440 finish writing `config.status`, perform substitutions, generate `Makefile`, generate headers, run config commands, and likely execute or report final status.
- The sourced `${newlib_basedir}/configure.host` is outside this chunk and is required to resolve target-specific directory selections, flags, CRT decisions, and warnings.
- Template contents for `Makefile.in`, `newlib.hin`, and `_newlib_version.hin` are outside the chunk, so the final effect of substitutions and `confdefs.h` macros is only partially visible.
- The behavior of the `default-1` config command and `depfiles` generation is registered here but implemented later in `config.status` content outside this range.
- The complete list and semantics of iconv encodings depend on `libc/iconv/encoding.aliases`, which is read but not included in this chunk.
- The next chunk should continue inside the generated `config.status` body and verify how variables collected here are serialized, substituted, and applied.


### chunk_52c7d6fcc80f_0002 lines 8441-9489

# Chunk Research: chunk_52c7d6fcc80f_0002

Source path: `sources/newlib-cygwin/newlib/configure`
Line range: 8441-9489

## Scope

This chunk is the generated Autoconf 2.69 tail of Newlib's `configure` script. It finishes utility setup, writes the main body of the generated `config.status` script, installs file/header substitution machinery, dispatches requested config tags, runs Newlib-specific config commands, invokes `config.status` unless creation was disabled, and finally warns about unrecognized options.

The range starts inside the symlink fallback probe that selects `as_ln_s` and ends after the unrecognized-option warning block. Most behavior is shell code emitted into `$CONFIG_STATUS` through here-documents rather than executed immediately by `configure`.

## APIs And Entry Points

- `as_fn_mkdir_p`: shell helper that creates `$as_dir` and parents. It first tries the chosen `$as_mkdir_p` command, then falls back to manually walking parent directories with `$as_dirname`, `$as_expr`, and `sed`; it fails through `as_fn_error` if the directory still cannot be created.
- `as_fn_executable_p FILE`: shell helper that returns true when `FILE` is a regular executable file. The chunk assigns `as_test_x='test -x'` and `as_executable_p=as_fn_executable_p`.
- `as_tr_cpp` and `as_tr_sh`: sed expressions used to translate arbitrary strings into valid C preprocessor names or shell variable names.
- Generated `config.status` CLI:
  - `--help`, `--version`, `--config`
  - `--quiet` / `--silent`
  - `--debug`
  - `--recheck`
  - `--file=FILE[:TEMPLATE]`
  - `--header=FILE[:TEMPLATE]`
  - positional tags for `newlib.h`, `_newlib_version.h`, `default-1`, `depfiles`, and `Makefile`
- Generated config outputs:
  - Headers: `newlib.h:newlib.hin`, `_newlib_version.h:_newlib_version.hin`
  - File: `Makefile`
  - Commands: `default-1`, `depfiles`

## Control Flow

The immediate `configure` flow in this chunk is:

1. Finish selecting a link strategy. If symbolic or hard links fail, or if platform behavior is unsafe, `as_ln_s` falls back to `cp -pR`; temporary probe files are removed.
2. Define directory/executable helpers and translation sed expressions.
3. Close the earlier `$CONFIG_STATUS` prologue here-document, mark `$CONFIG_STATUS` executable, and append the generated `config.status` body.
4. Normalize newline-containing `ac_config_files` and `ac_config_headers`, then record `config_files`, `config_headers`, and `config_commands` into `config.status`.
5. Emit `config.status` option parsing. Options may print metadata, set silent/debug/recheck mode, append selected files or headers, or append positional config targets.
6. For `--recheck`, generated `config.status` re-executes the original `configure` with `--no-create --no-recursion` and any silent option.
7. Generated `config.status` appends a run banner and original invocation details to `config.log`.
8. Emit initialization values into `config.status`: `srcdir`, `host`, `target`, multilib variables, compiler variables, dependency-mode state, and `CONFIG_SHELL`.
9. Convert positional targets into `CONFIG_FILES`, `CONFIG_HEADERS`, or `CONFIG_COMMANDS`. Unknown targets fail through `as_fn_error`.
10. If no explicit target was selected, default to the recorded file/header/command lists.
11. Create a secure temporary directory in the build tree and install cleanup traps unless debug mode is active.
12. If `CONFIG_FILES` is nonempty, generate AWK substitution scripts from `ac_subst_vars`, normalize carriage returns for Cygwin-style shells, and optionally prepare a VPATH-neutralizing sed script for in-tree builds.
13. If `CONFIG_HEADERS` is nonempty, transform `confdefs.h` into an AWK script that rewrites `#define` and `#undef` lines in header templates.
14. Iterate over all file/header/command tags with a mode marker (`:F`, `:H`, or `:C`), resolve template inputs, compute build/source directory variables, create output directories, and instantiate each output.
15. For `:F`, substitute common directory/install tokens and all `@VAR@` values, warn for old templates that ignore `datarootdir`, then replace the target file with the temporary output.
16. For `:H`, prepend a configure-generated comment, apply `defines.awk`, update the header only if content changed, and write an Automake stamp file.
17. For `:C`, run tag-specific command blocks. This chunk includes Newlib's `newlib.h` post-processing, multilib setup for `default-1`, and dependency stub generation for `depfiles`.
18. Finish writing `config.status`, check write failures, run `$SHELL $CONFIG_STATUS` unless `no_create=yes`, restore `config.log`, and warn about unrecognized configure options when option checking is enabled.

## State And Side Effects

This chunk writes and later executes build-system artifacts:

- Creates or overwrites `$CONFIG_STATUS`, then `chmod +x` marks it executable.
- Appends logging metadata to `config.log` from generated `config.status`.
- Creates temporary directories named like `./confXXXXXX` or `./conf$$-$RANDOM`, with cleanup traps unless `--debug` is used.
- Creates temporary helper files such as `conf$$subs.sh`, `conf$$subs.awk`, `$ac_tmp/subs1.awk`, `$ac_tmp/subs.awk`, `$ac_tmp/defines.awk`, `$ac_tmp/out`, `$ac_tmp/config.h`, and `$ac_tmp/stdin`.
- Instantiates configured files and headers by removing old targets and moving generated temporary outputs into place.
- Writes `stamp-hN` files beside generated headers for Automake dependency tracking.
- Applies a Newlib-specific cleanup to generated `newlib.h`: `sed -i.tmp -E` deletes public-looking non-underscore defines, matching non-underscore `#undef` comments, and version macros matching `_NEWLIB_VERSION`, `__NEWLIB_MINOR__`, `__NEWLIB_PATCHLEVEL__`, or `__NEWLIB__`.
- Sources `${multi_basedir}/config-ml.in` for the `default-1` command when `Makefile` is among `CONFIG_FILES`.
- For `depfiles`, scans generated Automake Makefiles, extracts dependency include lines containing `$(DEPDIR)`, creates missing dependency directories, and writes `# dummy` dependency files.
- Closes `configure`'s `config.log` file descriptor before running `config.status` on DOS-like systems, then reopens it afterward.

## Dependencies

The chunk depends heavily on Autoconf state and helpers defined earlier in the same generated script:

- Shell functions and variables: `as_fn_error`, `as_fn_exit`, `as_fn_append`, `as_dirname`, `as_expr`, `as_echo`, `as_me`, `as_lineno`, `LINENO`, `as_write_fail`, `ac_write_fail`, `ac_clean_files_save`, `CONFIG_STATUS`, `SHELL`, `silent`, `no_create`, `enable_option_checking`, and `ac_unrecognized_opts`.
- Configuration lists and substitutions: `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `ac_configure_args`, `multilib_arg`, `ac_subst_vars`, `confdefs.h`, and `extrasub`.
- Build/source variables: `ac_pwd`, `srcdir`, `INSTALL`, `MKDIR_P`, `AWK`, `host`, `target`, `with_multisubdir`, `with_multisrctop`, `with_target_subdir`, `multi_basedir`, `CC`, `CXX`, `GFORTRAN`, `GCJ`, `AMDEP_TRUE`, and `ac_aux_dir`.
- External programs: POSIX shell, `chmod`, `mkdir`, `mktemp`, `rm`, `rmdir`, `mv`, `sed`, `awk`, `expr`, `grep`, `diff`, `tr`, `hostname` or `uname`, and `cat`.
- Input templates and support scripts: `Makefile.in`, `newlib.hin`, `_newlib_version.hin`, `confdefs.h`, and `${multi_basedir}/config-ml.in`.

## Risks And Invariants

- The chunk is generated Autoconf code. Manual edits are fragile because quoting, here-document boundaries, delayed variable expansion, and `eval` calls are carefully staged between configure-time and config.status-time execution.
- Many substitutions pass through `eval sed` or generated shell fragments. The code mitigates single quotes in file names and delimiter collisions, but malformed substitution values or unexpected template content can still break generated scripts.
- `as_fn_mkdir_p` mutates global `as_dir` while walking parents. Callers must set `as_dir` immediately before calling and should not expect its original value to survive.
- The fallback directory creation path builds a quoted directory list and evaluates `mkdir $as_dirs`; quoting correctness is essential for paths with spaces or quotes.
- The `CONFIG_FILES` substitution engine splits template lines on `@` and replaces only known `@VAR@` keys. Templates with literal `@...@` sequences may be preserved or partially interpreted depending on key matches.
- The header generator rewrites `#define` and `#undef` patterns from `confdefs.h`; unusual macro syntax outside the generated regexes will not be substituted.
- The `newlib.h` post-processing command is broad. It removes generated macros matching non-underscore names and several version macro patterns from `newlib.h`, so changes to generated header naming conventions could delete more than intended.
- `depfiles` trusts Automake-style `Makefile` syntax and sed-detected include lines. Nonstandard Makefile formatting can skip dependency stub creation.
- `sed -i.tmp -E` is not universally portable across all historical sed implementations, although this generated script already assumes a build host capable of running the Newlib configure flow.
- The DOS `config.log` descriptor workaround is deliberate. Removing the `exec 5>/dev/null` and reopen sequence can hide `config.status` output on systems that cannot append while the file is already open.

## Unresolved Cross-Chunk References

- The line range begins in the middle of the `as_ln_s` probe. The earlier setup that creates `conf$$.file`, `conf$$.dir`, and the surrounding branch conditions is outside this chunk.
- The `$CONFIG_STATUS` prologue and definitions for core helpers such as `as_fn_error`, `as_fn_exit`, and `as_fn_append` were emitted before line 8441.
- The sources of `ac_config_files`, `ac_config_headers`, `ac_config_commands`, `ac_subst_vars`, `confdefs.h`, and Newlib-specific substitution variables are established by earlier configure checks and are not visible here.
- The actual contents of `Makefile.in`, `newlib.hin`, `_newlib_version.hin`, and `${multi_basedir}/config-ml.in` are outside this chunk, so the final instantiated text and multilib behavior cannot be fully derived from these lines alone.
- The chunk ends immediately after warning about unrecognized options. Any final script epilogue, exit status handling, or trailing generated content after line 9489 is outside this report.

