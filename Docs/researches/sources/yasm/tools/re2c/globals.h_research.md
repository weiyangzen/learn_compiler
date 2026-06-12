# Research: sources/yasm/tools/re2c/globals.h

## Purpose
`globals.h` declares process-wide configuration and state shared by the embedded re2c parser, scanner, DFA builder, and code emitter.

## Important APIs/Data Structures
- File/output globals: `fileName`, `outputFileName`, `oline`.
- Generation flags: `sFlag`, `bFlag`, `dFlag`, `iFlag`, `bUsedYYAccept`, `vFillIndexes`.
- Fill/label state: `maxFill`, `vUsedLabels`, `vUsedLabelAlloc`.
- Translation tables: `asc2ebc`, `ebc2asc`, `xlat`, `talx`.
- `mystrdup()` is declared for shared filename copying.

## Control Flow
The header itself has no runtime flow. `main.c` initializes most variables, `translate.c` defines translation tables, and other modules read/update them during parsing and emission.

## Dependencies
It is included by nearly every re2c C file. It assumes `basics.h` or another included header supplies `PACKAGE_VERSION` where needed, and that translation arrays are defined by `translate.c`.

## Integration Points
This is the shared configuration surface for command-line options and code-generation side effects. `scanner.c`, `parser.c`, `actions.c`, `dfa.c`, and `code.c` all coordinate through it.

## Risks
Global mutable state makes multiple re2c runs in one process or concurrent use unsafe. Option interactions such as `-b` implying `-s` and `-f` restricting multiple blocks depend on disciplined updates across modules.

## Test/Build Signals
Build linkage validates that every extern has a definition. Runtime tests should cover each command-line flag because most are consumed indirectly through these globals.
