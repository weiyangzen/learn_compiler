# Research: sources/pahole/pglobal.c

## Purpose
`pglobal.c` implements `pglobal`, a command that prints externally visible global variables or functions from debug information. It groups same-named globals across CUs and emits one declaration/prototype plus counts or repeated entries.

## Important APIs/Data Structures
The file defines `struct extvar` and `struct extfun`, each holding a name, original dwarves object pointer, CU pointer, and a linked-list `next` for duplicates. A global `void *tree` stores entries through the C library `tsearch()` binary tree API. `struct conf_fprintf conf` enables stats formatting, and `struct conf_load conf_load` supplies the shared loader configuration.

## Control Flow
`main()` parses `-v/--variables`, `-f/--functions`, `-F/--format_path`, and `-V/--verbose`, initializes dwarves, loads all requested files, then either walks variables or functions. `cu_extvar_iterator()` collects `var->external` variables with `extvar__add()`. `cu_extfun_iterator()` collects `pos->external` functions with `extfun__add()`. `twalk()` then calls either `declaration_action__walk()` or `function_action__walk()` to print sorted output, and `tdestroy()` frees tree nodes.

## Dependencies
The implementation depends on `argp`, `search.h` tree routines, libc allocation/string APIs, and dwarves headers `dwarves.h` and `dutil.h`. It calls shared dwarves formatters such as `tag__fprintf()`, `variable__name()`, `function__name()`, `cu__for_each_variable()`, and `cu__for_each_function()`.

## Integration Points
The command is packaged by the listed RPM spec. Its `-F` format-path option lets it integrate with whichever debug format the shared loader supports, including BTF where available. It uses the same version hook and cacheline-size resolver as other pahole front ends.

## Risks
Only one global tree is used for both variables and functions, so the command relies on choosing one mode per process. Duplicate handling for variables prefers definitions over declarations, but function duplicates are simply chained. If neither `-v` nor `-f` is supplied, the program loads files and exits successfully without printing useful output. `verbose` is parsed but not used in this file.

## Test/Build Signals
A smoke test is `pglobal -v -F dwarf FILE` or `pglobal -f -F dwarf FILE`, expecting sorted declarations/prototypes. Build health depends on availability of GNU/POSIX `tsearch`, `twalk`, and `tdestroy` along with the dwarves loader and formatter APIs.
