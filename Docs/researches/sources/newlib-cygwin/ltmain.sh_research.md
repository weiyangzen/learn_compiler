# Research: sources/newlib-cygwin/ltmain.sh

## Purpose

`ltmain.sh` is the generated GNU libtool 2.2.7a driver used by the newlib-cygwin source tree to provide portable compile, link, install, execute, clean, finish, and uninstall behavior. It translates stable libtool command-line modes into platform-specific compiler, linker, archiver, wrapper, relink, and installation commands.

The file is both a command-line program and a template carrier for generated metadata. It reads tag configuration embedded in itself, reads generated `.la` and `.lo` files, emits new `.la`/`.lo` metadata, creates wrapper scripts or wrapper executables for uninstalled programs, and handles cross-platform library path semantics.

## Important APIs/Data Structures

- Modes: `compile`, `link`, `execute`, `install`, `finish`, `uninstall`, `clean`, and internal `relink`.
- `func_mode_compile`: Converts compiler invocations into libtool object builds, producing `.lo` metadata plus PIC and/or non-PIC objects.
- `func_mode_link`: The main dependency resolver and output builder. It handles programs, shared libraries, static archives, reloadable objects, convenience libraries, modules, dlopen/dlpreopen support, rpaths, wrapper generation, and relink commands.
- `func_mode_install`: Installs libraries, objects, and programs; relinks when required; writes installed `.la` metadata; and optionally chains to finish mode.
- `func_mode_execute`: Runs a command with uninstalled library paths and wrapper translation applied.
- `func_mode_finish`: Runs post-install commands and prints runtime linker guidance for installed library directories.
- `func_mode_uninstall`: Implements both uninstall and clean cleanup paths for libtool archives, objects, wrappers, and generated files.
- `func_enable_tag` and `func_infer_tag`: Load or infer embedded tag configurations, allowing language-specific compiler variables.
- `func_lalib_p`, `func_lalib_unsafe_p`, `func_ltwrapper_*`: Identify libtool archives, objects, and wrapper programs/scripts.
- `func_source`: Sources `.la`, `.lo`, and wrapper scripts to load shell variables such as `dlname`, `library_names`, `old_library`, `dependency_libs`, `pic_object`, `non_pic_object`, `relink_command`, and `libdir`.
- `func_show_eval`, `func_show_eval_locale`, `func_execute_cmds`: Central command execution helpers. They print commands unless silent, honor dry-run, and evaluate configured shell command templates.
- `func_generate_dlsyms`: Builds a C symbol table object for `-dlpreopen` and `lt_preloaded_symbols` support.
- `func_emit_wrapper` and `func_emit_cwrapperexe_src`: Generate shell wrappers and C wrapper executable source used for uninstalled executables, especially on Cygwin and MinGW.
- Embedded tag configs: `disable-shared` forces static-only behavior, while `disable-static` disables static builds only when shared libraries are enabled.

## Control Flow

Startup normalizes the shell environment, locale, program path, quoting helpers, and default tool variables. It then parses global options, including mode selection, dry-run, verbosity, tag selection, finish behavior, duplicate dependency handling, and `-dlopen` arguments for execute mode.

Before dispatch, the script checks that the libtool macro revision embedded by configure matches this script revision, verifies that at least one of shared or static libraries is enabled, validates that a mode was selected, and adjusts help text for the selected mode. It then dispatches by testing `$mode` and calling the relevant mode function.

Compile mode parses the compile command and source file, handles `-o`, `-prefer-pic`, `-prefer-non-pic`, `-shared`, `-static`, `-Wc`, and `-Xcompiler`, infers a tag, determines `.lo` and object names, optionally locks around compilers lacking `-c -o`, builds PIC objects in `$objdir`, builds non-PIC objects when static libraries are enabled, and writes the `.lo` metadata file.

Link mode is the largest flow. It parses libtool link options, determines output type (`oldlib`, `obj`, `lib`, or `prog`), scans dependencies in multiple passes, resolves `.la` dependency metadata, separates compile-time and finalize-time dependency lists, computes rpaths and library search paths, handles dlopen/dlpreopen and generated symbol objects, builds shared libraries or modules when possible, creates old archives as needed, writes `.la` metadata for uninstalled and installed variants, and creates wrapper scripts or wrapper executables for uninstalled programs.

Install mode parses the install command, separates destination and files, recognizes `.la`, `.lo`, static libraries, and wrapper programs, relinks uninstalled libraries or programs when the platform requires it, installs shared objects and symlinks, installs pseudo-library `.la` files, installs static archives, runs postinstall commands, and optionally schedules finish mode.

