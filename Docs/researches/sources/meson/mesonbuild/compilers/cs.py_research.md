# Research: sources/meson/mesonbuild/compilers/cs.py

## Purpose
`cs.py` implements Meson's C# compiler abstraction for Mono `mcs`-style compilers and Visual Studio `csc`. It provides common C# compile/link flags, optimization/debug options, dependency filtering, response-file syntax selection, and sanity checking.

## Important APIs/Data Structures
- `cs_optimization_args` maps Meson optimization levels to C# compiler optimization switches.
- `CsCompiler` is the shared C# base class. It inherits `BasicLinkerIsCompilerMixin` because the compiler driver also performs linking.
- `MonoCompiler` sets `id = 'mono'`, uses `mono` as the runtime runner, and reports GCC-style response-file syntax.
- `VisualStudioCsCompiler` sets `id = 'csc'`, customizes debug symbol format outside Windows, and reports MSVC-style response-file syntax.

## Control Flow
`CsCompiler` construction passes no ccache list to `Compiler`, stores the compiler executable and version, and optionally records a runner. Common argument methods emit `/nologo`, `-out:<file>`, `-r:<assembly>`, `-warnaserror`, `-debug`, and optimization flags.

Sanity checking uses a minimal `public class Sanity` program with an empty `Main`. When running the sanity executable, `_sanity_check_run_with_exe_wrapper()` prepends the configured runner, so Mono-built executables run through `mono` while other C# compilers use the default base behavior.

Dependency compile arguments are filtered: historical behavior ignored compile args, and the current implementation accepts non-include arguments while dropping `-I...` values that some pkg-config files provide but C# compilers do not accept.

Path normalization rewrites `-L` and `-lib:` arguments relative to the build directory. C# does not use PIC or precompiled-header arguments and does not require a separate static linker.

## Dependencies
- Shared `Compiler` base behavior from `compilers.py`.
- `BasicLinkerIsCompilerMixin` for compiler-as-linker integration.
- `RSPFileSyntax` to select GCC or MSVC response-file format.
- Meson dependency objects, environment, machine choice, `os.path`, and `textwrap`.

## Integration Points
- Meson compiler detection chooses `MonoCompiler` or `VisualStudioCsCompiler` and records the correct response-file syntax for generated build rules.
- Build targets call `get_link_args()` for assembly references and `get_output_args()` for executable/library outputs.
- Dependency objects can contribute usable C# compile arguments after include flags are filtered.
- Mono runtime integration is encoded as a compiler runner rather than as a normal cross executable wrapper.

## Risks
- C# command-line syntax is not identical across Mono and Roslyn/csc; shared base flags need compatibility review before changes.
- Filtering only `-I` arguments preserves backward compatibility but may still pass other native C/C++ pkg-config flags that C# compilers reject.
- `compute_parameters_with_absolute_paths()` mutates the input list in place, so callers must not reuse it expecting relative paths.
- Visual Studio debug behavior differs by host OS; `-debug:portable` is used off Windows and could be sensitive to compiler version.

## Test/Build Signals
- Sanity checks should compile and run the minimal `Sanity.Main` program for Mono and csc.
- Build tests should verify assembly references, output naming, warnings-as-errors, debug symbols, and optimization levels.
- Response-file tests should confirm Mono uses GCC syntax and csc uses MSVC syntax.
- Dependency tests should ensure `-I` flags are filtered while valid reference/library arguments remain usable.
