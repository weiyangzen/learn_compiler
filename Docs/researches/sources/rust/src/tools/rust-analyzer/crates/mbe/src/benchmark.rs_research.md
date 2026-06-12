# Research: sources/rust/src/tools/rust-analyzer/crates/mbe/src/benchmark.rs

## Purpose
This file provides benchmark-style tests using many real-world `macro_rules` examples. It measures parsing macro definitions and expanding generated invocations while keeping deterministic hash/count assertions.

## Important APIs and Data Structures
The benchmark entry tests are `benchmark_parse_macro_rules` and `benchmark_expand_macro_rules`. Helpers include `macro_rules_fixtures`, `macro_rules_fixtures_tt`, and `invocation_fixtures`. Invocation generation walks parser `Op` values such as variables, literals, punctuation, repeats, subtrees, and separators. It builds `tt::TopSubtree` values with dummy spans.

## Control Flow
Parsing benchmark loads a fixture from `bench_fixture::numerous_macro_rules`, extracts every `ast::MacroRules`, converts token trees through `syntax_node_to_token_tree`, parses each `DeclarativeMacro`, and sums rule counts. Expansion benchmark parses rules, generates two valid invocations per rule through deterministic pseudo-random filling, expands each invocation, asserts no expansion errors, and sums output token-tree lengths.

## Dependencies
The file depends on `syntax` AST APIs, `syntax_bridge` token-tree conversion with dummy span maps, `test_utils` benchmark helpers and slow-test gating, `intern::Symbol`, `rustc_hash::FxHashMap`, Salsa database stubs, and MBE parser/expander types.

## Integration Points
The benchmarks exercise the real parser and expander APIs (`DeclarativeMacro::parse_macro_rules` and `expand`) rather than isolated helpers. Generated invocations use `MacroCallStyle::FnLike` and dummy spans, matching common macro_rules benchmark needs.

## Risks
Invocation generation is heuristic and retries ambiguous cases up to 100 times; new matcher behavior can make fixtures fail generation rather than expansion. Hash/count assertions are coarse and may need updates after legitimate parser or transcriber changes. Slow tests are skipped by default in many environments, so performance regressions may be missed.

## Test/Build Signals
When slow tests are enabled, expected sums are `1144` parsed rules and `450144` expanded output token trees. Normal test runs mainly compile this file unless slow tests are active.
