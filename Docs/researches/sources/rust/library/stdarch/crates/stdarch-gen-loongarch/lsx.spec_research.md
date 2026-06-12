# Research: sources/rust/library/stdarch/crates/stdarch-gen-loongarch/lsx.spec

## Purpose

`lsx.spec` is a generated specification table for LoongArch LSX intrinsics in Rust's `stdarch` generation pipeline. The header states that it is automatically generated and gives the regeneration shape:

```text
OUT_DIR=`pwd`/crates/stdarch-gen-loongarch cargo run -p stdarch-gen-loongarch -- crates/stdarch-gen-loongarch/lsxintrin.h
```

The file maps LSX intrinsic names such as `lsx_vsll_b`, `lsx_vadd_w`, `lsx_vfcmp_seq_s`, and `lsx_vrepli_d` to assembler operand formats and Rust-facing data type signatures. It is declarative data rather than executable code: the generator consumes the records to produce bindings, target-specific intrinsic wrappers, and, where available, portable fallback implementations.

## Important APIs/Data Structures

The basic data structure is a repeated intrinsic record. Each record starts with a documentation-style comment containing the intrinsic symbol, followed by key/value metadata:

```text
/// lsx_vadd_w
impl = portable
name = lsx_vadd_w
asm-fmts = vd, vj, vk
data-types = V4SI, V4SI, V4SI
```

Important fields are:

- `name`: canonical intrinsic name emitted into generated Rust-facing APIs.
- `asm-fmts`: assembler operand template. Common operands include vector destinations and sources (`vd`, `vj`, `vk`, `va`), scalar registers (`rd`, `rj`, `rk`), condition/control destinations (`cd`), signed immediates (`si5`, `si8`, `si10`, etc.), unsigned immediates (`ui1` through `ui8`), and indexed forms such as `idx`.
- `data-types`: return type followed by argument types. Vector mnemonics include signed integer vectors (`V16QI`, `V8HI`, `V4SI`, `V2DI`), unsigned integer vectors (`UV16QI`, `UV8HI`, `UV4SI`, `UV2DI`), and floating vectors (`V4SF`, `V2DF`). Scalar immediate/register types include `QI`, `UQI`, `HI`, and related integer forms.
- `impl = portable`: optional marker present on 240 of the 720 entries, indicating that the generator has or should select a portable Rust implementation path instead of relying solely on direct target intrinsic lowering.

The file contains 720 intrinsic entries across 3,845 lines. The dominant operand shape is `asm-fmts = vd, vj, vk`, used for three-vector operations such as shifts, arithmetic, bit operations, min/max, and floating comparisons.

## Control Flow

There is no runtime control flow in the file. Its effective control flow is the parser order used by the generator:

1. Read the generated header comments and then scan record blocks beginning with `///`.
2. Associate each `name`, optional `impl`, `asm-fmts`, and `data-types` group with the preceding intrinsic comment.
3. Convert operand-format tokens into code-generation decisions for function parameters, immediates, register classes, and assembly/backend naming.
4. Convert `data-types` tokens into Rust vector/scalar type signatures and ABI-compatible intrinsic declarations.
5. For records marked `impl = portable`, generate or connect portable implementations; for unmarked records, emit target intrinsic bindings or direct instruction wrappers according to the generator's rules.

The records are organized by instruction families rather than by a formal syntax tree. Early sections cover shifts and bit manipulation, later sections include arithmetic, comparisons, floating-point comparisons, and immediate replication.

## Dependencies

The only explicit dependency documented in this file is the generation input and command in the header: `stdarch-gen-loongarch` consumes `lsxintrin.h` and writes this spec under an `OUT_DIR` rooted at `crates/stdarch-gen-loongarch`. The spec also depends on the generator understanding the closed vocabulary of operand-format tokens and data-type mnemonics used throughout the file.

Implicit dependencies include LoongArch LSX instruction naming, operand encoding rules, and vector lane widths. For example, immediate widths in `asm-fmts` (`ui3`, `ui4`, `ui5`, `ui6`) must match the element width of byte, halfword, word, and doubleword operations, while signatures such as `V16QI`, `V8HI`, `V4SI`, and `V2DI` all describe 128-bit vector layouts.

## Integration Points

This file integrates at the source-generation boundary. It is not included by application code directly; instead, the LoongArch stdarch generator reads it as an intermediate contract between C-style LSX intrinsic declarations and generated Rust APIs.

Key integration points are:

- Generated Rust intrinsic function names, derived from `name`.
- Backend or assembly operand selection, derived from `asm-fmts`.
- Rust ABI/type mapping for vector and scalar parameters, derived from `data-types`.
- Portable fallback selection, controlled by `impl = portable`.
- Regeneration from `lsxintrin.h`, which makes the file a checked-in snapshot of upstream LSX intrinsic metadata.

Because the comments use Rust doc-comment syntax, they also preserve human-readable intrinsic names beside each record, but the operational metadata is in the key/value lines.

## Risks

The main risk is silent metadata drift. Since the file is generated, manual edits can be overwritten or can diverge from `lsxintrin.h`; the header explicitly says not to modify it directly. A wrong `data-types` entry can generate an API with an ABI mismatch, incorrect signedness, or the wrong vector lane shape. A wrong `asm-fmts` entry can misclassify an immediate width or register class, producing invalid assembly or accepting values the hardware encoding cannot represent.

Portable markers are another risk point. Marking an intrinsic portable when the semantics are instruction-specific can introduce behavioral differences, especially for signed shifts, saturating arithmetic, rounding shifts, and floating-point comparisons involving NaNs or ordered/unordered predicates. Conversely, omitting a portable marker can reduce availability or test coverage on non-LSX build hosts.

The repeated, regular format is easy for code generation but sensitive to parser assumptions. Missing blank lines, duplicated names, omitted `name` fields, or mismatched doc comments could cause generated bindings to be incomplete or misleading.

## Test/Build Signals

The strongest build signal is the regeneration command embedded in the header:

```text
OUT_DIR=`pwd`/crates/stdarch-gen-loongarch cargo run -p stdarch-gen-loongarch -- crates/stdarch-gen-loongarch/lsxintrin.h
```

A useful validation path is to rerun that command in the stdarch workspace and compare the regenerated `lsx.spec` against the checked-in file. Additional signals are compile tests for generated LoongArch LSX bindings, parser checks that every record has `name`, `asm-fmts`, and `data-types`, and target tests that immediate bounds in generated functions match the `ui*` and `si*` operand formats.

For this research pass, no project build or generator run was executed. The report was based on the listed source file only, with lightweight local inspection confirming the file has 720 intrinsic records, 31 distinct operand-format lines, 157 distinct type-signature lines, and 240 `impl = portable` markers.
