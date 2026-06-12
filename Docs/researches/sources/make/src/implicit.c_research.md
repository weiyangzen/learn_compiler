# Research: sources/make/src/implicit.c

## Purpose
`implicit.c` implements GNU Make's implicit pattern rule search. It finds a rule that can remake a target with no explicit commands, expands the rule's prerequisites, recursively discovers intermediate prerequisites when needed, and mutates the target's `struct file` with commands, dependencies, stem, and multi-target metadata.

## Important APIs and Data Structures
The public entry point is `try_implicit_rule(struct file *file, unsigned int depth)`. The main internal engine is `pattern_search(struct file *file, int archive, unsigned int depth, unsigned int recursions, int allow_compat_rules)`.

`struct patdeps` stores expanded prerequisite information during a successful candidate search: name, intermediate pattern, intermediate file state, mtime behavior, automatic-variable behavior, explicitness, and `.WAIT` status. `struct tryrule` stores candidate pattern-rule metadata: the rule pointer, stem length, matched target index, stable definition order, and whether directory-prefix stripping was used.

`stemlen_compare()` sorts candidates by shortest stem and then original order.

## Control Flow
`try_implicit_rule()` first searches normally, then for archive-member rules when applicable. `pattern_search()` computes the target filename, directory prefix, and candidate rules. It scans `pattern_rules`, rejects canceled rules and recursive reuse, matches `%` targets, records candidates, and sorts them so more specific matches run first.

The search then makes two passes: first without intermediate prerequisites, then with recursive intermediate lookup enabled. For each rule it computes the stem, handles directory-prefix logic, expands prerequisites, and supports second expansion by substituting `%` with `$*` or `$(*F)` before `expand_string_for_file()`. It parses normal, order-only, and `.WAIT` prerequisites, checks explicit targets/prerequisites, filesystem existence, VPATH hits, impossible-file cache entries, and recursive implicit rules for intermediates.

When a rule succeeds, it converts accumulated `patdeps` into the target's dependency chain, enters intermediate files into the file database, merges target-specific variables, sets command pointers and stem, propagates precious/not-intermediate flags, creates `also_make` entries for grouped pattern targets, shuffles dependencies when needed, and returns success. If only compatibility candidates were found, it reruns with `allow_compat_rules`.

## Dependencies
The file includes `makeint.h`, `assert.h`, and Make subsystem headers for commands, debug logging, dependencies, file database operations, job declarations, rule definitions, shuffle behavior, and variables. It depends on functions/macros such as `lookup_file()`, `enter_file()`, `file_exists_p()`, `vpath_search()`, `PARSE_FILE_SEQ`, `initialize_file_variables()`, `set_file_variables()`, `expand_string_for_file()`, `file_impossible()`, `free_dep_chain()`, and `shuffle_deps_recursive()`.

## Integration Points
The update engine calls `try_implicit_rule()` when a file has no explicit commands. The rule database supplies `pattern_rules`, `num_pattern_rules`, `max_pattern_targets`, and prerequisite metadata. The file database receives newly inferred dependencies and intermediate targets. Variable expansion provides automatic variable values for second expansion. VPATH and archive handling affect prerequisite discovery.

## Risks
The search is complex and heavily stateful: rules are marked `in_use` to avoid recursion loops, temporary `struct file` objects carry recursive results, and failure paths must free variable sets and dependency chains. Second expansion can greatly increase prerequisite counts, requiring reallocation of `deplist`. Directory-prefix and archive-specific stem logic are portability-sensitive. Compatibility search can choose a rule based on otherwise non-qualifying explicit prerequisites, which is subtle behavior.

## Test and Build Signals
Important tests include shortest-stem rule selection, stable ordering for equal stems, cancellation of built-in rules with commandless definitions, archive-member implicit rules, VPATH prerequisites, order-only prerequisites, `.WAIT`, second expansion using `$*` and `$(*F)`, recursive intermediate file construction, terminal rules, multi-target pattern rules, and compatibility-rule fallback.
