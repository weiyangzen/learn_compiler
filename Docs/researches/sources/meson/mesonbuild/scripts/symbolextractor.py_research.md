# Research: sources/meson/mesonbuild/scripts/symbolextractor.py

## Purpose
Extracts ABI-relevant shared-library symbols into a file so Meson can avoid unnecessary relinks when a dependency's ABI has not changed.

## Important APIs/Data Structures
`gen_symbols(libfilename, impfilename, outfilename, cross_host)` dispatches by platform. Platform functions include `gnu_syms`, `osx_syms`, `windows_syms`, `cygwin_syms`, and others. `write_if_changed()` preserves output mtime when symbols are unchanged. `TOOL_WARNING_FILE` suppresses repeated tool warnings.

## Control Flow
`run()` parses paths, sets the warning sentinel under `meson-private`, and calls `gen_symbols`. Each platform extracts a SONAME or DLL name plus exported symbols using external tools. If unsupported or tools fail, it writes a dummy symbols file so relinking conservatively always happens.

## Dependencies
Uses Meson platform predicates, `mlog`, and `Popen_safe`. External tools include `readelf`, `nm`, `otool`, `dlltool`, `lib`, `llvm-lib`, `dumpbin`, `llvm-nm`, and `listomf`.

## Integration Points
Used by backend link-dependency tracking for shared libraries and import libraries across Unix, macOS, Windows, Cygwin, OS/2, and cross builds.

## Risks
Tool output parsing is platform-specific and brittle. Missing tools silently degrade to always relinking after one warning. Cross builds are mostly conservative except Windows import libraries.

## Test/Build Signals
Signals include stable symbol files when ABI is unchanged and relink-triggering changes when exported symbols or data sizes change. Tests should mock tool output for every platform branch and verify warning suppression.
