# Research: sources/make/src/rule.h

## Purpose

`rule.h` declares GNU Make's pattern-rule data model and public functions for installing, converting, snapping, and printing implicit rules.

## Important APIs/Data Structures

- `struct rule` represents an implicit pattern rule:
  - `next` links the global rule chain.
  - `targets`, `lens`, and `suffixes` describe target patterns and portions after `%`.
  - `deps` and `cmds` hold prerequisites and recipe commands.
  - `_defn` caches a printable rule definition.
  - `num`, `terminal`, and `in_use` track target count, terminal-rule behavior, and recursive search use.
- `struct pspec` defines default-rule specifications with target, dependency, and command strings.
- Extern globals expose the rule chain, metadata limits, and `suffix_file`.
- Public functions are `snap_implicit_rules()`, `convert_to_pattern()`, `install_pattern_rule()`, `create_pattern_rule()`, `get_rule_defn()`, and `print_rule_data_base()`.

## Control Flow

The header itself has no executable flow. It defines the contract used by parser/default-rule setup code to create rules, by suffix conversion to populate the rule chain, and by implicit search to read the finalized data.

## Dependencies

The declarations reference `struct dep`, `struct commands`, and `struct file`, which are defined in other make headers. Consumers must include the concrete dependency, command, or file headers when they dereference those fields.

## Integration Points

- `read.c` uses `create_pattern_rule()` for parsed implicit rules.
- `rule.c` implements all declarations and owns the global chain.
- Implicit search code uses `pattern_rules`, `max_pattern_deps`, `max_pattern_targets`, and `max_pattern_dep_length`.
- `.SUFFIXES` handling depends on the shared `suffix_file` pointer.

## Risks

- The global chain and max metadata are mutable process-wide state, so order of initialization and snapshotting matters.
- `suffixes` stores pointers into cached target strings, not independent allocations.
- `_defn` is a cache owned by the rule; consumers should treat the returned string as read-only and rule-lifetime-bound.
- `in_use` protects recursive implicit searches; incorrect updates outside the owning search logic can break cycle prevention.

## Test/Build Signals

- Compile signals include consistent forward declarations and no ABI mismatch with `rule.c`.
- Behavioral tests are indirect: pattern-rule parsing, suffix conversion, implicit rebuilds, and database printing should all work through this interface.
