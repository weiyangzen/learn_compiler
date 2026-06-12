# Research: sources/meson/mesonbuild/scripts/rc.py

## Purpose
Wraps Microsoft's `rc.exe` resource compiler while first invoking `cl.exe /showIncludes` to expose included resource dependencies.

## Important APIs/Data Structures
The parser accepts optional `--rc` and `--cl` overrides and leaves the rest as resource compiler args. `run(args)` returns the final `rc.exe` exit code.

## Control Flow
`run()` locates `rc.exe` and `cl.exe`, derives the target from the last resource argument, extracts `/I` or `-I` include args, runs the preprocessor with `/showIncludes`, then runs `rc` with the original args.

## Dependencies
Depends on Windows SDK/MSVC tools `rc.exe` and `cl.exe`, plus `shutil.which` and `subprocess`.

## Integration Points
Used by Meson-generated Windows resource build rules so dependency scanners can see included `.rc` files while preserving normal resource compilation.

## Risks
The target is assumed to be the last unknown argument. Preprocessor failure is only warned about; rc still runs. Include-arg detection is minimal and may miss separated include forms.

## Test/Build Signals
Successful builds produce resource outputs and dependency scanner include output. Tests should cover missing tools, explicit tool paths, preprocessor failure continuation, and include arg propagation.
