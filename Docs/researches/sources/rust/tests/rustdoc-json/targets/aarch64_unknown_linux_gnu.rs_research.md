# Research: sources/rust/tests/rustdoc-json/targets/aarch64_unknown_linux_gnu.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON target-specific coverage for aarch64 unknown linux gnu. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- The file is primarily declarative test input; its important structure is the set of local items/directives that rustdoc consumes.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ only-aarch64-unknown-linux-gnu`, `//@ is "$.target.triple" \"aarch64-unknown-linux-gnu\"`, `//@ is "$.target.target_features[?(@.name=='neon')].globally_enabled" true`, `//@ is "$.target.target_features[?(@.name=='sve')].globally_enabled" false`, `//@ has "$.target.target_features[?(@.name=='sve2')].implies_features" '["sve"]'`, `//@ is "$.target.target_features[?(@.name=='sve2')].unstable_feature_gate" null`, `//@ is "$.target.target_features[?(@.name=='cssc')].unstable_feature_gate" '"aarch64_unstable_target_feature"'`, `//@ is "$.target.target_features[?(@.name=='v9a')].unstable_feature_gate" '"aarch64_ver_target_feature"'`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 14 lines, read directly from the listed source file.
- Visible harness directives include `//@ only-aarch64-unknown-linux-gnu`, `//@ is "$.target.triple" \"aarch64-unknown-linux-gnu\"`, `//@ is "$.target.target_features[?(@.name=='neon')].globally_enabled" true`, `//@ is "$.target.target_features[?(@.name=='sve')].globally_enabled" false`, `//@ has "$.target.target_features[?(@.name=='sve2')].implies_features" '["sve"]'`, `//@ is "$.target.target_features[?(@.name=='sve2')].unstable_feature_gate" null`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
