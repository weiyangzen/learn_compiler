# Research: sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_87456ef5b33b_0001: lines 1-7689
- chunk_db64cb744d76_0002: lines 7690-14864
- chunk_9d0b17d64450_0003: lines 14865-15327

## Synthesized Findings

### chunk_87456ef5b33b_0001 lines 1-7689

# Chunk Research: chunk_87456ef5b33b_0001

Source: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 1-7689

## Scope

This chunk covers the opening half of the shared ARM/AArch64 NEON generator spec. It defines global generator configuration, reusable YAML anchors for Rust attributes and target gating, and a long `intrinsics` list that expands into many public NEON APIs. The visible intrinsic records cover bitwise operations, arithmetic and comparisons, conversion and lane duplication/extraction, vector load/store families, dot-product/I8MM operations, min/max, pairwise add, and the beginning of signed saturating doubling multiply-long families. The chunk ends immediately after the `attr` block begins for `vqdmlsl{neon_type[1].noq}`, so that intrinsic body is incomplete here.

## APIs And Generated Intrinsic Families

- File-level generator APIs:
  - `arch_cfgs` declares an `aarch64` target with `target_feature: [neon]` and LLVM prefix `llvm.aarch64.neon`.
  - `auto_big_endian: true` enables generated big-endian shuffles for entries that opt into `big_endian_inverse`.
  - YAML anchors define reusable Rust attributes such as stability, instability, `cfg`, `cfg_attr`, `target_feature`, and test-only `assert_instr` gates.
- Stable and unstable feature anchors:
  - `neon-stable` and `neon-not-arm-stable` map non-ARM or generic entries to `stable(feature = "neon_intrinsics", since = "1.59.0")`.
  - FP16 entries use `stdarch_neon_fp16` stability for non-ARM paths, plus `neon-fp16`, `arm-fp16`, or `neon-unstable-f16` where scalar `f16` support remains unstable.
  - ARM-only entries often use `stdarch_arm_neon_intrinsics` unstable gates, while I8MM, FCMA, dotprod, and CRC have distinct unstable/stable feature anchors.
- Basic vector operations:
  - Bitwise `vand`, `vorr`, `veor` compose directly to `simd_and`, `simd_or`, and `simd_xor`.
  - Absolute difference `vabd` dispatches signed/unsigned/floating variants through `LLVMLink` to ARM and AArch64 intrinsics; FP16 variants add v8/fp16/arm64ec exclusions.
  - `vabdl` widens by calling `vabd` on the narrow input and then casting.
- Comparisons and predicates:
  - `vceq`, `vcgt`, `vclt`, `vcle`, `vcge`, and zero-compare FP16 forms use `simd_eq`, `simd_gt`, `simd_lt`, `simd_le`, `simd_ge`, or transmuted zero vectors.
  - `vtst` computes bitwise-and, constructs a zero vector of the matching integer lane type, and compares nonzero.
  - Absolute floating comparisons `vcagt`, `vcage`, `vcalt`, and `vcale` use LLVM links or argument reversal wrappers.
- Unary count/abs/negate/saturating operations:
  - `vabs`, scalar `vabs_h_f16`, `vneg`, `vqneg`, `vcls`, and `vclz` compose through portable SIMD ops, transmute wrappers, or ARM/AArch64 LLVM links where instruction semantics require them.
  - `vqadd` and `vqsub` use `simd_saturating_add` and `simd_saturating_sub`.
- Conversion and const-generic APIs:
  - `vcvt` records cover integer/floating conversion, fixed-point conversion with const `N`, and separate ARM versus non-ARM link names.
  - Const-generic entries add `rustc_legacy_const_generics`, `static_defs`, and `static_assert!` bounds such as `N >= 1 && N <= 32` or `N >= 1 && N <= 16`.
- Lane duplication and extraction:
  - `vdup` covers lane, laneq, scalar splat, and 64-bit special cases using `simd_shuffle!`, `static_assert_uimm_bits!`, `static_assert!(N == 0)`, or a direct identity path.
  - FP16 and scalar `f16` entries are split between vector FP16 stable gates and scalar `stdarch_neon_f16` unstable gates.
  - `vext` uses byte-oriented shuffle masks with different immediate widths by lane count and marks most entries `big_endian_inverse: true`.
