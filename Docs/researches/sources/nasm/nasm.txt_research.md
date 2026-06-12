# Research: sources/nasm/nasm.txt

## Purpose
AsciiDoc manpage source for the `nasm(1)` command, describing invocation, options, syntax differences, output formats, and user-visible assembler behavior.

## Important APIs/Data Structures
The "API" is command-line flags: preprocessing (`-E`, `-a`, `-D`, `-U`, `-P`), output/debug format selection (`-f`, `-F`, `-g`, `-y`), dependencies (`-M*`), warnings (`-W`, `-w`), and naming controls (`-o`, `--prefix`, `--postfix`).

## Control Flow
The document proceeds through manpage metadata, name, synopsis, description, options, syntax notes, and related material. It is declarative documentation, not executable code.

## Dependencies
Depends on AsciiDoc/manpage tooling in the documentation build. Content must track NASM frontend, preprocessor, warning, output, and debug option implementations.

## Integration Points
Published as `nasm(1)` for users and packagers. It is the primary CLI contract for the assembler.

## Risks
Documentation drift is the main risk: options or defaults can change in code without matching updates here. Some syntax explanations are summaries, not full language specification.

## Test/Build Signals
Documentation build should convert this to a manpage cleanly. CLI smoke tests should confirm listed options still exist and produce described behavior.
