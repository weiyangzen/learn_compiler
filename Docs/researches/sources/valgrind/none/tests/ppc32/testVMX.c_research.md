# Research: sources/valgrind/none/tests/ppc32/testVMX.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2dab9a7f529e_0001: lines 1-9103
- chunk_fe800815c7ee_0002: lines 9104-10408

## Synthesized Findings

### chunk_2dab9a7f529e_0001 lines 1-9103

# Chunk Research: chunk_2dab9a7f529e_0001

Source: `sources/valgrind/none/tests/ppc32/testVMX.c`
Line range: 1-9103

## Scope

This chunk covers the start of Valgrind's PPC32 VMX/AltiVec functional test source through the beginning of `part5()`. It includes the file banner and compile hints, inlined `memoryVector.h`/`memoryVector.c`, AltiVec type wrappers and prototypes, `main()`, all of `part1()` through `part4()`, and `part5()` from its declaration through an incomplete `vec_any_le` unsigned-char case. The file continues beyond this chunk to finish `part5()`.

## APIs And Test Surface

The file is a standalone C test program gated by `#ifdef ALTIVEC`. With `GCC_COMPILER`, it includes `<altivec.h>` and uses GCC vector literal syntax; with `MAC_COMPILER` or `XLC_COMPILER`, it uses the alternate parenthesized vector initializer syntax.

The local allocation API is:

- `void *calloc_vec(size_t nmemb, size_t size)`: allocates a zeroed block, over-allocates by 16 bytes, returns a 16-byte-aligned pointer, and records the real pointer in a static table.
- `void free_vec(void *ptr)`: looks up an aligned pointer in the static table, frees the real allocation, compacts the table, and frees the table when the last allocation is released.

The VMX data-view APIs are local union typedefs:

- `TvecChar`, `TvecUChar`, `TvecBChar`: 16-lane char vectors and boolean char masks.
- `TvecShort`, `TvecUShort`, `TvecBShort`: 8-lane short vectors and boolean short masks.
- `TvecInt`, `TvecUInt`, `TvecBInt`: 4-lane int vectors and boolean int masks.
- `TvecFloat`: optional under `TEST_FLOATS`, exposing `vector float`, `float[4]`, and signed-int bit views.
- Scalar boolean aliases `TboolChar`, `TboolShort`, and `TboolInt` model all-ones/all-zeroes mask elements.

The chunk exercises or announces coverage for these VMX builtins: `vec_abs`, `vec_abss`, `vec_add`, `vec_addc`, `vec_adds`, `vec_and`, `vec_andc`, `vec_avg`, `vec_ceil`, `vec_cmpb`, `vec_cmpeq`, `vec_cmpge`, `vec_cmpgt`, `vec_cmple`, `vec_cmplt`, `vec_ctf`, `vec_cts`, `vec_ctu`, `vec_dss`, `vec_dssall`, `vec_dst`, `vec_dstst`, `vec_dststt`, `vec_dstt`, `vec_expte`, `vec_floor`, `vec_ld`, `vec_lde`, disabled `vec_ldl`, `vec_loge`, `vec_lvsl`, `vec_lvsr`, `vec_madd`, `vec_madds`, `vec_max`, `vec_mergeh`, `vec_mergel`, `vec_mfvscr`, `vec_min`, `vec_mladd`, `vec_mradds`, `vec_msum`, `vec_msums`, `vec_mtvscr`, `vec_mule`, `vec_mulo`, `vec_nmsub`, `vec_nor`, `vec_or`, `vec_pack`, `vec_packpx`, `vec_packs`, `vec_packsu`, `vec_perm`, `vec_re`, `vec_rl`, `vec_round`, `vec_rsqrte`, `vec_sel`, `vec_sl`, `vec_sld`, `vec_sll`, `vec_slo`, `vec_splat`, `vec_splat_s8`, `vec_splat_s16`, `vec_splat_s32`, `vec_splat_u8`, `vec_splat_u16`, `vec_splat_u32`, `vec_sr`, `vec_sra`, `vec_srl`, `vec_sro`, `vec_st`, `vec_ste`, disabled `vec_stl`, `vec_sub`, `vec_subc`, `vec_subs`, `vec_sum4s`, `vec_sum2s`, `vec_sums`, `vec_trunc`, `vec_unpackh`, `vec_unpackl`, `vec_xor`, `vec_all_eq`, `vec_all_ge`, `vec_all_gt`, `vec_all_in`, `vec_all_le`, `vec_all_lt`, `vec_all_nan`, `vec_all_ne`, `vec_all_nge`, `vec_all_ngt`, `vec_all_nle`, `vec_all_nlt`, `vec_all_numeric`, `vec_any_eq`, `vec_any_ge`, `vec_any_gt`, and the start of `vec_any_le`.

