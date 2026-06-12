# Research: sources/make/src/read.c

## Purpose

`read.c` is GNU Make's makefile reader and parser. It reads top-level, `MAKEFILES`, included, loaded, and eval-buffer makefile text; parses variables, directives, rules, static pattern rules, grouped targets, recipes, conditionals, include paths, and filename lists; and records the resulting targets, prerequisites, commands, and special-target state into the global make database.

## Important APIs/Data Structures

- `struct ebuffer` tracks the active input source, backing buffer, stream pointer, and `floc` file/line location.
- `struct vmodifiers` stores assignment modifiers such as `override`, `private`, `export`, `define`, and `undefine`.
- `enum make_word_type` classifies parsed makefile tokens: words, variable-bearing words, rule separators, grouped separators, and semicolons.
- `struct conditionals` maintains nested conditional state with `ignoring` and `seen_else` stacks.
- Public entry points include `read_all_makefiles()`, `eval_buffer()`, `construct_include_path()`, `tilde_expand()`, `parse_file_seq()`, `find_percent()`, and `find_percent_cached()`.
- Core internal helpers include `eval_makefile()`, `eval()`, `parse_var_assignment()`, `do_define()`, `do_undefine()`, `conditional_line()`, `record_target_var()`, `record_files()`, `readline()`, `readstring()`, and unquote helpers.

## Control Flow

`read_all_makefiles()` initializes `MAKEFILE_LIST`, reads files from the `MAKEFILES` variable, then reads `-f` makefiles or default makefile names. Each file goes through `eval_makefile()`, which opens the file, searches include directories when appropriate, creates or reuses a `goaldep`, appends to `MAKEFILE_LIST`, and calls `eval()`.

`eval()` loops over logical lines from `readline()`. It first handles recipe lines when a rule context is active, then collapses continuations, strips comments, detects variable assignments and directives, updates conditional state, handles `export`, `vpath`, `include`, and `load`, and finally parses target/rule syntax. Pending rule data is flushed through the `record_waiting_files()` macro into `record_files()` whenever a new top-level construct begins or EOF is reached.

`record_files()` converts parsed rule text into command structures and dependency chains. Pattern targets call `create_pattern_rule()`. Ordinary targets are entered into the file database, with single-colon rules merged and double-colon rules kept as separate file entries. Static pattern rules compute stems before entering prerequisites. Grouped targets populate each peer target's `also_make` list.

## Dependencies

This file includes and depends on `commands.h`, `debug.h`, `dep.h`, `filedef.h`, `hash.h`, `job.h`, `os.h`, `rule.h`, `variable.h`, and `warning.h`. It calls variable expansion/definition APIs, file database APIs, dependency parsers/allocators, implicit-rule registration from `rule.c`, VPATH construction, dynamic object loading, glob/archive support, and platform-specific tilde/user lookup code.

## Integration Points

- Parser output feeds the file database consumed by `remake.c`.
- Pattern-rule definitions are passed to `create_pattern_rule()` in `rule.c`.
- `.POSIX`, `.SECONDEXPANSION`, `.ONESHELL`, `.SUFFIXES`, `.DEFAULT_GOAL`, and `.WAIT` affect global parser/build behavior.
- Included and loaded makefiles are added to `read_files` so `update_goal_chain()` can rebuild them later.
- `parse_file_seq()` is a shared filename/prerequisite parser via macros such as `PARSE_FILE_SEQ` and `PARSE_SIMPLE_SEQ`.

## Risks

- The parser mutates buffers in place while unquoting, expanding, and splitting; pointer offsets must be preserved carefully around `variable_buffer`.
- `record_files()` rejects late prerequisite definitions once dependencies are snapped; eval from recipes can otherwise corrupt implicit-rule state.
- Conditional parsing must avoid expanding inactive branches, including nested `define` blocks.
- Platform path syntax, archive groups, DOS drive letters, VMS separators, glob behavior, and tilde expansion create many edge cases.
- Grouped target membership and shared command pointers require care because multiple file records can reference the same recipe.

## Test/Build Signals

- Parser-focused tests should cover `include`/`-include`, nested conditionals, `define`/`endef`, target-specific variables, grouped targets, static pattern rules, escaped `%`, `.WAIT`, `.SECONDEXPANSION`, and archive-member prerequisites.
- Build signals include successful makefile parsing, expected `MAKEFILE_LIST` ordering, correct default-goal selection, and expected diagnostics for malformed separators or mixed rule forms.
- Integration tests should verify parsed rules are later rebuilt correctly by the remake engine, especially for generated include files.
