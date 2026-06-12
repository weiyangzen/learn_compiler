# Research: sources/newlib-cygwin/winsup/cygwin/scripts/analyze_sigfe

## Purpose
This Perl script audits `cygwin.din` `SIGFE`/`NOSIGFE` annotations against a disassembled `new-cygwin1.dll`. It identifies exported functions that call kernel-style entry points, either directly or transitively, and warns when the `.din` signal front-end marker does not match the discovered call graph.

## Important APIs/Data Structures
- `%funcs` maps function names to called functions and a synthetic `-uses_kernel` marker.
- `$v` from `perl -s` enables verbose call graph printing.
- `star($)` marks functions that use a kernel call path.
- Reads disassembly from stdin and opens `cygwin.din` from the current working directory.

## Control Flow
The script scans disassembly lines for function labels at Cygwin DLL addresses, records each `call` target, and propagates `-uses_kernel` backward to callers when the target resembles a Windows API symbol or was already marked. In verbose mode it prints every function and callees. It then reads `cygwin.din`, skips metadata/data exports, extracts each exported function and trailing marker, and warns if the inferred kernel use does not match the `SIGFE` annotation.

## Dependencies
It depends on Perl, objdump output formatted like `objdump --disassemble --demangle new-cygwin1.dll`, and a local `cygwin.din`. The regular expressions encode Cygwin DLL address and symbol formatting assumptions.

## Integration Points
The script is a build-maintenance/checking helper for the export definition flow handled by `gendef`. It validates whether exported functions should go through generated signal front-end wrappers.

## Risks
The analysis is explicitly crude. It can miss indirect calls, optimized tail calls, changed objdump syntax, alternate DLL base addresses, or demangled names that violate the regex assumptions. The propagation step is global and approximate, so warnings require human review before mass editing `cygwin.din`.

## Test/Build Signals
Useful signals are deterministic warnings on known disassembly fixtures, successful parsing of current `cygwin.din`, and verbose output that marks expected kernel-call transitive callers. Build integration should treat output as advisory unless a higher-level gate interprets warnings.
