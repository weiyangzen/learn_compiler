# Research: sources/rust/src/tools/rustfmt/src/config/lists.rs

## Purpose

`lists.rs` defines configuration enums that describe how rustfmt should lay out list-like syntax and separators.

## Important APIs and Data Structures

- `DefinitiveListTactic` is the resolved layout decision: vertical, horizontal, mixed, or a special macro layout.
- `ListTactic` is the configurable/pre-resolution strategy: vertical, horizontal, horizontal-then-vertical, limited horizontal-then-vertical, or mixed.
- `SeparatorTactic` controls whether separators are always used, never used, or used for vertical layouts.
- `SeparatorPlace` chooses front or back placement for separators and exposes `is_front`, `is_back`, and `from_tactic`.

## Control Flow

Other formatting modules choose or derive a `ListTactic`, then eventually lower it to a `DefinitiveListTactic` after considering item count, width, and comments. `DefinitiveListTactic::ends_with_newline` decides whether a list layout should force a trailing newline under block indentation. `SeparatorPlace::from_tactic` keeps non-vertical comma-separated layouts using trailing commas while leaving other separators to the configured default.

## Dependencies

The file depends on `rustfmt_config_proc_macro::config_type` for parse/display/config trait generation and on `IndentStyle` from `config/options.rs`.

## Integration Points

List options are used by import formatting, function argument/parameter layouts, array/tuple/struct/list formatting, and separator placement decisions. `Density::to_list_tactic` in `options.rs` maps older density-style settings into `ListTactic`.

## Risks

These enums encode user-visible formatting semantics, so variant renames or parse/display changes can break config compatibility. Separator placement has special comma behavior that callers must account for. `SpecialMacro(usize)` is intentionally not a normal config enum variant and is a special resolved state for macro formatting.

## Test/Build Signals

Build-time signals come from config macro generation and all callers matching enum variants exhaustively. Functional signals are rustfmt list-formatting UI tests for imports, arguments, arrays, struct literals, tuple lists, trailing commas, and front/back binary/operator separators.
