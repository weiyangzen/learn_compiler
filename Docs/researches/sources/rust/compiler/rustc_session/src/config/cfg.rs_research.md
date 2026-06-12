# Research: sources/rust/compiler/rustc_session/src/config/cfg.rs

## Purpose

This module defines rustc's cfg environment representation and check-cfg expected-value model. It builds target/session default cfgs and rejects user CLI cfgs that would conflict with compiler-controlled builtin cfgs.

## Important APIs/Data Structures

`Cfg` is an `FxIndexSet<(Symbol, Option<Symbol>)>` so cfg diagnostics have deterministic order. `CheckCfg` stores whether names/values are exhaustive, expected values per cfg name, and well-known names. `ExpectedValues<T>` is either `Some(FxHashSet<Option<T>>)` or `Any`.

Important functions are `disallow_cfgs`, `default_configuration`, and `CheckCfg::fill_well_known`.

## Control Flow

`disallow_cfgs` iterates user cfgs and emits a lint for builtin cfgs that should be controlled by rustc flags or target data, while allowing user-space cases such as `test`.

`default_configuration` constructs cfgs from `Session`: debug assertions, panic strategy, proc-macro crate type, relocation model, sanitizers, target ABI/arch/endian/env/family/object format/OS/pointer width/vendor, atomic support, thread local support, test mode, UB/contract checks, and nightly-only implementation details.

`fill_well_known` populates expected cfg names and values for check-cfg diagnostics, using all built-in targets when exhaustive values are requested.

## Dependencies

The module depends on `rustc_span::sym`, `rustc_target::spec::{Target, PanicStrategy, RelocModel, SanitizerSet}`, `rustc_abi::Align`, rustc lint definitions, AST node IDs for lint emission, and the crate `Session`.

## Integration Points

`config.rs` re-exports `Cfg`, `CheckCfg`, and `ExpectedValues`, and calls this module from `build_configuration`. The default cfg set feeds conditional compilation, `--print cfg`, and check-cfg linting.

## Risks

The comment at the top is a real maintenance contract: adding a builtin cfg requires updating default generation, well-known check-cfg values, disallowed CLI cfgs, symbols, feature gates, tests, and documentation. Drift creates either missing cfgs or false check-cfg diagnostics. Target enumeration in exhaustive mode can be expensive and must remain bounded.

## Test/Build Signals

The file references UI tests for disallowed CLI cfgs and check-cfg well-known values. There are no local unit tests in this file.