Several instructions are explicitly "not checked" rather than semantically verified: data stream touch/stop instructions, `vec_mfvscr`, `vec_mtvscr`, `vec_packpx`, and `vec_perm`. `vec_ldl` and `vec_stl` test blocks are present inside `#if 0`.

## Control Flow

`main()` creates representative vector constants for signed/unsigned char, short, int, and optional float inputs. It directly verifies early arithmetic, logical, comparison, and conversion builtins by computing scalar expected results lane-by-lane, printing either `===> OK` or `===> Error` for each type case. It then calls `part1()`, `part2()`, `part3()`, `part4()`, and `part5()` in order before returning `0`; return values from those functions are ignored.

`part1()` focuses on stream instructions, approximate float math when enabled, and aligned loads. It allocates aligned scratch memory with `calloc_vec`, verifies `vec_ld` and `vec_lde` across integer element widths and optional floats, leaves `vec_ldl` disabled, frees all scratch vectors, then optionally tests `vec_loge`.

`part2()` covers load-shift vector generation, multiply/add and min/max families, merge operations, multiply-sum operations, VSCR announcements, even/odd multiplies, optional float negative multiply-subtract, and bitwise `vec_nor`/`vec_or`.

`part3()` covers packing, disabled/announced permute and pixel-pack work, reciprocal estimates and round/truncate float paths when enabled, rotate/shift/select/splat families, stores, element stores, disabled cache-line stores, and aligned scratch-memory cleanup.

`part4()` covers subtraction, subtract carry, saturating subtract, horizontal sums, unpacking, and `vec_xor`.

`part5()` begins the predicate test family. The chunk includes complete checks for `vec_all_*` and `vec_any_eq`, `vec_any_ge`, `vec_any_gt`, then starts `vec_any_le`. Each predicate case assigns multiple vector pairs, calls the VMX predicate, computes scalar boolean truth across lanes, and compares the scalar truth to the VMX return.

## State And Data Model

The main global mutable state is the allocator table: `memTab`, `nadd`, and `MAX_N_ADD`. It is initialized lazily by `calloc_vec`, grows in batches of 100 records, and is reset when the final tracked allocation is freed. The vector tests themselves use only local stack vectors, local scalar temporaries, and per-function constant vectors.

The test data is intentionally edge-heavy: signed minima/maxima (`-128`, `127`, `0x80000000`, `0x7FFFFFFF`), unsigned wraparound values (`0xFFFFFFFF`, `65535`, high unsigned char values), and simple repeated vectors are used to exercise overflow, saturation, comparisons, packing, and carry/borrow behavior.

Boolean vector results are inspected through unsigned lane arrays and compared against all-ones masks: `0xFF` for bool char, `0xFFFF` for bool short, and `0xFFFFFFFF` for bool int. Predicate builtins return scalar `int` values that are compared with lane-reduced scalar truth values.

Optional floating-point tests are compiled only if `TEST_FLOATS` is defined, but that macro is commented out in this chunk. When enabled, those paths use `<math.h>` functions (`fabs`, `ceil`, `floor`, `pow`, `log2`) and sometimes compare bit patterns through `TvecFloat.i`.

## Dependencies

External dependencies are the standard C headers `<stdio.h>`, `<stdlib.h>`, `<math.h>`, `<limits.h>`, and `<string.h>`, plus `<altivec.h>` under `GCC_COMPILER`. The file depends on compiler support for AltiVec vector types and builtins, and the compile banner indicates use of flags such as `-maltivec`, `-mabi=altivec`, `-DALTIVEC`, and `-DGCC_COMPILER`.

The source also depends on preprocessor dialect switches:

- `ALTIVEC` gates all vector typedefs and test functions.
- `GCC_COMPILER`, `MAC_COMPILER`, and `XLC_COMPILER` select vector literal syntax and some test exclusions.
- `TEST_FLOATS` enables float vector union definitions and all float-specific test cases.
- `XLC_COMPILER` suppresses some `vec_msum` cases.

## Risks And Edge Cases

