# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/arm/mod.rs

## Purpose

`arm/mod.rs` wires ARM-specific parsing and configuration into the common intrinsic-test generation framework.

## Important APIs/Data Structures

The key type is `ArmArchitectureTest { intrinsics: Vec<Intrinsic<ArmIntrinsicType>> }`, implementing `SupportedArchitectureTest`. Associated constants supply headers, Rust cfgs, definitions, and notice text.

## Control Flow

`create` parses Neon intrinsics, sorts and deduplicates them, computes sample size, filters out void, bfloat, pointers, 128-bit element cases, skipped names, and A64-only intrinsics on ARMv7, then stores the remaining list.

## Dependencies

Dependencies are local ARM modules, common CLI and generator traits, `TypeKind`, and the JSON parser.

## Integration Points

It integrates with `main.rs`, which selects `ArmArchitectureTest` for `arm*` or `aarch64*` targets, then calls common C and Rust generation methods.

## Risks

Risks include over-filtering valid cases, architecture tag assumptions for A32 versus A64, sample percentage truncation, and hard-coded compiler flags in `arch_flags`.

## Test/Build Signals

Build/test signals are successful generated ARM C wrappers with `arm_neon.h`, `arm_acle.h`, and `arm_fp16.h`, plus Rust generated crates importing the correct `core_arch` module.
