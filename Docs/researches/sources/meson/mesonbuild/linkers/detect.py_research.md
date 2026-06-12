# Research: sources/meson/mesonbuild/linkers/detect.py

## Purpose
`detect.py` probes compiler/linker command output to select the correct Meson dynamic linker implementation. It provides default linker tool names and separate detection paths for Windows-style and Unix-like linkers.

## Important APIs/Data Structures
- `defaults` maps static-linker categories to fallback executable names such as `ar`, `lib`, `llvm-lib`, `nvlink`, `gcc-ar`, and `llvm-ar`.
- `__failed_to_detect_linker()` raises a detailed `EnvironmentException` with command, stdout, and stderr.
- `guess_win_linker()` detects LLD, clang-cl, MSVC link, Optlink, GNU coreutils `link.exe`, and linker overrides on Windows-like toolchains.
- `guess_nix_linker()` detects LLD variants, ELD, Qualcomm LLVM, GNU BFD/gold/mold, Solaris, AIX, Zig, Apple, OS/2 a.out, and OS/2 OMF linkers.

## Control Flow
Both detection functions add language arguments to the environment, build probe arguments, apply external link args, honor `<language>_ld` binary overrides, run the compiler/linker probe, inspect stdout/stderr signatures, and instantiate a concrete linker class from `linkers.py`.

The Windows path chooses response-file syntax based on invocation style and compiler argument syntax, probes with `/logo --version`, and treats direct linker overrides specially. The Unix-like path probes `--version`, sometimes follows up with `-v`, and uses platform-specific stderr/stdout markers to distinguish linkers.

## Dependencies
- `RSPFileSyntax` from `base.py`.
- `mlog`, `Popen_safe`, `Popen_safe_logged`, `join_args`, `search_version`, and `EnvironmentException` from Meson utilities.
- Environment, compiler, machine choice, and option store APIs.
- Concrete linker classes imported lazily from `.linkers`.
- `re` and `shlex` for output parsing.

## Integration Points
- Compiler detection calls these helpers to assign a dynamic linker to compiler instances.
- Cross files and native files can override linker selection through `<language>_ld` entries.
- External link args and OS-specific options influence probe commands.
- Build backends depend on the resulting linker class for command-line generation.

## Risks
- Detection is string-signature based and can break when tool output changes.
- Probe commands execute real compiler/linker programs, so environment, PATH ordering, wrappers, and cross files strongly affect results.
- Extra arguments are mutated in `guess_nix_linker()` by appending converted external link args.
- Some detection branches require fallback probes; failure to parse follow-up output causes hard detection failure.
- Wrong response-file syntax selection can break later build commands even if detection succeeds.

## Test/Build Signals
- Unit tests should mock `Popen_safe` output for each linker signature and override path.
- Integration tests should cover MSVC/lld-link, clang-cl, GNU ld, gold, mold, Apple ld, Solaris/AIX, Zig, and OS/2 paths where available.
- Failure tests should assert the diagnostic includes the full probe command, stdout, and stderr.