- Multiply/add/subtract families:
  - `vmla`, `vmls`, `vmlal`, `vmlsl`, scalar `_n`, and lane forms compose from `simd_add`/`simd_sub`, `simd_mul`, widening `vmull`, and lane duplication helpers.
  - `vmul`, `vmull`, `vmull_n`, `vfma`, `vadd`, `vsub`, `vsubhn`, `vsubhn_high`, `vhadd`, `vhsub`, `vrhadd`, `vqdmull`, and `vqdmlal` families are present in this chunk.
  - Polynomial add for `poly*` and `p128` is modeled as XOR, not integer addition.
- Load/store APIs:
  - `vld1`, `vld2`, `vld3`, and `vld4` include whole-structure, lane, and duplicate load forms across integer, float, polynomial, FP16, and p64/AES-gated types.
  - `vst1`, `vst2`, `vst3`, and `vst4` include scalar-lane and multi-structure stores with ARM-specific LLVM links, AArch64 LLVM links, `read_unaligned`/`write_unaligned`, and interleaving/deinterleaving macros.
  - Unsafe memory-facing APIs are explicitly marked with `safety: unsafe: [neon]`.
- Dot-product, I8MM, min/max, and pairwise APIs:
  - `vusdot` and `vsudot` use `neon,i8mm` feature gating and construct indexed forms by reinterpreting and duplicating selected lanes.
  - `vdot` forms use `target_feature(enable = "neon,dotprod")`, unstable non-ARM dotprod attributes, and LLVM links or lane wrappers.
  - `vmax`, `vmin`, `vmaxnm`, and `vminnm` cover integer and floating variants using `simd_select` masks or LLVM links.
  - `vpadd` visible here covers floating pairwise add for `f32` and FP16.

## Control Flow

- The file is declarative YAML consumed by `stdarch-gen-arm`; runtime control flow is encoded as generator records rather than executable Rust.
- The generator flow implied by each record is:
  1. Expand `name`, `arguments`, `return_type`, `static_defs`, and each row under `types`.
  2. Attach reusable attributes from anchors plus local `FnCall` attributes.
  3. Emit safety and target-feature gates.
  4. Lower `compose` into Rust function bodies or LLVM intrinsic declarations/calls.
  5. Emit tests/assembly checks from `assert_instr` or `cfg_attr(... assert_instr ...)`.
- `compose` uses a small DSL:
  - `FnCall` emits ordinary function or macro calls.
  - `LLVMLink` declares one or more architecture-specific intrinsic links and then calls the generated private intrinsic wrapper.
  - `Let`, `Assign`, `Identifier`, `MethodCall`, and `Xor` model local statements or expressions.
  - `transmute`, `simd_cast`, `simd_shuffle!`, `simd_insert!`, and `simd_extract!` bridge NEON aliases, lane views, and SIMD vector primitives.
- Architecture control flow is encoded with attributes:
  - ARM-only paths use `target_arch = "arm"`, `enable-v7`, or `neon-v8`.
  - AArch64/arm64ec paths use `target-not-arm`, `neon-target-aarch64-arm64ec`, and LLVM links with `arch: aarch64,arm64ec`.
  - Some checks use little-endian-only predicates for instructions whose generated big-endian form differs.
- Many public unsigned or polynomial APIs are wrappers around signed/internal variants through `transmute`, reducing duplicate LLVM links while preserving public type names.

## State And Data Model

- Persistent state in this chunk is generator metadata, not mutable program state:
  - `arch_cfgs` and `auto_big_endian`.
  - YAML anchors for target/stability attributes.
  - Per-intrinsic fields: `name`, `doc`, `arguments`, `return_type`, `attr`, `assert_instr`, `static_defs`, `safety`, `big_endian_inverse`, `types`, and `compose`.
- Type rows are compact templates. Positional fields such as `{type[0]}`, `{neon_type[1]}`, `{neon_type[0].no}`, `{neon_type[1].lane}`, and `{neon_type[1].base_byte_size}` are resolved by the generator from type metadata.
- Const-generic state is expressed through `static_defs` and compile-time assertions. Lane and immediate indices are usually bounded by `static_assert_uimm_bits!`; some 64-bit single-lane forms require exact `N == 0`.
- Safety state is explicit:
  - Pure arithmetic, comparison, shuffle, conversion, and dot-product wrappers are marked `safe`.
  - Pointer loads/stores are marked unsafe with a `neon` reason and rely on caller validity/alignment requirements or generated unaligned accesses.
- Endianness state appears through global `auto_big_endian` and per-entry `big_endian_inverse`; lane operations and table-like shuffles are especially sensitive to this.

## Dependencies

