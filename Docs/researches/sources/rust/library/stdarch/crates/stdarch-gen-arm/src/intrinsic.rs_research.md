# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/intrinsic.rs

## Purpose

`intrinsic.rs` is the main intrinsic-generation engine. It defines the YAML-backed structures for function signatures, arguments, const generics, constraints, LLVM links, safety metadata, generated tests, and complete intrinsics. It expands one spec entry into concrete variants, builds expression bodies, inserts assertions and attributes, synthesizes predicated and `_n` wrappers, handles LLVM link reuse and conversions, and emits Rust tokens.

## Important APIs/Data Structures

- `Argument`, `AccessLevel`, and `StaticDefinition` model function arguments and const/generic parameters.
- `Constraint` models immediate and lane limits: fixed sets, wildcard ranges, SVE max elements, and fixed-width vector max elements.
- `Signature` holds the generated function name, arguments, return type, NEON suffix selector, static definitions, and predicate-conversion flags.
- `LLVMLinkAttribute` and `LLVMLink` model generated `unsafe extern "unadjusted"` declarations and link names.
- `FunctionVisibility`, `Safety`, `UnsafetyComment`, and `GovernedBy` control generated public/private and safe/unsafe API output.
- `Test` marks load/store test generation cases.
- `Intrinsic` is the central struct tying together docs, signature, compose expressions, input expansion, constraints, features, assertions, attributes, endian-specific compose, and generated base-type metadata.

## Control Flow

`generate_variants()` asks `IntrinsicInput` for all input sets, then calls `generate_variant()` for each, sorting variants by input for deterministic output. If no input variants exist, it still builds a standalone variant.

`generate_variant()` clones the spec entry, creates local/group/global context, runs `pre_build()`, handles predication pass-throughs when the active predicate form is don't-care or zeroing, builds normal compose expressions, expands attributes, runs `post_build()`, optionally generates big-endian compose, and finally synthesizes an `_n` wrapper if the active input set requests one.

`pre_build()` applies custom substitutions, builds the signature, determines or rejects inferred safety, expands documentation, populates variable tracking, pre-builds compose expressions, may defer to an existing LLVM link with compatible inputs, builds instruction assertions, and prepends static assertion expressions from constraints. `post_build()` appends a call after a trailing LLVM link, sanitizes unsigned LLVM signatures when global conversion is enabled, applies predicate-form signature edits, records the base type for assertion selection, and adds global target features.

Token emission creates docs, `#[inline]`, endian cfgs, target-feature and custom attributes, test-only instruction assertions, visibility and safety keywords, the signature, and the function body. Safe functions split the body so only expressions classified as unsafe are wrapped in an `unsafe` block.

## Dependencies

This file depends on every other listed generator layer: assertion selection, big-endian expression helpers, contexts, expressions, suffix handling, input expansion, predicate forms, matching helpers, type kinds, wildcards, and wildstrings. It also depends on `serde`, `serde_with`, `quote`, `proc_macro2`, `itertools`, and standard collections.

## Integration Points

`GeneratorInput` from `input.rs` deserializes YAML specs into `Intrinsic` values. `Expression::LLVMLink` delegates back here for extern declaration building and call conversion. `Context::GroupContext` is used here to map LLVM links to input sets so compatible generated variants can call existing Rust functions rather than duplicate links. Generated docs link to Arm intrinsic documentation, generated attributes attach target features and stability gates, and generated assertions integrate with codegen tests.

## Risks

This file contains the highest coupling in the generator. Safety inference refuses to guess for load/store-like SVE intrinsics unless the spec provides safety metadata, so new memory intrinsics must be explicit. LLVM link reuse and signedness conversion rely on correct type wildcards and base-type comparisons; mistakes can produce semantically wrong wrapper calls. Predicate pass-through generation assumes the target merging or zeroing form exists. Big-endian generation rewrites compose lists and must preserve leading static assertions and LLVM declarations. Token emission asserts that public unsafe functions have safety docs.

## Test/Build Signals

Signals include successful deserialization of specs into `Intrinsic`, full variant generation without wildcard or constraint errors, generated Rust compiling for all target-feature combinations, codegen `assert_instr` passing, and doc/safety assertions not firing during token emission. The file's behavior is also indirectly exercised by unit tests in `input.rs`; direct confidence comes from full generator runs over specs such as the assigned SVE2 YAML file.
