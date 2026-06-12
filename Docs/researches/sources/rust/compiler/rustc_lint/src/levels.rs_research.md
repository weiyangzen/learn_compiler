# Research: sources/rust/compiler/rustc_lint/src/levels.rs

## Purpose

`levels.rs` resolves lint levels from command-line options and lint attributes. It validates lint names, handles tool lint names, renamed and removed lints, feature-gated lints, `forbid` interactions, `expect` tracking, crate-level-only lint attributes, and query support for shallow HIR lint-level maps. It also computes which lints do not need to run for performance filtering.

## Important APIs and Data Structures

- `LintLevelSets` and `LintSet`: linked-list stack of lint level specifications used by top-down AST lint processing.
- `TopDown`: provider for stack-based lint level resolution with unstable expectation ids.
- `LintLevelQueryMap`: provider for query-backed HIR shallow lint level maps with stable expectation ids.
- `LintLevelsProvider`: abstraction over both storage modes.
- `LintLevelsBuilder`: shared builder that processes command-line options and attributes.
- `lints_that_dont_need_to_run`: query that identifies lints allowed everywhere and safe to skip.
- `shallow_lint_levels_on`: query that builds the per-owner `ShallowLintLevelMap`.
- `parse_lint_and_tool_name`: splits `tool::lint` names.

## Control Flow

For top-down use, `LintLevelsBuilder::new` creates the command-line stack entry and processes `sess.opts.lint_opts`. `push` adds a new lint-level scope for attributes, validates and applies them, and removes the scope if it contributed no specs; `pop` restores the previous stack index.

For HIR query use, `shallow_lint_levels_on` creates a `LintLevelsBuilder` backed by `LintLevelQueryMap`. It processes command-line options at the crate root, then visits only the nodes with attributes for the current owner. Simple owners with one attribute avoid a full HIR visit; otherwise the visitor adds ids in source order. The resulting map stores local-id-to-lint specs plus expectations.

`add_command_line` validates every CLI lint name, emits renamed/removed/unknown/tool diagnostics, respects force-warn and forbid precedence, checks feature gates, and inserts specs. `add` handles lint attributes, special-cases automatically derived items and `doc(hidden)`, parses optional `reason = "..."`, validates lint meta items, handles tool/renamed/removed/unknown results, inserts specs through `insert_spec`, records `expect` expectations, and warns when crate-level-only lints are used away from the crate node.

`insert_spec` enforces forbid lowering rules, handles the `unfulfilled_lint_expectations` self-suppression case, and preserves force-warn semantics. Emission helpers resolve the current level spec and call `emit_lint_base`.

## Dependencies

This file depends on AST attributes, HIR attribute maps and visitors, lint metadata from `rustc_session`, middle-layer lint data types, diagnostic emission, feature gates, registered tool names, pretty-printing for lint paths, and `LintStore` lookup behavior.

## Integration Points

`provide` installs the `shallow_lint_levels_on` and `lints_that_dont_need_to_run` queries. `late.rs` uses `lints_that_dont_need_to_run` to skip disabled passes. `lib.rs` reexports `LintLevelsBuilder`, while `context` and lint emission paths rely on the level specs built here.

## Risks

This code is central to lint semantics. Bugs can make attributes apply to the wrong scope, allow forbidden lints to be lowered, lose `expect` records, suppress future-incompat lints, or emit incorrect unknown-lint diagnostics. The dual provider design means changes must preserve both AST top-down and HIR query behavior. Attribute parsing is sensitive to malformed meta items and to `reason` placement. Performance-sensitive shortcuts in `shallow_lint_levels_on` must preserve source-order behavior.

## Test/Build Signals

Build signals include provider registration and successful compilation against lint middle types. Behavioral tests should cover CLI lint options, scoped tool lints, registered and missing tools, renamed/removed/unknown lints, feature-gated lint names, `forbid` override errors and future-compat group behavior, `force-warn`, `expect` and unfulfilled expectations, `reason` parsing, crate-level-only attributes, `doc(hidden)`, automatically derived single-use lifetime suppression, and skip-set computation for disabled lints.
