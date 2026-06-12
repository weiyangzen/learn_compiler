# Research: sources/meson/mesonbuild/compilers/compilers.py

## Purpose
`compilers.py` is Meson's shared compiler abstraction layer. It defines language suffix metadata, source/object/library classifiers, build-option argument assembly, linker-argument wrapping styles, result containers, and the base `Compiler` contract used by language-specific compiler modules.

## Important APIs/Data Structures
- `lang_suffixes`, `SUFFIX_TO_LANG`, `all_languages`, `clib_langs`, and `clink_langs` describe known Meson languages and how they map to file suffixes and C-link-compatible linker selection.
- `is_header()`, `is_source()`, `is_object()`, `is_library()`, `is_known_suffix()`, and related cached helpers classify files by suffix.
- `CompileCheckMode` separates preprocess, compile, and link checks.
- `get_base_compile_args()` and `get_base_link_args()` translate core build options such as LTO, sanitizers, PGO, coverage, assertions, bitcode, undefined-symbol policy, and CRT selection into compiler or linker arguments.
- `RunResult` and `CompileResult` carry compiler-check and run-check outcomes, including stdout, stderr, command, return code, output path, and cache status.
- `LinkerOptionStyle`, `PrefixArgumentLinkerOptionStyle`, `SimplePrefixLinkerOptionStyle`, and `ManyInOneLinkerOptionStyle` model how compiler drivers forward arguments to their underlying linker.
- `Compiler` is the abstract base class for all language compiler implementations. It owns executable metadata, machine selection, option lookup, compile/run probes, sanity checks, dependency argument hooks, and linker delegation.

## Control Flow
Source classification is data-driven: suffix sets feed cached helper functions that normalize `mesonlib.File` objects to filenames and then inspect extensions.

Build argument assembly starts from a target, compiler or linker, and `Environment`. `get_base_compile_args()` queries coredata target options, conditionally asks the compiler for feature-specific flags, verifies sanitizer support with `has_multi_arguments()`, and returns ordered compile arguments. `get_base_link_args()` performs the analogous link path, including linker fatal warnings, ThinLTO cache setup, sanitizer validation, bitcode/as-needed selection, undefined-symbol policy, header padding, and CRT link flags.

Compiler feature checks pass through `build_wrapper_args()`, `_build_wrapper()`, `compiles()`, `links()`, `run()`, and `cached_run()`. These methods combine compiler check args, dependency args, external environment args, and caller-provided overrides. `compile()` writes string snippets to a temporary file when needed, builds a command with output and mode-specific arguments, disables ccache for generated snippets, runs the compiler with `LC_ALL=C`, and yields a `CompileResult`. `cached_compile()` keys results by executable, version, source, extra args, and mode.

`sanity_check()` writes a minimal source file, compiles it, optionally compiles a transpiled intermediate with another compiler, and then runs the result unless cross-compilation lacks an executable wrapper. Language subclasses customize filenames, source code, compile arguments, and run wrapping.

Most base `Compiler` methods either delegate to `self.linker`, return conservative defaults, or raise `EnvironmentException`/`MesonBugException` until a language-specific subclass implements the behavior.

## Dependencies
- Meson internals: `mlog`, `mesonlib`, `options`, `OptionKey`, `CompilerArgs`, coredata caches, build targets, dependencies, environment machines, and dynamic linkers.
- Python standard library: `abc`, `contextlib`, `enum`, `itertools`, `os.path`, `re`, `dataclasses`, and `functools.lru_cache`.
- Runtime integration depends on `Popen_safe_logged`, `TemporaryDirectoryWinProof`, executable wrappers for cross builds, and linker implementations that expose methods mirrored by `Compiler`.

## Integration Points
- Language modules subclass `Compiler` and override argument, sanity, option, feature-check, and linker methods.
- `build.py` and compiler detection code consume `clink_langs`, `sort_clink()`, suffix metadata, and compiler dictionaries to choose linkers and language handlers.
- Core options in `Environment.coredata` are converted here into compiler/linker flags used by target generation.
- Dependency objects feed compile and link arguments into compiler checks and target builds through `get_dependency_compile_args()` and `get_dependency_link_args()`.
- Linker objects provide most final-link behavior, including rpath, soname, PIE, sanitizer, LTO, coverage, response-file syntax, and Windows subsystem support.

## Risks
- `Compiler.compile()` and cache keys must preserve argument ordering; moving caller `extra_args` earlier can break MSVC `/link` semantics and option override behavior.
- `ManyInOneLinkerOptionStyle` must reject or fallback for separator-containing arguments, otherwise compiler drivers can split one linker argument into several.
- Suffix sets are shared by project parsing and compiler selection. Adding a language or suffix requires updating type declarations and documentation references noted in the file.
- Cross-build run checks throw `CrossNoRunException` when no executable wrapper exists; callers must distinguish "cannot run" from "compile failed."
- Base option handling silently ignores missing options in several paths for compatibility, so new option integrations need careful validation and tests for both present and absent options.
- Several base methods intentionally raise exceptions. A new compiler subclass that forgets to override a needed method will fail at configure or build generation time.

## Test/Build Signals
- Unit tests should cover suffix classification, compile-check caching, linker wrapper styles, cross-run behavior, and option-to-argument conversion.
- Integration signals include successful Meson configure sanity checks for native, cross, and transpiler-style compilers.
- Build-option tests should exercise LTO, sanitizer, coverage, PGO, assertions, bitcode, undefined-symbol policy, and CRT combinations.
- Language subclass tests should verify that inherited default exceptions are not reached for supported user-facing operations.