- Generator dependencies:
  - The YAML schema and compose DSL implemented by `stdarch-gen-arm`.
  - Type metadata for `neon_type` and aliases such as `int8x8_t`, `uint32x4_t`, `poly64x2_t`, `float16x8_t`, and scalar `f16`.
  - Attribute rendering for Rust `cfg`, `cfg_attr`, `stable`, `unstable`, `target_feature`, `rustc_legacy_const_generics`, and test-only `assert_instr`.
- Rust/stdarch dependencies implied by generated code:
  - SIMD intrinsics/macros: `simd_and`, `simd_or`, `simd_xor`, `simd_add`, `simd_sub`, `simd_mul`, `simd_neg`, `simd_fma`, `simd_eq`, `simd_gt`, `simd_le`, `simd_select`, `simd_cast`, `simd_ctlz`, `simd_fabs`, `simd_shuffle!`, `simd_insert!`, and `simd_extract!`.
  - Helper intrinsics generated elsewhere in the same spec family, including `vdup*`, `vget*`, `vreinterpret*`, `vmull*`, `vqadd*`, `vqdmull*`, and load/store private wrappers.
  - Pointer helpers `crate::ptr::read_unaligned`, `core::ptr::write_unaligned`, and `crate::core_arch::macros::{interleaving_store!, deinterleaving_load!}`.
- LLVM intrinsic dependencies:
  - ARM links such as `llvm.arm.neon.vabds.*`, `vabdu`, `vcls`, `vld2*`, `vst*`, `vqdmull`, and dot-product forms.
  - AArch64/arm64ec links such as `llvm.aarch64.neon.sabd`, `uabd`, `fabd`, `cls`, `ld2/ld3/ld4`, `st1/st2/st3/st4`, `sdot/udot/usdot`, `fmin/fmax`, and `sqdmull/sqdmlal`.

## Risks And Edge Cases

- The spec is highly template-dense. A wrong positional type slot can silently generate incorrect public signatures, private LLVM wrapper signatures, or instruction assertions for every row in that intrinsic family.
- ARM and AArch64 links often have different argument order, pointer type, size argument, or intrinsic name. The load/store families are especially risky because some ARM entries pass an extra byte-size argument while AArch64 entries pass typed pointers.
- Many wrappers rely on `transmute` between signed, unsigned, polynomial, and vector-tuple aliases. Layout mismatches in type metadata would affect generated ABI and safety.
- Const-generic lane bounds must match hardware lane encoding. Off-by-one errors in `static_assert_uimm_bits!` values would either reject legal lanes or permit illegal immediates.
- `big_endian_inverse` and little-endian-only assertion predicates show that lane order is architecture-sensitive. Shuffle, `vext`, `vdup_lane`, and dot-product indexed forms need extra scrutiny on big-endian targets.
- Some entries assert `nop` for instruction checks because the generator uses scalar memory operations or wrappers rather than a direct instruction. These tests may miss regressions in actual instruction selection.
- FP16 and scalar `f16` entries mix stable vector FP16 gates with unstable scalar `f16` gates and `arm64ec` exclusions. Incorrect reuse of anchors could expose APIs on unsupported targets.
- Pointer load/store APIs are unsafe but many compose bodies use unaligned reads/writes or raw dereference-style stores. Generated docs and safety contracts outside this chunk must make aliasing, validity, and alignment requirements clear.
- The `vadd` polynomial entries intentionally implement XOR while documenting bitwise exclusive OR. This is semantically correct for polynomial vectors but easy to misread as normal addition.

## Unresolved Cross-Chunk References

- The chunk ends inside the `vqdmlsl{neon_type[1].noq}` intrinsic at line 7689. Its `types`, `compose`, and any scalar/lane variants continue in the next chunk.
- Many visible compose bodies call generated helpers whose definitions are outside this line range, including `vdup_n*`, `vdup_lane*`, `vget_lane*`, `vreinterpret*`, `vmull*`, `vqadd*`, `vqdmull*`, and private `_vld*`/`_vst*` LLVM wrappers.
- The YAML schema, type metadata, and code generator that interpret `FnCall`, `LLVMLink`, `Let`, `static_defs`, `assert_instr`, `big_endian_inverse`, and `{neon_type...}` placeholders are outside this source chunk.
- Later parts of `arm_shared.spec.yml` likely complete the remaining saturating multiply-subtract, narrowing, rounding, table, combine/get/move, and additional load/store families; whole-file conclusions should wait for those chunks.


