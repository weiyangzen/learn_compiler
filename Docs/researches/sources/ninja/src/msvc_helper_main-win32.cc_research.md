# Research: sources/ninja/src/msvc_helper_main-win32.cc

## Purpose
Implements `ninja -t msvc`, a Windows helper that runs `cl.exe /showIncludes`, parses include output, and optionally writes a depfile.

## Important APIs/Data Structures
- `MSVCHelperMain` parses tool options and orchestrates execution.
- `PushPathIntoEnvironment` imports PATH from an environment block.
- `WriteDepFileOrDie` writes `<object>.d` from `CLParser::includes_`.
- `CLWrapper` executes the command; `CLParser` extracts includes.

## Control Flow
The tool handles `-e`, `-o`, `-p`, and help options, loads an environment block if requested, finds the real command after `" -- "`, runs it, optionally parses output and writes a depfile, then writes raw compiler output to stdout in binary mode.

## Dependencies
Depends on Windows CRT/API headers, `getopt.h`, `clparser.h`, `msvc_helper.h`, and `util.h`.

## Integration Points
`ninja.cc` dispatches the Windows-only `msvc` tool before manifest loading. The generated depfile feeds normal Ninja dependency loading.

## Risks
It searches the raw command line for `" -- "`, so invocation shape matters. Depfile write failures delete outputs. Binary output mode is required to avoid CRLF expansion.

## Test/Build Signals
Helper unit tests cover lower-level execution; end-to-end signals are correct `/showIncludes` filtering and depfile generation on Windows.
