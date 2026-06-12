# Research: sources/newlib-cygwin/winsup/cygwin/scripts/gendef

## Purpose
This Perl script transforms Cygwin `.din` export definitions into a linker `.def` file and a companion `sigfe.s` assembly file. It rewrites selected exports through generated signal front-end wrappers and emits architecture-specific assembly stubs for x86_64 and aarch64.

## Important APIs/Data Structures
- Options: `--cpu=<arch>` and `--output-def=<path>` are required.
- `@top` stores the header through `EXPORTS`; `@data`, `@text`, and `%sigfe` classify exports.
- `fefunc($func, $wrapper)` emits wrapper assembly for each `SIGFE` export.
- `longjmp()` emits setjmp/sigsetjmp/longjmp-related assembly for supported architecture sections.
- `cleanup(@)` strips CRs, comments, trailing whitespace, and blank lines.

## Control Flow
The script reads stdin through the `exports` line, then cleans and classifies the remaining entries. `DATA` entries are preserved as data exports. Text entries with `NOSIGFE` stay direct; entries with `SIGFE` or implicit default signal handling are rewritten to `_sigfe_*` wrapper symbols. Aliases are resolved so alias exports point at generated wrappers when needed. It writes the final `.def`, then writes `sigfe.s` by iterating sorted `%sigfe` keys and emitting one wrapper per target, with common `_sigfe` helper assembly inserted once.

## Dependencies
It depends on Perl, `Getopt::Long`, architecture-specific assembler syntax, `tlsoffsets`, Cygwin TLS layout, and the `.din` export grammar. It uses no external project scanning beyond its stdin.

## Integration Points
The generated `.def` feeds DLL export linking. `sigfe.s` integrates with signal delivery and Cygwin syscall entry/exit accounting by routing selected exports through `_sigfe` or `_sigfe_maybe`. It is checked by `analyze_sigfe`, which audits the correctness of `SIGFE` markers.

## Risks
The script embeds critical ABI assembly. Wrapper generation depends on exact symbol names, calling conventions, SEH annotations, TLS offsets, and architecture support. The aarch64 path is marked as a stub/TODO in places, so changes there are especially risky. Incorrect `.din` cleanup or alias handling can silently export the wrong symbol.

## Test/Build Signals
Build signals are a valid `.def`, a successful assembly of `sigfe.s`, and link success for `cygwin1.dll`. Additional checks should diff generated exports, run `analyze_sigfe`, and exercise signal delivery through exported functions plus `setjmp`/`longjmp` behavior on each supported CPU.