### chunk_db64cb744d76_0002 lines 7690-14864

# Chunk Research: chunk_db64cb744d76_0002

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 7690-14864

## Scope

This chunk is a middle slice of the ARM shared NEON intrinsic generator spec. It is YAML data consumed by `stdarch-gen-arm`, not executable Rust itself. Each top-level `- name:` entry describes one generated intrinsic family with templated names, argument lists, return types, feature/cfg/stability attributes, type rows, and `compose` recipes that lower the public intrinsic to other generated intrinsics, SIMD macros, direct LLVM intrinsics, pointer loads/stores, or inline Rust snippets.

The range starts inside the prior `vqdmlsl{neon_type[1].noq}` entry: line 7690 already belongs to its `attr`, `safety`, `types`, and `compose` fields. The first complete entry starts at line 7703. The range ends inside a second `Bitwise Select` entry for FP16 at line 14864, before its type rows and compose body are visible.

## APIs And Data Defined

The visible API surface is a large set of generated ARM/AArch64 NEON, crypto, CRC, and helper intrinsics. Important visible groups include:

- Saturating multiply, narrow, and shift families: `vqdmlsl*`, `vqdmulh*`, `vqmovn*`, `vqmovun*`, `vqrdmulh*`, `vqrshl*`, `vqrshrn_n*`, `vqrshrun_n*`, `vqshl*`, `vqshrn_n*`, `vqshrun_n*`, `vqshlu*`, and `vqabs*`.
- Floating reciprocal/reciprocal-square-root and compare/multiply families: `vrsqrts*`, `vrecpe*`, `vrecps*`, `vfms*`, `vmul*`, `vmls*`, `vmla*`, `vcge*`, `vcle*`, `vclt*`, `vcvt*`, and FP16 conversion/extraction/duplication helpers.
- Reinterpret and vector lane utilities: many `vreinterpret*` templates, `vcreate_*`, `vset_lane*`, `vget_low/high*`, `vget_lane*`, `vmov*`, and `vcombine*`.
- Shift and insert helpers: `vshl*`, `vshll_n_*`, `vshr*`, `vshrn_n_*`, `vsra*`, `vrsra*`, private `vshiftlins*`/`vshiftrins*`, public `vsri*`, and `vsli*`.
- Permutation and table operations: `vrev64*`, `vtrn*`, `vzip*`, `vuzp*`, `vtbx1`-`vtbx4`, `vtbl1`-`vtbl4`, with private signed `i8` kernels and public signed/unsigned/poly wrappers.
- Memory intrinsics: many unsafe `vst1*`, `vld1*`, `vld1_lane*`, `vld1_dup*`, `vld4*`, `vld4_dup*`, and `vld4_lane*` entries. These cover integer, unsigned, polynomial, `f32`, `f16`, tuple widths, lane loads, duplicate loads, and architecture-specific ARM versus AArch64 lowering.
- Crypto and checksum intrinsics: AES `vaeseq_u8`, `vaesdq_u8`, `vaesmcq_u8`, `vaesimcq_u8`; SHA1/SHA256 helpers `vsha1*` and `vsha256*`; CRC32/CRC32C helpers `__crc32*`.
- Pairwise/add/narrow/bitwise families near the end: `vabs*`, `vpmin*`, `vpmax*`, `vraddhn*`, `vraddhn_high*`, `vpadd*`, `vpadal*`, `vpaddl*`, `vcnt*`, `vmmla*`, `vusmmla*`, `vaba*`, `vadd*`, `vaddl*`, `vaddw*`, `vaddhn*`, `vmovn*`, `vmovl*`, `vmvn*`, `vbic*`, and the first visible `vbsl*` body.

The entries use generator template variables such as `{type[0]}`, `{neon_type.no}`, `{neon_type[1].dup_nox}`, and `{neon_type[0].N}` to expand one YAML stanza into many concrete Rust intrinsic functions.

## Control Flow

There is no runtime control flow in the YAML file itself. The generator-visible flow is declarative:

1. For each entry, the generator expands the `types` matrix into concrete intrinsic signatures.
2. It applies `attr`, `static_defs`, `visibility`, `safety`, `assert_instr`, and `big_endian_inverse` metadata to the emitted Rust item.
3. It lowers each `compose` list into a function body. The body can be a direct LLVM intrinsic binding, a call to another generated intrinsic, a SIMD macro call, a `Let`/`Const` sequence, an identifier/raw Rust snippet, or a transmute/cast wrapper.
4. Architecture gates select separate ARM and non-ARM/AArch64 definitions for the same public name where LLVM intrinsic signatures differ.

