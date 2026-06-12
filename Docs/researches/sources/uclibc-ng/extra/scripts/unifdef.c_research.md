# Research: sources/uclibc-ng/extra/scripts/unifdef.c

## Purpose
This is the bundled `unifdef` implementation used to remove or preserve source sections controlled by preprocessor conditionals. uClibc uses it when installing sanitized public headers.

## Important APIs/Data Structures
The major enums are `Linetype`, `Ifstate`, `Comment_state`, `and Line_state. Global arrays store symbols (symname`, `value`, `ignore)`, `parser state`, `nesting stacks`, `current line buffer`, `input/output files`, `and option flags. The core dispatch table is trans_table[IS_COUNT][LT_COUNT]`, `whose entries are state transition functions such as Ftrue`, `Dfalse`, `Pelif`, `and Melse`.

## Control Flow
`main parses options`, `populates symbol definitions`, `resolves indirect symbols`, `and calls processinout for stdin/stdout`, `explicit output`, `or in-place edits. process repeatedly calls parseline`, `dispatches the current state and line type through trans_table`, `and updates exit status if output changed. parseline identifies preprocessor directives while tracking comments and strings. ifeval`, `eval_table`, `and eval_unary` evaluate a limited preprocessor expression grammar.

## Dependencies
It depends on `unifdef.h`, `version.h`, `POSIX file APIs`, `getopt`, `stdio`, `and C preprocessor syntax. For uClibc integration it is built as a host utility used by install_headers.sh`.

## Integration Points
`install_headers.sh` invokes this binary with `-B -t -x 2 -f include/generated/unifdef_config.h` and selected `-U` flags to strip private conditionals from headers.

## Risks
The parser has fixed `MAXLINE`, `MAXDEPTH`, `and MAXSYMS limits. Multi-line or obfuscated directives can produce errors unless -e` is used. In-place editing uses temporary files and rename, so interrupted runs or filesystem errors can affect output.

## Test/Build Signals
Useful signals include host build success, `unifdef -V`, simple `-D`/`-U` filtering tests, and successful header installation without truncated output errors.
