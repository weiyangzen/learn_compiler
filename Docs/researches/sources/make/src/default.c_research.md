# Research: sources/make/src/default.c

## Purpose

`default.c` defines GNU Make's built-in suffix list, built-in suffix rules, built-in pattern rules, terminal rules, and default variables. It installs this default database during startup unless command-line or configuration flags disable built-in rules or variables.

## Important APIs/Data Structures

- `default_suffixes` is the built-in `.SUFFIXES` value, with platform-specific variants.
- `default_pattern_rules` and `default_terminal_rules` are arrays of `struct pspec` used by implicit rule installation.
- `default_suffix_rules` is a flat string-pair table of suffix target names and recipe text.
- `default_variables` is a flat string-pair table of variable names and default values.
- `set_default_suffixes(void)` creates the `.SUFFIXES` file entry and its prerequisites.
- `install_default_suffix_rules(void)` creates built-in suffix-rule targets with `struct commands`.
- `install_default_implicit_rules(void)` installs pattern and terminal rules through `install_pattern_rule`.
- `define_default_variables(void)` and `undefine_default_variables(void)` manage default variable definitions.

## Control Flow

Startup first creates `.SUFFIXES`. If built-in rules are disabled, `.SUFFIXES` is set to empty; otherwise the default suffix string is parsed into prerequisites, those files are marked built-in, and the `SUFFIXES` variable is defined.

Suffix rules are installed before makefiles are read so user rules can interact with them correctly. For each suffix-rule pair, the target is entered into the file database and a built-in `struct commands` is attached only if the user has not already supplied commands. Pattern and terminal rules are installed later by iterating `struct pspec` arrays. Default variables are defined with origin `o_default`, and can be removed by iterating the same table.

## Dependencies

This file depends on `commands.h`, `dep.h`, `filedef.h`, `job.h`, `rule.h`, and `variable.h`. It uses `enter_file`, `enter_prereqs`, `PARSE_SIMPLE_SEQ`, `install_pattern_rule`, `define_variable`, `define_variable_cname`, and `undefine_variable_global`. It is heavily conditioned by platform macros such as `MK_OS_VMS`, `MK_OS_DOS`, `MK_OS_OS2`, `MK_OS_W32`, Apple, Cygwin, AIX, and compile-time feature flags.

## Integration Points

The installed suffix and pattern rules feed the implicit rule search declared in `filedef.h` and implemented elsewhere. Built-in suffix-rule commands use `struct commands` from `commands.h`, and later command execution follows the same path as user recipes. Default variables supply compiler, linker, archive, lex/yacc, TeX, SCCS/RCS, and library-pattern settings used by the built-in recipes.

## Risks

The file is table-heavy and platform-sensitive. Small changes can alter long-standing GNU Make compatibility, especially default compiler names, output options, case-insensitive filesystem behavior, and VMS/DOS command syntax. Built-in recipes use automatic variables and function expansions, so table strings must remain valid make syntax. The suffix-rule installer intentionally avoids overriding existing commands; changing that behavior would break user precedence.

## Test/Build Signals

Relevant signals include default implicit-rule tests, `-r`/`--no-builtin-rules`, `-R`/`--no-builtin-variables`, database print output, suffix-rule compatibility, platform-specific built-in variable tests, and implicit compilation/linking smoke tests for common source extensions. Cross-platform builds are important because most data tables are conditional.