The generated runtime control flow is mostly straight-line expression evaluation. Examples visible in this chunk include:

- Saturating subtract-long forms compute a doubled widening multiply via `vqdmull*` and subtract it from the accumulator with `vqsub*`.
- Scalar multiply forms first duplicate scalar operands with `vdup*`, then call vector forms.
- Immediate shifts and lane operations validate const generics with `static_assert!` or `static_assert_uimm_bits!`, build vector splats of `N` or `-N`, then call the variable-shift helper or LLVM narrow-shift intrinsic.
- High-half forms extract high lanes with `vget_high_*`, cast or extend them, operate, then combine with a previous low half via `vcombine_*`.
- Bitwise select computes `(mask & b) | (!mask & c)` using `simd_and`, `simd_or`, `simd_xor`, and transmutes through integer vector types.
- Table lookup wrappers transmute unsigned/poly vectors into the signed private `vtbl*`/`vtbx*` kernels, then transmute results back.
- ARM-only 64-bit CRC entries split a `u64` into two `u32` halves and call the 32-bit LLVM CRC intrinsic twice.

## State And Data Effects

Most entries are `safety: safe` and only operate on vector/scalar values. They do not mutate global state. Their state effects are local register/value transformations in the generated intrinsic bodies.

Unsafe memory entries are the main side-effecting APIs:

- `vst1*` entries store one or more vector registers to raw pointers and require caller-side pointer validity/alignment expectations appropriate to the intrinsic.
- `vld1*`, `vld1_lane*`, `vld1_dup*`, `vld4*`, `vld4_dup*`, and `vld4_lane*` entries read through raw pointers. Lane-load variants combine loaded scalar memory with an existing source vector via `simd_insert!`; duplicate-load variants splat one loaded element to all lanes; tuple loads build structure-of-vectors results.
- Several load/store entries pass explicit alignment constants using `crate::mem::align_of::<T>()` or immediate size arguments to ARM LLVM intrinsics.

Const-generic state is enforced at compile time through generated `static_defs`, `rustc_legacy_const_generics`, and `static_assert*` calls. Lane and shift immediates are part of the API contract, not runtime values.

## Dependencies

This chunk depends heavily on generator-level anchors and helper constructs defined elsewhere in the same YAML file or generator:

- Attribute anchors: `*neon-v7`, `*enable-v7`, `*target-is-arm`, `*target-not-arm`, `*neon-stable`, `*neon-arm-unstable`, `*neon-cfg-arm-unstable`, `*neon-not-arm-stable`, `*neon-v8`, `*neon-aes`, `*neon-fp16`, `*arm-fp16`, `*neon-unstable-f16`, `*target-not-arm64ec`, `*aarch64-crc-stable`, `*arm-crc-unstable`, and target/test anchors such as `*test-is-arm`, `*not-arm`, `*neon-target-aarch64-arm64ec`, and `*all-neon-target-aarch64-arm64ec-little-endian`.
- Generator AST operations: `FnCall`, `LLVMLink`, `Let`, `Const`, `Identifier`, `visibility: private`, `static_defs`, `safety`, `assert_instr`, and `big_endian_inverse`.
- Rust/core-arch helpers emitted or imported by the generated code: `transmute`, `simd_add`, `simd_sub`, `simd_mul`, `simd_shl`, `simd_shr`, `simd_cast`, `simd_shuffle!`, `simd_insert!`, `simd_extract!`, `simd_and`, `simd_or`, `simd_xor`, `simd_le`, `simd_lt`, `simd_ge`, `simd_ctpop`, `static_assert!`, `static_assert_uimm_bits!`, `crate::mem::align_of`, and `crate::core_arch::macros::deinterleaving_load!`.
- Other intrinsic entries in this file: many compose recipes call generated functions such as `vqsub*`, `vqdmull*`, `vdup*`, `vget_high_*`, `vcombine_*`, `vabd*`, `vld1_*`, `vst1_*`, private `vtbl*`/`vtbx*`, and private `_v*` LLVM wrapper names.
- LLVM intrinsic names are architecture-specific and must match backend signatures. Visible examples include `llvm.arm.neon.*`, `llvm.aarch64.neon.*`, `llvm.aarch64.crypto.*`, `llvm.arm.neon.aes*`, `llvm.arm.neon.sha*`, `llvm.aarch64.crc32*`, and `llvm.arm.crc32*`.

