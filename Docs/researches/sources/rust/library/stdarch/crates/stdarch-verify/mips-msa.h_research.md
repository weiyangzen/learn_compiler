# Research: sources/rust/library/stdarch/crates/stdarch-verify/mips-msa.h

## Purpose

This header is a reference declaration list for MIPS MSA builtins used by `stdarch-verify`-style signature verification.

## Important APIs/Data Structures

The file contains C-like prototypes for `__builtin_msa_*` functions. Types include vector aliases such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, floating variants, scalar integer returns, pointer parameters, and immediate pseudo-types such as `imm0_31`, `imm0_255`, `imm_n16_15`, and lane-specific ranges.

## Control Flow

The file has no executable control flow. It is structured as grouped declarations by builtin family, usually repeated across byte/halfword/word/doubleword lane widths.

## Dependencies

The declarations depend on a MIPS MSA type vocabulary understood by the verification code or tests that consume the header. Immediate pseudo-types are not C standard types; they encode const-immediate range constraints for verification.

## Integration Points

The `stdarch-verify` proc macro has a `mips_functions!` entry point for `core_arch/src/mips`. This header provides the external builtin-signature side needed to compare Rust MIPS intrinsic signatures against compiler builtin declarations.

## Risks

The header is a manually maintained reference surface. Missing or stale declarations will produce false verification gaps, while incorrect vector signedness or immediate ranges can mask or create signature mismatches. Since the file is declarative, consumers must agree on exact type spelling.

## Test/Build Signals

Verification tests that parse or compare MIPS MSA declarations should fail when Rust intrinsics diverge from these prototypes. Broad failures often indicate parser support issues for pseudo-types, while isolated failures usually point to a specific builtin signature drift.
