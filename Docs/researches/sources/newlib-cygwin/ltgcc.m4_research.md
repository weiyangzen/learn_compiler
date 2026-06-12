# Research: sources/newlib-cygwin/ltgcc.m4

## Purpose

`ltgcc.m4` defines the libtool Autoconf macro `_LT_LANG_GCJ_CONFIG([TAG])`, the language-tag configuration hook for the GNU Java Compiler. In this tree it is locally adjusted to run its probe programs as C sources instead of Java sources, because the build cannot link Java programs until libjava has already been built.

The macro prepares the compiler, object, archive, PIC, linker, and hardcode settings that `_LT_CONFIG` later writes into the generated `libtool` script for the selected tag. Its scope is narrow: it does not implement build actions itself, but it controls what the generated libtool driver believes about GCJ-like compiler behavior.

## Important APIs/Data Structures

- `_LT_LANG_GCJ_CONFIG([TAG])`: Autoconf macro entry point. It configures the tagged libtool compiler variables for GCJ.
- `AC_REQUIRE([LT_PROG_GCJ])`: Ensures the GCJ probe macro has already run before this configuration block.
- `AC_LANG_SAVE` / `AC_LANG_RESTORE`: Save and restore the active Autoconf language while the macro temporarily substitutes C-style probe setup.
- `ac_ext=c`: Forces test source extension selection to C.
- `objext=o` and `_LT_TAGVAR(objext, $1)=$objext`: Establish the object suffix for the tag.
- `lt_simple_compile_test_code` and `lt_simple_link_test_code`: Minimal C snippets used by libtool compiler and linker probes.
- `_LT_TAG_COMPILER`: Ensures `$CC` is populated for tagged configurations, because `ltmain.sh` relies on `$CC` for tag-specific compiler state.
- `GCC=yes`, `compiler=$CC`, `_LT_TAGVAR(compiler, $1)=$CC`: Treat the selected compiler as GCC-like and record it in the tagged configuration.
- `_LT_TAGVAR(archive_cmds_need_lc, $1)=no`: Records that this compiler family does not need libtool to force `-lc` into archive link commands.
- `_LT_TAGVAR(old_archive_cmds, $1)=$old_archive_cmds`: Carries static archive creation commands into the tag.

## Control Flow

The macro first requires GCJ discovery, saves the current Autoconf language, and rewrites the probe environment to use C inputs. It sets the source extension, object extension, and simple compile/link test bodies.

It then initializes compiler state for libtool tags, captures compiler and linker boilerplate output, and records `$CC` as the tagged compiler. The body deliberately sets `GCC=yes`, reflecting the GCJ/GCC family expectations used by downstream libtool macros.

If a compiler is available, the macro runs a fixed sequence of libtool setup macros:

- `_LT_COMPILER_NO_RTTI($1)`
- `_LT_COMPILER_PIC($1)`
- `_LT_COMPILER_C_O($1)`
- `_LT_COMPILER_FILE_LOCKS($1)`
- `_LT_LINKER_SHLIBS($1)`
- `_LT_LINKER_HARDCODE_LIBPATH($1)`
- `_LT_CONFIG($1)`

The source comments warn that these macros share unencapsulated state and must not be reordered casually. At the end, `_LT_TAGVAR(compiler, $1)` is reset to `${GCJ-gcj}`, and the previous Autoconf language is restored.

## Dependencies

This macro depends on the broader GNU libtool M4 macro set. It calls several `_LT_*` macros that are not defined in this file and expects variables such as `CC`, `GCJ`, `old_archive_cmds`, and tag-specific `_LT_TAGVAR` storage to be available from the surrounding libtool/autoconf environment.

It also depends on Autoconf primitives such as `AC_DEFUN`, `AC_REQUIRE`, `AC_LANG_SAVE`, and `AC_LANG_RESTORE`. The generated output integrates with `ltmain.sh` by supplying tag configuration variables consumed at libtool runtime.

## Integration Points

The primary integration point is configure-time generation of the project `libtool` script. `_LT_CONFIG($1)` serializes the computed tag variables, which `ltmain.sh` later loads when users pass `--tag` or when it infers a tag from the compiler command.

The macro is specifically tied to Java/libjava bootstrapping: it configures GCJ support without requiring working Java linking during configure probes. This matters for GCC/newlib-style staged builds where libjava is part of the product being built rather than an existing prerequisite.

## Risks

The largest risk is state coupling. The macro comments explicitly state that the nested libtool macros are not encapsulated, so changing their order can silently corrupt compiler, PIC, linker, or archive command detection.

The C-probe substitution is intentional but unusual for a GCJ tag. If future libtool macros assume Java-specific compilation behavior during this phase, this local override could mask a real GCJ issue or produce configuration values that only match C compiler behavior.

The macro temporarily records `$CC` as the compiler and later resets the tagged compiler to `${GCJ-gcj}`. Consumers must understand that setup probes and final tagged compiler naming are not identical. Incorrect surrounding variables could lead to a tag that probes with one compiler but emits another.

## Test/Build Signals

Useful signals are configure and libtool-generation behavior rather than direct unit tests. A successful run should generate a `libtool` script with a valid GCJ tag configuration, no libtool macro version mismatch, and usable archive/PIC/link variables.

Build signals include successful libjava/newlib staged configuration, successful GCJ-tagged libtool compile/link invocations, and absence of failures in `_LT_COMPILER_PIC`, `_LT_COMPILER_C_O`, `_LT_LINKER_SHLIBS`, and `_LT_LINKER_HARDCODE_LIBPATH` probes. Regressions would likely surface as configure failures, missing `--tag=GCJ` configuration, or libtool refusing to infer/use the GCJ tag.
