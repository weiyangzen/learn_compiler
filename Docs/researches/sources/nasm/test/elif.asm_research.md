# Research: sources/nasm/test/elif.asm

## Purpose
Preprocessor `%elif` regression in 16-bit OBJ output. It uses DOS interrupt macros and conditional string selection to verify `%if`/`%elif`/`%else` control flow.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%macro`, `%ifnid`, `section`, `%%str_to_print:db`, `%else`, `%endif`, `%endmacro`, `%if`, `%elif`, `%error`, `org`, `db`; instructions/macros invoked: `mov`, `int`, `dosexit`, `dosprintmsg`; labels/symbols: `predefined_str`; sections/segments: `.data`, `.text`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fobj -oelif.obj` -> `stdout stderr elif.obj`; `optimized` with `-Ox -fobj -oelif.obj` -> `stdout stderr elif.obj`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fobj -oelif.obj; Files=stdout stderr elif.o, Testname=optimized;   Arguments=-Ox -fobj -oelif.obj; Files=stdout stderr elif.o, use short-form return 0 exit.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `obj`, `elif.obj`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 39; byte count: 744; test/build metadata: `unoptimized` with `-O0 -fobj -oelif.obj` -> `stdout stderr elif.obj`; `optimized` with `-Ox -fobj -oelif.obj` -> `stdout stderr elif.obj`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
