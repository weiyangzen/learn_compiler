# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/cfg.rs

## Purpose
This file parses and evaluates `cfg` predicates and parses `cfg_attr` inputs. It turns meta-item syntax into `CfgEntry` trees, checks expected cfg names/values, gates experimental cfgs, evaluates predicates against a session config, and expands `cfg_attr` into attribute items.

## Important APIs and Data Structures
`CFG_TEMPLATE` and `CFG_ATTR_TEMPLATE` define accepted syntax and docs. `parse_cfg` parses a single cfg list argument. `parse_cfg_entry` handles `not`, `any`, `all`, `target(...)`, `version(...)`, booleans, and name/value predicates. `parse_name_value` builds `CfgEntry::NameValue` and emits `UNEXPECTED_CFGS` lints. `eval_config_entry` returns `EvalConfigResult`. `parse_cfg_attr` and `parse_cfg_attr_internal` parse a cfg predicate followed by comma-separated `AttrItem`s.

## Control Flow
`parse_cfg` requires one list element and suggests `all(...)`, `any(...)`, or `false` for invalid arity. `parse_cfg_entry` recursively parses meta items into a cfg tree. `target(...)` rewrites entries to `target_*` name/value predicates; `version(...)` gates the cfg, parses a version literal, and stores an optional minimum version. Evaluation short-circuits `all` and `any`, negates `not`, checks booleans and session config pairs, and compares rustc versions. `parse_cfg_attr` validates delimiters, parses token streams through `rustc_parse`, then uses `AttributeParser::parse_single_args` for the cfg predicate and `parse_attr_item` for produced attributes.

## Dependencies
The file depends on AST token/delimiter and attribute types, parser infrastructure, `rustc_feature` cfg gates/templates, `rustc_hir::attrs::CfgEntry`, session config and lints, diagnostics, spans, and local parser/context helpers. It also depends on diagnostic `check_cfg` helpers for unexpected cfg lint construction.

## Integration Points
`cfg_select.rs` reuses `parse_cfg_entry`. The attribute parser pipeline calls `parse_cfg` for `#[cfg]`. Expansion and parser code call `parse_cfg_attr` for `#[cfg_attr]`. Session configuration and feature state control linting, gating, and evaluation.

## Risks
Recursive parsing and evaluation must preserve spans for diagnostics and lints. `cfg_attr` parsing depends on token collection and delimiter handling, so malformed token streams can produce complex recovery behavior. In the listed snapshot, the `CfgEntry::Not` arm in `eval_config_entry` visibly contains a duplicated `if eval_config_entry(sess, sub).as_bool()` line, which is a build-risk signal in this file as read. Experimental cfg gating must remain synchronized with `rustc_feature`.

## Test/Build Signals
Tests should cover empty/multi-argument `cfg`, recursive `all`/`any`/`not`, `target(...)`, version cfgs with incomplete-release behavior, unexpected cfg name/value lints, bad `cfg_attr` delimiters, cfg_attr parse recovery, and malformed generated attr items. A direct compile check of this file is important because of the observed duplicated conditional line.
