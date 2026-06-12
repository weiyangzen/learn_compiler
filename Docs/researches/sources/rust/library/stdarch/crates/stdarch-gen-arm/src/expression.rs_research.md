# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/expression.rs

## Purpose

`expression.rs` defines the expression AST used by `stdarch-gen-arm` specs and emits Rust tokens for generated intrinsic bodies, attributes, macro calls, LLVM links, casts, arithmetic, arrays, and helper calls. It also performs pre-build/build passes that resolve wildcards, track variables, apply LLVM call conversions, and normalize match expressions before tokenization.

## Important APIs/Data Structures

- `IdentifierType` classifies identifiers as tracked variables, ordinary symbols, or unsafe raw symbols.
- `LetVariant` represents `let`, typed `let`, and typed mutable `let` bindings.
- `FnCall` stores a callee expression, argument expressions, turbofish expressions, and an explicit unsafe-wrapper flag.
- `Expression` is the main AST enum. It includes let/const/assign/macro/function/method/identifier/literal/array nodes, `LLVMLink`, casts, multiply, xor, constant conversion, type expressions, and `MatchSize`/`MatchKind` selectors.
- `requires_unsafe_wrapper()` classifies generated expressions so safe intrinsics can wrap only the unsafe tail of the body.
- Custom `FromStr`, `Serialize`, and `Deserialize` implementations allow concise YAML strings, literals, arrays, and maps to become expression nodes.

## Control Flow

Expression handling runs in two phases. `pre_build()` recursively resolves structural selectors such as `MatchSize` and `MatchKind` before the full intrinsic is built. `build()` expands identifier wildstrings, validates variable references, builds nested calls, creates variables from `let` and `const` nodes, resolves type wildcards, converts integer constants to float constants when the target type is floating-point, and replaces LLVM-link calls with converted forms when needed.

Tokenization happens after build. `ToTokens` formats bindings, calls, methods, arrays, LLVM extern blocks, casts, arithmetic, booleans, and type tokens. String parsing treats `name!(...)` as a macro call when it matches the macro regex; otherwise a leading `$` marks a tracked variable reference and all other strings become symbols.

## Dependencies

This file depends on `Intrinsic`, `Argument`, `LLVMLink`, `StaticDefinition`, `Context`, `VariableType`, `TypeKind`, base type metadata, size/kind matching helpers, wildcard and wildstring expansion, `regex`, `itertools`, `serde`, `quote`, and `proc_macro2`.

## Integration Points

`Intrinsic::pre_build`, `generate_variant`, pass-through generation, LLVM-link call generation, attributes, and big-endian helpers all operate through `Expression`. YAML `compose` lists and `attr` entries deserialize into this AST. `LLVMLink` expressions bridge to the intrinsic module, while function calls to the generated `{llvm_link}` placeholder are rewritten through `LLVMLink::apply_conversions_to_call()`.

## Risks

Some validity checks occur late. Raw symbol strings and macro arguments are parsed as token streams during tokenization, so malformed generated Rust can panic after earlier build phases succeeded. Unsafe detection is heuristic, based on names such as `_sv`, `simd_`, `transmute`, and specific methods; new helper names may need updates. `Assign` manually handles leading `*` for dereference assignment and otherwise assumes identifier-safe names. `MatchSize` and `MatchKind` are unimplemented for unsafe classification because they should have been resolved before token emission.

## Test/Build Signals

Good signals are successful YAML deserialization of expression forms, generated Rust parsing and compilation, no invalid variable-reference errors during build, and generated safe functions compiling without missing or unnecessary unsafe blocks under warnings-as-errors. This file has no local unit tests; behavior is exercised through specs and intrinsic generation.
