# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/lasx.spec

## Purpose
This file is the generated declarative specification for LoongArch LASX intrinsics consumed by `stdarch-gen-loongarch`. It records the intrinsic names, operand assembly formats, type signatures, and whether selected wrappers have portable implementations.

## Important APIs/Data Structures
- The file is section-oriented: each `/// lasx_...` comment starts an intrinsic entry.
- `name = ...` gives the Rust-facing intrinsic identifier for the entry.
- `asm-fmts = ...` lists operand format roles such as `xd`, `xj`, `xk`, `vd`, `vj`, `vk`, `cd`, and immediate classes like `ui3`, `ui4`, `ui5`, `ui6`, `ui7`, `si5`, and `si10`.
- `data-types = ...` gives the result and operand type sequence using compact type codes such as `V32QI`, `UV32QI`, `V16HI`, `UV16HI`, `V8SI`, `UV8SI`, `V4DI`, `UV4DI`, `V8SF`, `V4DF`, scalar integer codes, and immediate-sized integer codes.
- `impl = portable` marks entries where the generator can use or emit a portable implementation instead of only binding directly to a target intrinsic.
- The file contains 758 intrinsic sections, and 234 of them carry `impl = portable`.

## Control Flow
The generator reads the spec sequentially. For each section, it accumulates the optional `impl` marker plus required `name`, `asm-fmts`, and `data-types` fields. The generated header comment states the refresh path: run `cargo run -p stdarch-gen-loongarch -- crates/stdarch-gen-loongarch/lasxintrin.h` with `OUT_DIR` pointing at the generator crate directory. Entries cover broad LASX families, starting with shifts and bit operations, continuing through arithmetic, comparisons, saturation, widening/narrowing, branches, floating-point comparisons, element extraction, replication, and 128-bit cast/concat/extract/insert helpers.

## Dependencies
- Consumed by the `stdarch-gen-loongarch` crate.
- Generated from or synchronized with `lasxintrin.h`, according to the file header.
- Depends on the generator's parser understanding this key-value grammar and the compact LoongArch type/operand vocabulary.
- Downstream generated code depends on LoongArch LASX target support, matching LLVM or compiler intrinsic names, and stdarch type aliases for the vector/scalar type codes.

## Integration Points
Each entry maps a LASX operation into generated Rust intrinsic metadata. `asm-fmts` ties wrapper arguments to LoongArch assembly operand classes, while `data-types` drives generated function signatures and test value typing. The `impl = portable` entries are integration points for target-independent implementations or tests, and entries without that marker likely rely on target intrinsic lowering. The trailing cast, concat, extract, and insert sections connect 256-bit LASX vectors with 128-bit vector halves.

## Risks
- The file says it is automatically generated and should not be modified by hand; manual edits can be overwritten or diverge from `lasxintrin.h`.
- The spec has little redundancy: a wrong `data-types` list or `asm-fmts` list can produce a type-correct-looking wrapper with incorrect ABI or operand semantics.
- Immediate operand classes such as `ui3`/`ui7`/`si10` encode range constraints compactly; parser or metadata mistakes can miss compile-time range validation.
- Similar names across signed, unsigned, widening, narrowing, even/odd, and floating-point comparison families make copy/paste or generation drift hard to detect by inspection.
- Entries without `impl = portable` may have weaker host-independent test coverage and depend more heavily on target-specific build/test execution.

## Test/Build Signals
The header provides the primary regeneration command. Useful validation signals are a successful `stdarch-gen-loongarch` run over `lasxintrin.h`, stable regenerated `lasx.spec` output, successful compilation of generated LASX wrappers, and LoongArch target tests that exercise immediate constraints, vector type mappings, portable implementations, and assembly/intrinsic name lowering.
