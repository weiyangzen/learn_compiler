# Research: sources/nasm/test/binexe.asm

## Purpose
Demonstration-style regression for building a DOS `.EXE` image with `exebin.mac` while using NASM binary output. It validates include handling, EXE helper macros, code/data emission, and stack/header layout.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%include`, `section`, `db`; instructions/macros invoked: `mov`, `int`, `exe_begin`, `exe_stack`, `exe_end`; labels/symbols: `hello`; sections/segments: `.text`, `.data`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -obinexe.exe -i../misc/` -> `stdout stderr binexe.exe`; `optimized` with `-Ox -fbin -obinexe.exe -i../misc/` -> `stdout stderr binexe.exe`; related selected file(s): ../misc/exebin.mac include package; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -obinexe.exe -i../misc/; Files=stdout , Testname=optimized;   Arguments=-Ox -fbin -obinexe.exe -i../misc/; Files=stdout , Demonstration of how to write an entire .EXE format program by using.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `binexe.exe`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 35; byte count: 785; test/build metadata: `unoptimized` with `-O0 -fbin -obinexe.exe -i../misc/` -> `stdout stderr binexe.exe`; `optimized` with `-Ox -fbin -obinexe.exe -i../misc/` -> `stdout stderr binexe.exe`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
