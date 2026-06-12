# Research: sources/pahole/fullcircle

## Purpose
`fullcircle` is a shell validation script for type-information round trips. It uses `pfunct` to generate compilable C from an object with debug/type information, recompiles that generated C, and compares the original and regenerated type information with `codiff`.

## Important APIs/Data Structures
- Command-line input: one filename containing type information.
- Environment overrides: `PFUNCT` chooses the pfunct binary and `CODIFF` chooses the codiff binary.
- Temporary files: generated C and object files are created with `mktemp` under `/tmp`.
- Derived `CFLAGS` come from `readelf -wi` by extracting compiler flags from `DW_AT_producer`.

## Control Flow
The script exits with usage if no input is supplied. It counts DWARF compile units and skips files with more than one CU. It creates temporary output paths, derives compiler flags, rejects unparseable producer strings, runs `pfunct --compile`, compiles with `gcc -c -g`, runs `codiff -q -s`, removes temporary files, and exits successfully.

## Dependencies
It depends on Bash, `readelf`, `grep`, `wc`, `sed`, `mktemp`, `gcc`, `pfunct`, and `codiff`. It also assumes DWARF producer strings with compiler flags similar to GCC output on Red Hat/Fedora/CentOS.

## Integration Points
This is a regression/validation utility for the pahole tool family. It complements type emitters and diff tooling by checking that emitted source can be compiled back into equivalent type metadata.

## Risks
The CFLAGS extraction is heuristic and distribution/compiler specific. The script exits early for multi-CU inputs, so it silently avoids a large class of binaries. Temporary files are removed only at the normal end, not through a trap, so interruptions can leave files behind.

## Test/Build Signals
A successful run requires `pfunct`, `gcc`, and `codiff` to complete and `codiff -q -s` to accept the regenerated object. Useful tests include single-CU C objects, producer strings that do not match the sed expression, and missing external tools.
