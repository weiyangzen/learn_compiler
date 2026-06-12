# Research: sources/uclibc-ng/extra/config/zconf.l

## Purpose
This flex scanner tokenizes Kconfig input for `zconf.y`. It handles command/parameter contexts, quoted strings, help text indentation, comments, line tracking, nested `source` includes, and current file names for diagnostics.

## Important APIs/Data Structures
Scanner states are `COMMAND`, `PARAM`, `STRING`, `and HELP. current_pos records the file and line for parser diagnostics. struct buffer stores nested flex buffer state for sourced files. The dynamic text buffer is managed by new_string`, `append_string`, `and alloc_string`.

Exported scanner helpers include `zconf_starthelp`, `zconf_initscan`, `zconf_nextfile`, `zconf_lineno`, `and zconf_curname. zconf_fopen searches the current directory and then $(srctree)` for relative paths.

## Control Flow
At line start, the scanner enters `COMMAND`, classifies command words through `kconf_id_lookup`, and then switches to `PARAM`. Parameter mode returns expression operators, words, quoted strings, and command parameters such as `on`. Quoted string mode accumulates escaped characters until the matching quote. Help mode preserves relative indentation, emits a single `T_HELPTEXT`, and exits when indentation drops or EOF arrives.

Nested files are handled by saving the current flex buffer, opening the new file, pushing a new `struct buffer`, and linking the new `struct file` to its parent. EOF pops the buffer stack or terminates scanning at the top level.

## Dependencies
The scanner depends on `lkc.h`, `token/value definitions from zconf.y`, `the gperf keyword lookup`, `file_lookup from util.c`, `and global current_file. It also uses the SRCTREE` environment variable for source-tree fallback.

## Integration Points
`zconf.y` calls `zconf_initscan` from `conf_parse` and `zconf_starthelp` when reducing a `help` statement. The `source` grammar action invokes `zconf_nextfile`. Parser diagnostics call `zconf_lineno` and `zconf_curname` to report the saved command position rather than the current scanner cursor.

## Risks
The scanner uses fixed path buffers and `sprintf` for `srctree` fallback. Recursive include detection walks parent links and must stay correct as files are pushed and popped. Multi-line strings are explicitly unsupported and only warn. Help parsing depends on indentation, so whitespace changes can alter captured help content.

## Test/Build Signals
Build signals are successful flex generation or use of `zconf.lex.c_shipped` and successful parser compilation. Runtime signals include correct handling of comments, continuations, nested `source` files, quoted prompts, help text blocks, and accurate file/line diagnostics for invalid Kconfig syntax.