`calloc_vec` casts pointers through `size_t` to compute 16-byte alignment. That is typical for this vintage test but is less robust than `uintptr_t`; portability depends on `size_t` being able to represent pointer values. Allocation size is computed as `size * nmemb + 16` without overflow checks.

`free_vec` stores `nadd` as `size_t` but iterates with `int ii`; this is harmless for the small expected allocation counts but is technically inconsistent. It warns rather than failing on unknown pointers, so double-free-like mistakes can pass with only stderr output.

Several scalar expected-value computations rely on C signed overflow behavior while trying to model saturating VMX operations. On modern compilers this can be undefined behavior unless optimization and target choices happen to preserve the expected wraparound. The test is intended for a specific PPC/AltiVec environment.

Some float tests use exact equality or broad relative checks against approximate VMX instructions. Those paths are currently disabled by default, but if enabled they may be sensitive to compiler math behavior, NaN handling, and target rounding semantics.

The chunk includes known "not checked" and disabled test blocks. A coverage reader should not count those as full semantic validation even though they appear in the output stream or source.

There are visible typos in diagnostic strings such as "unsigened"; these do not affect behavior but can affect log consumers that match output text exactly.

## Unresolved Cross-Chunk References

The chunk ends at line 9103 inside `part5()` while initializing the second `vec_any_le` unsigned-char scenario. Lines after this chunk complete that scenario, print the unsigned-char `vec_any_le` result, and continue the remaining predicate tests. Any merged per-file report must reconcile this chunk with the continuation of `part5()` rather than treating `vec_any_le` or `part5()` as complete here.

The file-level preprocessor structure is also unresolved in this chunk because `#ifdef ALTIVEC` opened near line 247 is closed after the requested range. The behavior for non-`ALTIVEC` builds and the final closure of `part5()` must be confirmed in later chunks.


### chunk_fe800815c7ee_0002 lines 9104-10408

# Chunk Research: chunk_fe800815c7ee_0002

Source path: `sources/valgrind/none/tests/ppc32/testVMX.c`
Line range: 9104-10408

## Scope

This chunk is the closing portion of `part5()`, the VMX/Altivec predicate test routine. The requested range starts inside a compiler-specific preprocessor branch for a `vec_any_le` unsigned-char testcase and ends at the closing brace of `part5()`.

The visible code repeatedly initializes vector union wrappers, calls VMX predicate intrinsics, computes a scalar lane-by-lane expected boolean, compares the intrinsic result with the scalar result, and prints either `Error` or `OK`. Integer/vector predicate tests are always compiled; floating-point predicate tests are guarded by `#if defined TEST_FLOATS`.

## APIs And Behaviors Covered

- `vec_any_le` is tested for unsigned char, signed short, unsigned short, signed int, unsigned int, and, under `TEST_FLOATS`, float lanes. The scalar oracle uses `<=` over 16 byte lanes, 8 short lanes, or 4 int/float lanes.
- `vec_any_lt` is tested for signed char, unsigned char, signed short, unsigned short, signed int, unsigned int, and optional float lanes. The scalar oracle uses `<`.
- `vec_any_nan` is tested under `TEST_FLOATS` on `vector float`, with scalar expectations based on `isnan(Faux1.e[i])`.
- `vec_any_ne` is tested for signed char, unsigned char, signed short, unsigned short, signed int, unsigned int, and optional float lanes. The scalar oracle uses `!=`.
- `vec_any_nge`, `vec_any_ngt`, `vec_any_nle`, and `vec_any_nlt` are tested under `TEST_FLOATS`. Their scalar expectations explicitly treat any NaN operand as satisfying the predicate, then combine that with the logical negation/complement of the corresponding ordered comparison.
- `vec_any_numeric` is tested under `TEST_FLOATS`, expecting true if any float lane is not NaN.
- `vec_any_out` is tested under `TEST_FLOATS`, expecting true if any lane is NaN, greater than the per-lane bound, or less than the negated per-lane bound.
- `vec_all_nlt` appears once at line 10284, but its result is immediately overwritten by `vec_any_nlt`; in this chunk it has no checked effect beyond forcing the call to be compiled/executed.
- Output is via `printf`, using fixed status strings such as `Function vec_any_lt [type unsigned int]   ===> OK`.

## Control Flow