## Risks And Invariants

- This is a generator contract. A small YAML shape change can alter many emitted public Rust intrinsics, their stability attributes, target features, safety, or instruction assertion tests.
- Duplicate public `name` templates are intentional when split by target architecture, type family, or feature. Merging or reordering them without respecting `cfg` gates can create duplicate Rust definitions or remove required ARM/AArch64 variants.
- Immediate ranges are semantic invariants. `static_assert_uimm_bits!` is used for bit-width immediates, while explicit range predicates are used where inclusive bounds differ. Changing a bound can emit invalid instructions or reject valid ACLE intrinsics.
- ARM and AArch64 LLVM links often have different argument order and immediate types. Load/store and narrow-shift entries are especially sensitive: ARM variants often pass pointer first plus size/alignment vectors; AArch64 variants may pass vector operands first and pointer last.
- `big_endian_inverse: true` marks entries whose generated lane order must be adjusted for big-endian targets. Removing it from reinterpret, combine, table, or crypto entries can silently change lane semantics.
- `assert_instr: [nop]` or `cfg_attr(... assert_instr [nop])` is often intentional for pure casts, shuffles, or wrappers that should compile away. Treating it as missing instruction coverage would be a false positive.
- Many unsigned/poly/FP wrappers use `transmute` to delegate to signed integer kernels. Type row compatibility and lane counts must remain exact or generated code can become UB-prone or fail to type-check.
- Unsafe memory entries expose raw pointer reads/writes. The YAML `safety: unsafe: [neon]` annotations are part of the public API safety surface and must not be dropped when refactoring compose forms.
- Some raw Rust snippets work around backend or inlining behavior, such as the ARM `vld1_p64` path and ARM 64-bit CRC split implementation. Replacing them with cleaner-looking calls may regress instruction selection.
- Commented-out type rows for `poly64` `vsri`/`vsli` say those live in another source file. Re-enabling them here could duplicate definitions.
- One visible SHA entry has `name: "vsha1su1q_u32"` but an `LLVMLink` name of `"vsha1su0q_u32"`. This may be intentional generator-local naming or a latent typo; it needs cross-checking against generated output before changing.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `vqdmlsl{neon_type[1].noq}`: this chunk only sees its trailing attributes, type rows, and composition at lines 7690-7701.
- The next chunk contains the rest of the FP16 `Bitwise Select` entry that begins at line 14857. Its type rows, compose implementation, and closing boundary are not visible here.
- Attribute anchor definitions, type alias metadata, and parser semantics for `FnCall`, `LLVMLink`, `Identifier`, `big_endian_inverse`, and `visibility` are outside this line range.
- Many helper intrinsics referenced by compose bodies are defined in earlier or later chunks of this same spec, including `vqdmull*`, `vdup*`, `vabd*`, `vcombine_*`, `vget_high_*`, private `_vld*`/`_vst*` wrappers, and some `core_arch/src/arm/neon.rs` poly64 shift-insert definitions mentioned by comments.
- Actual generated Rust output and tests are outside this chunk. Instruction assertion correctness, duplicate-name resolution, and stability/cfg behavior require checking the generator and emitted files, not only this YAML slice.


### chunk_9d0b17d64450_0003 lines 14865-15327

# Chunk Research: chunk_9d0b17d64450_0003

Source path: `sources/rust/library/stdarch/crates/stdarch-gen-arm/spec/neon/arm_shared.spec.yml`
Line range: 14865-15327

## Scope

This chunk is the final slice of the shared ARM NEON YAML specification consumed by `stdarch-gen-arm`. It starts in the middle of the fp16 `vbsl` bitwise-select entry and then covers complete entries for unsigned `vbsl`, signed and unsigned `vorn`, lane extraction, scalar/vector duplication, `vmov_n` aliases, `p128` pointer load/store helpers, a restricted 64-bit `vext` case, and `vrev16`/`vrev32`/`vrev64` byte-order permutation intrinsics. The requested line range ends at the final line of the source file, on the `vrev*` compose expression.

This is declarative generator input rather than executable Rust. Each YAML item describes one template-driven intrinsic family using placeholders such as `{type[0]}`, `{neon_type[1]}`, and `{type[4]}`; the generator expands those templates across each `types` row into Rust intrinsic functions and tests.

## APIs And Data Defined

