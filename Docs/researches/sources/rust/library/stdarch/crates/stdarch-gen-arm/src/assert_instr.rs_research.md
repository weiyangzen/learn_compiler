# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/src/assert_instr.rs

## Purpose

`assert_instr.rs` models the `assert_instr` field used by intrinsic specs and turns it into generated Rust attributes. It supports simple mnemonic assertions, mnemonic-plus-argument assertions, type-kind-specific assertions, and bit-size-specific overrides. These assertions become `#[cfg_attr(test, assert_instr(...))]` attributes on generated intrinsics.

## Important APIs/Data Structures

- `InstructionAssertion` is an untagged YAML/Rust enum for either `Basic(WildString)` or `WithArgs(WildString, WildString)`.
- `InstructionAssertionMethodForBitsize` holds a required `default` assertion plus optional `byte`, `halfword`, `word`, and `doubleword` overrides.
- `InstructionAssertionMethod` adds optional `float` and `unsigned` overrides on top of the default integer assertion method.
- `InstructionAssertionsForBaseType<'a>` is the token-emission wrapper used by `intrinsic.rs` once a concrete base type is known.
- Custom `Serialize` and `Deserialize` implementations allow compact YAML forms: a string, a two-element sequence, or a full map.

## Control Flow

During build, assertion wildstrings are expanded with the local context. `InstructionAssertion::build` expands the instruction mnemonic and optional argument expression. The bitsize and type-kind containers recursively build their optional overrides and defaults.

During token generation, `InstructionAssertionsForBaseType` selects the assertion method based on the resolved base type. Float types prefer `float`, unsigned integer types prefer `unsigned`, and all other cases use `default`. It then selects byte, halfword, word, or doubleword overrides based on base-type size when present. The chosen assertion is emitted as a test-only `assert_instr` attribute.

## Dependencies

This file depends on `Context` and `LocalContext` for wildcard expansion, `BaseType` and `BaseTypeKind` for selection, `WildString` for templated instruction fragments, `serde` for compact YAML encoding, and `quote`/`proc_macro2` for token generation.

## Integration Points

`Intrinsic::pre_build` builds the parsed assertions, and `Intrinsic::to_tokens` invokes `InstructionAssertionsForBaseType` after `post_build` has set the intrinsic's primary base type. The SVE2 spec uses all supported forms, including simple strings, two-item instruction argument arrays, and maps such as `{ default: whilege, unsigned: whilehs }`.

## Risks

Selection requires a known base type when float or unsigned overrides exist; otherwise the code deliberately treats the state as unreachable. Instruction argument strings are parsed as Rust token streams during token emission, so malformed expanded argument expressions panic late. The custom serializers intentionally collapse simple maps into shorter forms, which is convenient but increases the need for deserialization coverage around edge cases.

## Test/Build Signals

Build confidence comes from generator runs over specs that exercise simple strings, two-element arrays, type-kind maps, and bit-size maps. Rust compilation and generated codegen tests must accept the emitted `cfg_attr(test, assert_instr(...))` attributes. This file has no local unit-test module; its strongest signals are integration through intrinsic generation and assembly assertion tests.