- The chunk is straight-line test code organized into repeated blocks. Each block resets `err = 0`, runs several concrete vector inputs through one intrinsic, compares results against scalar expectations, and prints one status line.
- Each testcase has the same core flow: initialize `*aux1.v` and `*aux2.v`, call `vec_any_*`, set `bAux = 0`, iterate over all lanes with `for (i=0; i<N; i++)`, OR scalar predicate results into `bAux`, then set `err = 1` or increment it if the intrinsic result differs.
- Lane counts are hard-coded by vector type: 16 for char/unsigned char, 8 for short/unsigned short, and 4 for int/unsigned int/float.
- Compiler portability is handled by preprocessor branches: GCC vector literals use braces, while Mac/XLC-style literals use parentheses.
- `#if defined TEST_FLOATS` removes all floating-point predicate sections unless the macro is enabled.
- The function ends with `return 0;`; the status of individual subtests is reported only through printed messages, not through the return code.

## State And Data Effects

- Local state comes from `part5()` declarations outside this chunk: `TvecChar`, `TvecUChar`, `TvecShort`, `TvecUShort`, `TvecInt`, `TvecUInt`, optional `TvecFloat`, and scalar locals `i`, `err`, `b`, `bAux`, `Iaux`, and `I1`.
- The vector wrapper unions expose both `.v` for the Altivec vector value and `.e[]` for scalar lane inspection.
- The chunk mutates only local test variables. There is no heap allocation, no global mutation, and no file or device I/O.
- Observable side effects are stdout status lines from `printf`.
- Optional float paths depend on `NAN` constants and `isnan` from `<math.h>`.
- The `vec_any_out` tests depend on local constants `Fcons1` and `Fcons2`, declared near the start of `part5()` outside this chunk.

## Dependencies

- The source relies on Altivec/VMX compiler support and headers made available earlier in the file when `ALTIVEC`/compiler macros are selected.
- The chunk depends on typedefs defined earlier in the file for vector union wrappers such as `TvecUChar`, `TvecShort`, `TvecUInt`, and `TvecFloat`.
- The code depends on preprocessor macros `GCC_COMPILER`, `MAC_COMPILER`, `XLC_COMPILER`, and `TEST_FLOATS` to select literal syntax and include optional float tests.
- Standard library dependencies visible here are `printf` from `<stdio.h>` and `isnan`/`NAN` from `<math.h>`.
- `part5()` is declared earlier and called from `main()` outside this chunk as one of the multi-part VMX test sections.

## Risks And Invariants

- The requested range starts at line 9104, inside an `#elif` branch whose matching `#if` begins at line 9101. The chunk is not independently preprocessable.
- Many blocks intentionally repeat the same vector inputs three times. This may be copy/paste redundancy rather than distinct coverage; changing one repeated block without understanding the pattern could alter expected coverage or make printed failures harder to interpret.
- Some visible tests are weak. Several `vec_any_le` and `vec_any_lt` integer blocks use all-false comparisons repeatedly, so they may not exercise true outcomes for those types within this chunk.
- `vec_any_ne` signed-char tests in this range use identical vectors in all three repetitions, so only the false case is covered for signed char here.
- `vec_all_nlt` at line 10284 is not verified because `b` is overwritten immediately by `vec_any_nlt`; this can hide a failure in `vec_all_nlt` while still compiling the call.
- Floating comparisons use direct `==`/`!=`-style scalar logic through relational operators. The selected constants are simple, but any future non-exact or platform-specific values could make expected results sensitive to floating semantics.
- NaN-sensitive predicate expectations are explicit and must match Altivec predicate semantics: unordered comparisons are expected to make `vec_any_nge`, `vec_any_ngt`, `vec_any_nle`, `vec_any_nlt`, and `vec_any_out` return true.
- The function returns `0` even when `err` was set in any subtest. External automation must parse stdout, or failures can be missed.

## Unresolved Cross-Chunk References

- The opening of `part5()`, local variable declarations, vector constants, and initial predicate tests are outside this chunk, mainly before line 9104.
- The `vec_any_le` unsigned-char block begins before this chunk; line 9104 starts mid-preprocessor conditional.
- Typedefs for the `Tvec*` union wrappers and compiler macro setup are outside the requested range.
- The `main()` control flow that calls `part5()` and any harness expectations for stdout are outside this chunk.
- The behavior of compiler builtins/intrinsics such as `vec_any_le`, `vec_any_nlt`, and `vec_any_out` is external to this source file and depends on the selected Altivec implementation.