- The opening lines continue the fp16 `Bitwise Select` entry for `vbslq_f16` and `vbsl_f16`. The visible rows use masks of `uint16x8_t` or `uint16x4_t`, `float16x*_t` data vectors, and an all-ones signed integer vector constant for bit inversion.
- A complete unsigned `Bitwise Select` family defines `vbslq_u8`, `vbslq_u16`, `vbslq_u32`, `vbslq_u64`, `vbsl_u8`, `vbsl_u16`, `vbsl_u32`, and `vbsl_u64`.
- Two `Vector bitwise inclusive OR NOT` families define signed `vorn_s8` through `vornq_s64` and unsigned `vorn_u8` through `vornq_u64`.
- The main `vget_lane_*` family defines lane extraction from 8-, 16-, 32-, 64-bit, polynomial, and f32 vector types using `static_defs: ['const IMM5: i32']`. It includes q and non-q variants except for the one-lane 64-bit vectors handled by a following special case.
- The one-lane 64-bit `vget_lane_u64`, `vget_lane_p64`, and `vget_lane_s64` family accepts the same `IMM5` const generic but asserts it equals zero.
- A private VFP4-only f32 duplication helper family defines `vdup_n_f32_vfp4` and `vdupq_n_f32_vfp4`. It is marked `visibility: private` and gated with `target_feature(enable = "vfp4")` on ARM.
- `vget_high_*` and `vget_low_*` families split 128-bit vectors into lower or upper 64-bit halves. There are special 64-bit single-lane result entries using `simd_extract!` and broader 8-, 16-, 32-, and f32 entries using `simd_shuffle!`.
- `vdupq_n_*` and `vdup_n_*` define scalar splat intrinsics for signed, unsigned, f32, and polynomial vectors across 64-bit and 128-bit vector widths.
- `vmov_n_*` and `vmovq_n_*` define move/immediate aliases that delegate to the corresponding `vdup_n_*` or `vdupq_n_*` intrinsic.
- `vldrq_p128` and `vstrq_p128` provide unsafe pointer load/store wrappers for `p128` through `* const p128` and `* mut p128`.
- Restricted 64-bit `vext_s64` and `vext_u64` entries accept `const N: i32` but assert `N == 0` and return the first input vector `a`; `_b` is deliberately unused in this special case.
- The final `vrev*` family defines element-reversal permutations for signed, unsigned, polynomial, and f32 vectors, covering `vrev16`, `vrev32`, and `vrev64` instruction forms where valid.

## Control Flow

The YAML itself has no runtime control flow, but its `compose` arrays describe generated function bodies:

- `vbsl` computes `(a & b) | ((a ^ all_ones) & c)` with transmutation where the mask type and payload type differ. The all-ones vector is bound through a `Let` named `not`.
- Signed `vorn` computes `a | (b ^ all_ones)` directly, while unsigned `vorn` transmutes the all-ones signed vector before XORing with `b`.
- `vget_lane_*` first emits a const-generic range assertion, then extracts the selected lane through `simd_extract!`. The main family uses `static_assert_uimm_bits!` with a bit width from the `types` row; the one-lane 64-bit family uses `static_assert!(IMM5 == 0)`.
- Private VFP4 f32 duplication and public `vdup_n_*` return vector `::splat(value)` expressions directly as symbols.
- `vmov_n_*` entries are thin generated wrappers that call the corresponding duplication intrinsic with `value`.
- `vget_high_*` and `vget_low_*` either build one-lane wrapper vectors around `simd_extract!` results or use `simd_shuffle!` masks to select the high/low half.
- `vldrq_p128` lowers to `*a`; `vstrq_p128` lowers to `*a = b`; both generated functions are unsafe because they dereference raw pointers.
- The 64-bit `vext_*` special case validates the immediate and returns `a`, matching the only legal extraction offset for a single-lane 64-bit vector.
- `vrev*` lowers to `simd_shuffle!(a, a, mask)`, with the mask supplied by each type row.

## State And Data Effects

- Most generated intrinsics are pure vector value transforms. They take vector or scalar inputs and return a new vector/scalar without mutating memory.
- `vldrq_p128` reads from caller-provided raw memory, and `vstrq_p128` writes to caller-provided raw memory. Their safety metadata marks them unsafe under the `neon` safety group.
- Const generic immediates (`IMM5` and `N`) become compile-time state that controls lane selection or validates the single legal extraction case.
- `big_endian_inverse: true` appears on lane extraction, high/low extraction, and reversal entries. Since `auto_big_endian: true` is enabled at the top of this spec file, the generator attempts to synthesize alternate big-endian implementations for these intrinsic variants.
- `assert_instr` attributes encode test expectations for generated assembly, including ARM mnemonics such as `vbsl`, `vorn`, `vmov`, `vdup.*`, `vrev*`, and AArch64/ARM64EC alternatives such as `bsl`, `orn`, `dup`, `ext`, `fmov`, and `rev*`.

