# Research: sources/meson/test cases/unit/36 exe_wrapper behaviour/broken-cross.txt

## Purpose
- Provides text/configuration input for a Meson unit-test fixture.

## Important APIs/Data Structures
- Sections: `binaries`, `properties`, `host_machine`.
- Assignments: `c`, `cpp`, `ar`, `strip`, `pkg-config`, `windres`, `exe_wrapper`, `root`, `sys_root`, `system`, `cpu_family`, `cpu`, `endian`.
- Content sample: `[binaries]`; `c = '/usr/bin/x86_64-w64-mingw32-gcc'`; `cpp = '/usr/bin/x86_64-w64-mingw32-g++'`.

## Control Flow
- This file is consumed declaratively by the build/test tool that reads its format.
- There is no normal in-process control flow unless the consuming tool interprets directives.
- Order can matter for link/config formats, so preserving layout may be part of the test.

## Dependencies
- Depends on the parser for its file format.
- Integrated with adjacent Meson fixture files that reference or discover it.
- No additional source files were read to infer behavior.

## Integration Points
- Located at `sources/meson/test cases/unit/36 exe_wrapper behaviour/broken-cross.txt` and used as listed input to the fixture.
- Its contents feed cross/native configuration, CMake/pkg-config discovery, linker exports, generated assets, or install data depending on file type.
- The surrounding harness observes parser success and downstream build/test effects.

## Risks
- Syntax drift breaks the consuming parser.
- Path, variable, export, or section names may be intentionally exact for regression coverage.
- Platform-specific semantics should not be generalized without checking the fixture intent.

## Test/Build Signals
- Parser/configure signal: the consuming tool accepts the file.
- Downstream signal: generated build/link/test behavior reflects the declarations here.
- Source size signal: 20 lines.
