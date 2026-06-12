# Research: sources/rust/src/tools/compiletest/src/directives/cfg.rs

## Purpose

`cfg.rs` evaluates `ignore-*` and `only-*` directives whose suffixes describe target, host, channel, stage, debugger, compare mode, coverage mode, and other compiletest conditions.

## Important APIs and Data Structures

- `handle_ignore()` and `handle_only()` return `IgnoreDecision` for a single directive line.
- `prepare_conditions()` builds a `PreparedConditions` map from `Config`.
- `EXTERNAL_IGNORES_SET` excludes `ignore-*` names handled elsewhere, such as backend, GDB version, LLVM version, and parallel frontend.
- `ParsedNameDirective`, `MatchOutcome`, `PreparedConditions`, `Cond`, and `ConditionsBuilder` model condition lookup and diagnostic messages.

## Control Flow

`prepare_conditions()` queries target cfg data and compiletest settings, then registers condition names in priority order. When a directive is scanned, `parse_cfg_name_directive()` strips `ignore-` or `only-`, ignores externally handled names, extracts an optional comment, and looks up the bare condition. `ignore-*` skips on match; `only-*` skips on no match. Unknown condition names become directive errors.

## Dependencies

The module depends on `common::Config`, `CompareMode`, `Debugger`, target cfg discovery methods, `DirectiveLine`, `IgnoreDecision`, `HashMap`, `HashSet`, `Arc`, and `LazyLock`.

## Integration Points

`DirectivesCache::load()` calls `prepare_conditions()`. `make_test_description()` calls `handle_ignore()` and `handle_only()` for every applicable directive before constructing `CollectedTestDesc`.

## Risks

Condition-name precedence is load-bearing because target triples, OSes, envs, ABIs, and architectures can share names. The parser currently accepts both space comments and colon values for ignore/only comments. New externally handled `ignore-*` directives must be added to `EXTERNAL_IGNORES_LIST` and the known names list or they can be reported invalid here.

## Test and Build Signals

`directives/tests.rs` covers target, OS, env, ABI, pointer width, wasm family, channel, stage, debugger, coverage, ELF, endian, rustc ABI, and external ignore registration. Build signals include correct skip/only behavior across bootstrap targets.