## Dependencies

- This chunk depends on YAML anchors defined near the top of `arm_shared.spec.yml`, including `*neon-v7`, `*neon-fp16`, `*neon-not-arm-stable`, `*neon-not-arm-stable-fp16`, `*neon-cfg-arm-unstable`, `*test-is-arm`, `*neon-target-aarch64-arm64ec`, and `*target-not-arm64ec`.
- The generator must understand expression forms documented by `stdarch-gen-arm`, including `Let`, `FnCall`, and `Identifier`, plus symbol modes such as `Symbol` and `UnsafeSymbol`.
- Generated bodies rely on Rust SIMD helper macros/functions referenced by name in the spec: `simd_or`, `simd_and`, `simd_xor`, `transmute`, `simd_extract!`, `simd_shuffle!`, `static_assert!`, and `static_assert_uimm_bits!`.
- The type names in the rows depend on NEON vector wrapper definitions and scalar aliases such as `int8x8_t`, `uint32x4_t`, `float16x8_t`, `poly64x1_t`, `p8`, `p16`, `p64`, and `p128`.
- Stability and cfg behavior depend on the attributes generated from the anchors: non-ARM targets receive stable NEON attributes, ARM receives unstable `stdarch_arm_neon_intrinsics` cfg attributes, fp16 entries use the separate fp16 stability feature, and the fp16 `vbsl` entry is explicitly excluded from `arm64ec`.

## Risks And Invariants

- The requested range begins after the start of the fp16 `vbsl` item. Interpreting lines 14865-14889 alone loses its `name`, `doc`, `arguments`, `return_type`, and `*neon-fp16` attribute lines, which are immediately before this chunk.
- Placeholder indexes are tightly coupled to each `types` row. For example, `vget_lane_*` rows use `{type[4]}` for the immediate bit-width assertion and `{type[5]}` for extraction, while `vrev*` rows use `{type[4]}` as a shuffle mask. Reordering columns would generate incorrect Rust.
- The unsigned `vorn` and mixed-type `vbsl` entries require `transmute` to reconcile signed all-ones constants with unsigned or floating vector payload types. Missing those transmutes would likely break type checking or bit semantics.
- `vget_lane_u64` has two definitions in this slice: a q-vector form in the main lane family and a one-lane non-q form in the special 64-bit family. They are distinct APIs and should not be deduplicated mechanically.
- The one-lane `vext_s64`/`vext_u64` entry is marked unsafe even though it only returns `a`; this matches the surrounding intrinsic API contract and const-immediate checking, not the body alone.
- `p128` load/store docs say "Store SIMD&FP register (immediate offset)" for both load and store entries, which may be inherited or imprecise documentation. The generated behavior is raw pointer dereference/assignment, so safety documentation elsewhere matters.
- `big_endian_inverse` is a generation-time invariant for lane ordering. Any change to `simd_extract!` indexes or shuffle masks must be checked against the generator's automatic big-endian rewriting, not only little-endian output.
- The private VFP4 duplication helpers exist for FMA codegen behavior noted in the local comment. Removing them because they duplicate public `vdup_n_f32` semantics could regress inlining/code generation for VFP4 functions.
- Instruction assertions differ by target family. ARM tests expect legacy mnemonics such as `vdup.32`, while AArch64/ARM64EC tests expect aliases such as `dup`, `fmov`, `ext`, or `rev*`; those strings are part of generated test behavior.

## Unresolved Cross-Chunk References

- Lines before 14865 contain the start of the fp16 `vbsl` entry and the preceding non-fp16 mixed-type `vbsl` family. Full interpretation of the first visible compose block requires that earlier context.
- The anchors, global `arch_cfgs`, and `auto_big_endian` setting are outside the requested line range, though they directly affect every entry here.
- The Rust generator implementation that expands `types`, `neon_type`, `compose`, safety metadata, endianness rewrites, and tests is outside this chunk.
- The generated Rust output is not shown here, so exact emitted function signatures, cfg attributes, doc comments, and test modules must be confirmed from generator output or generated files.
- The consumers of private helpers such as `vdup_n_f32_vfp4` are outside this chunk; the comment references FMA intrinsics but does not show the call sites.

