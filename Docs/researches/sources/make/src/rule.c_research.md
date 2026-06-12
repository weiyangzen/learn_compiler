# Research: sources/make/src/rule.c

## Purpose

`rule.c` manages GNU Make implicit pattern rules and conversion from old suffix rules. It creates, deduplicates, snapshots, prints, and frees pattern-rule records used later by the implicit-rule search engine.

## Important APIs/Data Structures

- Global rule chain state: `pattern_rules`, `last_pattern_rule`, and `num_pattern_rules`.
- Search-limit globals: `max_pattern_targets`, `max_pattern_deps`, and `max_pattern_dep_length`.
- `suffix_file` points at the `.SUFFIXES` file entry used to discover suffix rules.
- Public functions include `get_rule_defn()`, `snap_implicit_rules()`, `convert_to_pattern()`, `install_pattern_rule()`, `create_pattern_rule()`, and `print_rule_data_base()`.
- Internal helpers include `convert_suffix_rule()`, `new_pattern_rule()`, `freerule()`, and `print_rule()`.

## Control Flow

Default implicit rules are installed with `install_pattern_rule()`, while parsed makefile pattern rules call `create_pattern_rule()`. Both build `struct rule` instances and pass them to `new_pattern_rule()`, which searches for identical target/dependency combinations. Existing rules are preserved unless override is requested, in which case the old rule is removed and the new rule is appended so ordering remains meaningful.

`convert_to_pattern()` walks `.SUFFIXES`, creates match-blocking null rules, detects one-suffix and two-suffix rules in the file database, warns or skips suffix rules with prerequisites depending on POSIX mode, and converts valid suffix rules into equivalent pattern rules through `convert_suffix_rule()`.

After makefiles are read, `snap_implicit_rules()` computes max counts and lengths needed by implicit search, marks subdirectory prerequisites that reside in nonexistent directories, and appends global `.EXTRA_PREREQS` copies to each rule.

## Dependencies

This file includes `rule.h`, `commands.h`, `dep.h`, `filedef.h`, `job.h`, and `variable.h`. It depends on string caching, dependency allocation/copy/free helpers, file lookup, directory existence checks, variable expansion for `.EXTRA_PREREQS`, command printing, and global parser flags such as `second_expansion` and `posix_pedantic`.

## Integration Points

- `read.c` calls `create_pattern_rule()` for parsed implicit rules and relies on `find_percent_cached()` before passing target percent pointers.
- The implicit-rule search engine consumes the `pattern_rules` chain and the max-pattern globals computed here.
- `.SUFFIXES` file entries created by the parser are converted here before implicit search.
- `print_rule_data_base()` contributes to make database dump output.

## Risks

- `freerule()` intentionally does not free `cmds` because command structures can be shared by suffix and file entries.
- Duplicate-rule detection compares target and dependency sets but command replacement depends entirely on the override argument.
- `snap_implicit_rules()` mutates dependency flags and appends extra prereqs, so calling it at the wrong time can affect later parser additions.
- Pattern suffix pointers are incremented past `%`; callers must provide valid percent pointers.
- Suffix-rule conversion preserves compatibility behavior outside POSIX mode, including warnings for ignored prerequisites.

## Test/Build Signals

- Tests should cover explicit pattern rules, duplicate override behavior, suffix-to-pattern conversion, `.SUFFIXES` clearing, `.EXTRA_PREREQS`, terminal double-colon pattern rules, and POSIX suffix prerequisite handling.
- Database dump output should show expected implicit rules and terminal counts.
- Implicit-rule search tests should verify max dependency/target metadata is sufficient and no stale rule remains after replacement.