Execute mode resolves `-dlopen` `.la` or `.lo` inputs into runtime library directories, translates libtool wrapper arguments to their real uninstalled programs, exports the relevant shared-library path variable, restores locale variables, and finally execs the target command.

Finish mode runs configured finish commands for library directories and prints the platform-specific advice needed to make installed shared libraries discoverable at runtime. Uninstall/clean mode removes requested files plus associated libtool-generated outputs by reading `.la`, `.lo`, and wrapper metadata.

## Dependencies

The script depends on many configured shell variables that are substituted into the generated libtool file: compiler commands, linker flags, archive command templates, rpath behavior, symbol extraction pipelines, library extensions, host/build triplets, object directory names, and install/postinstall command templates.

It invokes external tools through variables such as `SED`, `GREP`, `EGREP`, `FGREP`, `RM`, `MV`, `MKDIR`, `LN_S`, `CP`, `AR`, `RANLIB`, `NM`, `OBJDUMP`, `LIPO`, `LTCC`, `STRIP`, and the configured compiler/linker. Platform-specific paths may also use `cygpath`, `winepath`, `cmd`, `file`, `sort`, `uniq`, and `find`.

Runtime metadata dependencies are `.lo` libtool object files, `.la` libtool archive files, wrapper scripts, and wrapper executables. These files are shell fragments or generated binaries/scripts whose variables are read back by `func_source` and related helpers.

## Integration Points

Autoconf/libtool macros generate this script and embed default and tagged configurations. The companion M4 files, including `ltgcc.m4`, feed the tag blocks and compiler/linker variables consumed by `func_enable_tag` and `func_infer_tag`.

Build systems integrate by invoking this script through generated Makefiles for object compilation, library linking, program wrapping, installation, cleanup, and test execution. Its outputs are consumed by later libtool invocations: `.lo` files point to PIC/non-PIC objects, `.la` files describe shared/static library names and dependencies, and wrappers locate uninstalled executables and libraries.

Platform loaders are another integration point. The script maps libtool concepts to `LD_LIBRARY_PATH`-style variables, hardcoded rpaths, Windows `PATH` DLL search behavior, import libraries, Cygwin/MinGW wrapper executables, Darwin multi-architecture archives, and platform-specific postinstall commands.

## Risks

The script relies heavily on shell `eval`, sourced metadata files, and configured command templates. Incorrect quoting, malformed generated `.la`/`.lo` files, unexpected filenames, or untrusted metadata can change executed commands.

Mode behavior is platform-sensitive. Hardcode policy, rpath handling, import library detection, DLL search paths, Darwin fat archive extraction, and static-vs-shared fallback decisions can produce different results across hosts. Small changes in host matching or configured variables can break only one target family.

The link mode has many coupled state variables, including `deplibs`, `dependency_libs`, `compile_deplibs`, `finalize_deplibs`, `rpath`, `xrpath`, `notinst_deplibs`, `need_relink`, `build_libtool_libs`, and `build_old_libs`. Reordering or narrowing logic can silently affect dependency propagation or installation-time relinking.

Concurrent builds are partly handled with lock files, but some compiler modes and archive extraction paths still depend on lock behavior and basename conflict handling. Archives with duplicate object basenames are explicitly risky and require copying or fatal errors.

Wrapper generation is sensitive to path conversion and executable naming. Cygwin/MinGW paths, `.exe` suffix handling, `PATH` updates, and generated C wrapper source must stay consistent with the shell wrapper dumped for install/execute mode.

## Test/Build Signals

Useful direct signals include `libtool --version`, `libtool --features`, `libtool --config`, and mode-specific `--help` output from a generated script. `--dry-run` mode is valuable for checking command construction without mutating outputs.

Compile signals include successful `.lo` generation, correct placement of PIC objects under `$objdir`, correct non-PIC object generation when static libraries are enabled, and no stale lock-file failures during parallel builds.

Link signals include successful creation of `.la` files, shared objects, static archives, wrapper programs, import libraries where required, and generated symbol objects for `-dlpreopen`. The generated `.la` metadata should contain coherent `dlname`, `library_names`, `old_library`, `dependency_libs`, `installed`, and `libdir` values.

Install and execute signals include successful relinking when `relink_command` is present, correct installation of real libraries and symlinks, postinstall/finish command success, wrapper execution of uninstalled programs, and correct runtime library path behavior on the target host.

Clean/uninstall signals include removal of associated generated files for `.la`, `.lo`, wrappers, static archives, shared libraries, symbol objects, and object directories without deleting unrelated files.
