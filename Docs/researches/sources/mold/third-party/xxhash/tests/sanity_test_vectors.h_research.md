# Research: sources/mold/third-party/xxhash/tests/sanity_test_vectors.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`
Chunk count: 18

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00001-of-00018_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00002-of-00018_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00003-of-00018_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00004-of-00018_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00005-of-00018_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00006-of-00018_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00007-of-00018_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00008-of-00018_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00009-of-00018_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00010-of-00018_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00011-of-00018_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00012-of-00018_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00013-of-00018_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00014-of-00018_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00015-of-00018_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00016-of-00018_research.md` |
| 17 | 4194304-4456448 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00017-of-00018_research.md` |
| 18 | 4456448-4587988 | `Docs/researches/chunks/sources/mold/third-party/xxhash/tests/sanity_test_vectors.h/chunk-25975022aab9-00018-of-00018_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-25975022aab9-00001-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

Partial header containing precomputed xxHash sanity-test vectors and small test-record type definitions. The visible code defines data carriers for 32-bit, 64-bit, 128-bit hash tests, plus a sample-secret descriptor, then starts a very large `static const` table for `XXH32` expected results.

Important symbols visible:
- `XSUM_testdata32_t`: `{ XSUM_U32 len; XSUM_U32 seed; XSUM_U32 Nresult; }`
- `XSUM_testdata64_t`: `{ XSUM_U32 len; XSUM_U64 seed; XSUM_U64 Nresult; }`
- `XSUM_testdata128_t`: `{ XSUM_U32 len; XSUM_U64 seed; XXH128_hash_t Nresult; }`
- `XSUM_testdata_sample_t`: secret/sample metadata with `seedLen`, `secretLen`, and `byte[SECRET_SAMPLE_NBBYTES]`.
- `SECRET_SAMPLE_NBBYTES`: defaults to `5` unless already defined.
- `SECRET_SIZE_MAX`: defaults to `9867` unless already defined.
- `XSUM_XXH32_testdata[]`: visible entries cover lengths from `0` through `1823` before the chunk cuts off, with two seeds per length: `0x00000000U` and `0x9E3779B1U`.

Dependencies are all external to this chunk: `XSUM_U32`, `XSUM_U64`, `XSUM_U8`, and `XXH128_hash_t` must be defined before this header is compiled. The table is C source data, not generated at runtime, and it relies on exact fixed-width integer semantics and unsigned literal suffixes.

Integration role: this file is a golden-vector include for xxHash test code. Test harnesses can iterate over `XSUM_XXH32_testdata` and verify that hashing a deterministic input buffer of a given `len` and `seed` yields `Nresult`. The 64-bit, 128-bit, and sample structs indicate the same header likely supports multiple xxHash algorithm families, though only the `XXH32` vector array is visible in this chunk.

Risks:
- The chunk ends mid-entry/comment, so the full table structure and closing syntax are unavailable here.
- Any manual edit to a literal silently changes test expectations; this file should be treated as generated or canonical data.
- Tests using this table must use the same input corpus generation as the vector producer, but that generator is not visible in this chunk.
- Large static tables increase compile size and make review-by-eye impractical; validation should come from regenerating or cross-checking vectors.

Study notes: focus on how the consuming sanity test computes input bytes for each `len`, how it derives array length, and whether it validates both one-shot and streaming APIs against the same vectors. The seed `0x9E3779B1` is a notable nonzero stress seed used alongside zero-seed cases.

### Chunk 2: `chunk-25975022aab9-00002-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial slice of a generated/static C header containing XXH32 sanity test vectors for xxHash. It consists entirely of initializer rows of the form `{ length, seed, expected_hash }`, with trailing comments naming sequential entries like `XSUM_XXH32_testdata[3648]`. The visible range covers input lengths roughly `1824` through `3644`, with two vectors per length: one for seed `0x00000000U` and one for seed `0x9E3779B1U`.

Important visible symbols/configuration are the implied `XSUM_XXH32_testdata` table entries and the repeated constants:
- `0x00000000U`: zero seed baseline.
- `0x9E3779B1U`: nonzero seed, likely chosen as a fixed golden-ratio-style test seed.
- Expected outputs are 32-bit unsigned literals with `U` suffix, matching XXH32 result width.

Dependencies are implicit rather than declared in this chunk. The surrounding file must define the array type and opening initializer elsewhere. Consumers likely iterate this table in xxHash tests and compare computed XXH32 results against the stored golden hashes.

Integration role: this is ABI/build-relevant only as test data. It anchors deterministic behavior of the third-party xxHash implementation vendored under `mold`, helping detect accidental changes in hashing behavior, seed handling, length processing, or platform-dependent integer behavior.

Risks:
- The file is large generated data; manual edits are high risk and hard to review.
- A single incorrect literal can create a false regression or mask a real hash bug.
- The chunk begins and ends mid-file, so the table declaration, type names, guards, generator provenance, and consuming test logic are not visible.
- Because entries are densely sequential, formatting or truncation mistakes could break compilation or silently desynchronize comments from data.

Study notes: read this as golden-vector coverage, not algorithm logic. The key pattern is two fixed seeds per byte length, exercising many input sizes across XXH32’s block/tail paths. If updating xxHash or regenerating vectors, prefer the upstream generator or authoritative source rather than hand-editing rows.

### Chunk 3: `chunk-25975022aab9-00003-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

Partial header chunk containing generated/static sanity vectors for xxHash test coverage. The visible data is not executable logic; it is compile-time test fixture content used by xxHash’s test suite to validate deterministic hash outputs.

Important symbols visible:
- `XSUM_XXH32_testdata`: the chunk ends the 32-bit vector table, with entries for input lengths roughly `3644` through `4160`.
- `XSUM_XXH64_testdata`: begins a 64-bit vector table declared as `static const XSUM_testdata64_t XSUM_XXH64_testdata[]`.
- Each vector has the shape `{ length, seed, expected_hash }`.
- Two seeds are repeated per length: zero seed and golden-ratio-style seed `0x9E3779B1`, represented as `U` for 32-bit and `ULL` for 64-bit constants.
- Comments encode stable array indices, e.g. `XSUM_XXH64_testdata[2049]`, which helps detect accidental insertion/removal drift.

Dependencies are implicit: this header depends on prior definitions of `XSUM_testdata64_t` and, for the preceding table, the 32-bit equivalent type. It also depends on the consuming test code knowing what input buffer pattern corresponds to each length. That generation logic is not visible here, so the chunk alone only establishes expected outputs, not how input bytes are produced.

Integration role: this file is a golden-vector source for xxHash sanity tests bundled under mold’s third-party copy of xxhash. In the larger repository, it helps guard against compiler, platform, endian, alignment, integer-width, and optimization regressions in hash implementations used by or shipped with mold.

Risks:
- The file is large and generated-looking; manual edits are high risk because a single changed literal silently redefines expected behavior.
- `static const` header data may increase compile time and object size in each translation unit that includes it, depending on how the tests are structured.
- The chunk boundary starts and ends mid-table, so full array bounds, type definitions, include guards, and consumers are not visible.
- Seed and hash literal suffixes matter for ABI/portability: `U` and `ULL` preserve intended 32-bit/64-bit unsigned constants across compilers.

Study notes:
- Treat this as canonical data, not algorithm documentation.
- To understand failures, inspect the consumer loop that iterates these arrays and the deterministic test input generator.
- Regenerate vectors from the upstream xxhash tooling rather than editing literals by hand.

### Chunk 4: `chunk-25975022aab9-00004-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is generated/static test data for xxHash sanity testing, specifically entries identified by comments as `XSUM_XXH64_testdata[...]`. It contains initializer rows shaped like:

```c
{ length, seed, expected_hash }
```

The visible range covers input lengths from `1026` through a truncated entry at `2450`. For each length, there are two vectors: one with seed `0x0000000000000000ULL` and one with seed `0x000000009E3779B1ULL`. The third field is the expected 64-bit `XXH64` result, also encoded as a `ULL` literal.

Important symbols/configuration visible here are only data-oriented: `XSUM_XXH64_testdata` appears in comments as the vector set name, but the actual array declaration/type is outside this chunk. The constants rely on C/C++ 64-bit unsigned integer literals via `ULL`.

Dependencies are implicit: a consuming test harness must include this header and know the struct/array layout. No executable logic, includes, macros, or function definitions are visible in this slice.

Integration role: these rows act as golden vectors for validating `XXH64` across many adjacent payload sizes and two seeds. The dense length sweep is useful for catching boundary bugs in block processing, tail handling, seed handling, and platform-specific behavior.

Risks: the file is large and highly sensitive to accidental edits; a single changed literal can create false failures or mask a hash regression. The chunk begins and ends mid-file, with the final visible line truncated, so the declaration, surrounding guards, and full vector completeness cannot be verified from this view. Since all values are hard-coded, regeneration provenance matters but is not visible here.

Study notes: treat this as reference data, not logic. When debugging failures against these rows, preserve the tuple order: `length`, `seed`, `expected XXH64`. The comments provide monotonically increasing vector indices and are useful for mapping a failed test index back to a specific length/seed pair.

### Chunk 5: `chunk-25975022aab9-00005-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial view of a large generated-looking C header containing XXH64 sanity test vectors. The visible data is a contiguous sequence of struct/array initializers of the form `{ length, seed, expected_hashULL }`, each annotated with `XSUM_XXH64_testdata[index]`.

Important visible symbols/configuration:
- `XSUM_XXH64_testdata[...]`: referenced in comments as the logical table being initialized.
- Each input length appears twice: once with seed `0x0000000000000000ULL`, once with seed `0x000000009E3779B1ULL`.
- Visible lengths run roughly from `2451` through `3875`, with testdata indices from about `4902` through `7749`.
- Expected outputs are 64-bit unsigned literals with `ULL` suffix, matching XXH64 checksum width.

Dependencies and integration role:
- The chunk depends on surrounding declarations not visible here: the struct type, array name, opening/closing braces, and any include guards.
- It is test data, not algorithm implementation. Its role is to give the xxHash test suite fixed expected XXH64 outputs across many input sizes and seeds.
- Since this lives under `sources/mold/third-party/xxhash/tests`, it likely supports validation of vendored xxHash behavior inside the mold source tree.

Risks:
- Any single value change can silently invalidate a known-answer test or mask a hash regression.
- The file is very large and partially generated; manual editing is high risk.
- Because this chunk starts and ends mid-table, syntax correctness depends entirely on surrounding context.
- Portability depends on `ULL` being accepted and on consumers using compatible 64-bit unsigned types.

Study notes:
- Treat this as canonical fixture data. Review by pattern and generation source, not by hand-checking individual hashes.
- The paired-seed pattern is useful: for each length, tests exercise both zero seed and a nonzero golden-ratio-like seed `0x9E3779B1`.
- When debugging a failed vector, the comment index and length provide the fastest lookup key.

### Chunk 6: `chunk-25975022aab9-00006-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a generated/static C header fragment containing sanity test vectors for xxHash algorithms. It is data-only: no functions or control flow are visible. The entries are initializer rows of the form `{ input_length, seed, expected_hash }`, with unsigned 64-bit constants marked by `ULL`.

Important visible symbols:

- `XSUM_XXH64_testdata`: the chunk begins near the end of this table, covering lengths roughly `3875` through `4160`.
- `XSUM_XXH3_testdata`: a new `static const XSUM_testdata64_t XSUM_XXH3_testdata[]` begins after the XXH64 table closes.
- `XSUM_testdata64_t`: the row type used for 64-bit sanity vectors; its definition is not visible in this chunk.

The visible test pattern is systematic. For each input length, there are two rows: one with seed `0x0000000000000000ULL`, and one with a fixed nonzero seed. XXH64 uses `0x000000009E3779B1ULL` in the visible rows, while XXH3 uses `0x9E3779B185EBCA8DULL`. Each row stores the expected 64-bit digest for that length/seed pair.

Dependencies are implicit: consumers must include the type definition for `XSUM_testdata64_t` and the test harness code that iterates these arrays and compares computed hashes against the expected constants. This header’s integration role is as a golden-vector corpus for regression testing hash correctness across input sizes and seeds, likely guarding optimized/platform-specific xxHash implementations.

Risks and maintenance notes:

- The file is large generated data; manual edits are high risk because a single wrong constant silently invalidates a golden test.
- The chunk starts and ends mid-file, so array declarations, include guards, generator comments, and final table closure are not visible.
- The test data is ABI-relevant only indirectly: it checks stable algorithm outputs, not binary layout, though `XSUM_testdata64_t` field order and integer widths must match these initializers.
- Regenerating vectors should be preferred over hand patching, and changes should be reviewed as generated test fixture updates rather than normal source edits.

Study note: this chunk is useful for understanding xxHash’s sanity strategy: exhaustive-ish coverage over many contiguous lengths, with both zero and fixed nonzero seeds, encoded as static C arrays for fast deterministic test execution.

### Chunk 7: `chunk-25975022aab9-00007-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial view of a generated/static C header containing XXH3 sanity test vectors. The visible content is a long initializer list of records shaped like `{ length, seed, expected_hash }`, with comments naming sequential entries such as `XSUM_XXH3_testdata[2315]` through `XSUM_XXH3_testdata[5194]`.

Important visible configuration/symbols:
- Test input lengths range from about `1157` to `2597` in this chunk.
- Each length appears twice: once with seed `0x0000000000000000ULL`, and once with seed `0x9E3779B185EBCA8DULL`.
- Expected outputs are 64-bit unsigned hash constants using `ULL` suffixes.
- The comments imply these entries belong to an array named `XSUM_XXH3_testdata`, though the declaration/type is outside this chunk.

Dependencies are implicit C/C++ test infrastructure: this header is data-only and depends on consumers knowing the struct layout and how to generate the corresponding input buffer. No includes, macros, functions, or type declarations are visible in this chunk.

Integration role: it serves as golden reference data for verifying XXH3 64-bit hashing behavior over many adjacent input sizes and two fixed seed cases. The dense length coverage is useful for catching boundary bugs in block/chunk processing, tail handling, and seeded-vs-unseeded paths.

Risks:
- The chunk begins and ends mid-file, so array declaration, struct field names, guards, and completeness cannot be verified here.
- Any manual edit to these constants is high risk; a single changed value would create a false failure or mask a regression.
- Tests consuming this table must preserve the exact ordering if they rely on comment indices or array positions.

Study notes:
- Treat this as generated golden data, not algorithmic code.
- The alternating seed pattern is the key structure.
- Length coverage around powers and multiples such as `2048`, `2304`, `2560` is especially relevant for vectorized and block-based XXH3 implementations.

### Chunk 8: `chunk-25975022aab9-00008-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial view of a generated/static C header containing XXH3 64-bit sanity test vectors. The visible data is a long sequence of initializer entries shaped like:

```c
{ input_length, seed, expected_hash }
```

The entries shown cover input lengths roughly `2598` through `4037`, with two vectors per length: one using seed `0x0000000000000000ULL` and one using seed `0x9E3779B185EBCA8DULL`. Comments label each row as `XSUM_XXH3_testdata[index]`, with visible indices from about `5196` through `8075`.

Important visible symbol context is the repeated `XSUM_XXH3_testdata[...]` comment naming, which implies these rows belong to a larger `XSUM_XXH3_testdata` table declared outside this chunk. The actual declaration, element type, include guards, and consumers are not visible here.

Dependencies are purely C integer literal compatibility: values use `ULL` suffixes and 64-bit hexadecimal constants, so consumers need a struct/array element type capable of storing the input size and two 64-bit values. No includes or macros are visible in this chunk.

Integration role is test-data support for XXH3 correctness checks. A test harness likely iterates this table, hashes a deterministic input buffer of the specified length with the given seed, and compares against the expected 64-bit digest. This chunk specifically exercises medium-sized inputs over many consecutive lengths, which is useful for catching boundary, alignment, block-processing, and tail-handling regressions in XXH3.

Risks are mostly maintenance and integrity risks. The table is large and literal-heavy, so accidental edits are hard to review manually. Because the chunk begins and ends mid-file, local syntax cannot be validated from this view; the final visible line is truncated at `{ 4038, 0x0000000`, so this chunk alone is not standalone C. Regenerating vectors from the upstream generator is safer than hand-editing individual hashes.

Study notes: treat this file as golden test data, not algorithm implementation. When debugging failures around this range, compare the failing length/seed pair directly to the corresponding `XSUM_XXH3_testdata` comment index, then inspect the XXH3 long-input path rather than this table unless the vector source itself is suspected.

### Chunk 9: `chunk-25975022aab9-00009-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h` (chunk)

This chunk is test-data-only content for xxHash sanity checks. It finishes a large `XSUM_XXH3_testdata` table and then starts `static const XSUM_testdata64_t XSUM_XXH3_withSecret_testdata[]`, a dense list of expected 64-bit outputs indexed by input length and variant parameters.

Important visible symbols:
- `XSUM_XXH3_testdata[...]`: tail of a prior table, with entries like `{ length, seed, expected_hash }`.
- `XSUM_XXH3_withSecret_testdata[]`: new table for the “with secret” XXH3 mode.
- `XSUM_testdata64_t`: element type, not defined in this chunk; visible usage strongly suggests a 3-field record.
- `0x9E3779B185EBCA8DULL`: repeated seed/value in the tail of the prior XXH3 table.
- `ULL` suffixes: force 64-bit unsigned constants, important for exact ABI-stable test expectations.

Visible data patterns:
- The tail of `XSUM_XXH3_testdata` covers lengths roughly `4038..4160`, usually with two entries per length:
  - one with seed `0x0000000000000000ULL`
  - one with seed `0x9E3779B185EBCA8DULL`
- `XSUM_XXH3_withSecret_testdata` starts at length `0` and increments sequentially.
- In the visible portion of `withSecret`, the middle field is consistently `0`, so the secret variant appears to change hashing mode while keeping that slot fixed in these vectors.
- Per-entry comments encode stable logical indices, e.g. `/* XSUM_XXH3_withSecret_testdata[123] */`, which helps detect accidental reorder/truncation.

Dependencies and integration role:
- This header depends on whatever defines `XSUM_testdata64_t` and on test code that iterates these arrays.
- It integrates as a golden-vector source for deterministic regression testing of xxHash implementations, especially XXH3 normal/seeded/secret-based modes.
- Because this is a header with `static const` arrays, inclusion strategy matters: every translation unit including it gets its own copy.

Risks:
- High maintenance/copy-edit risk: a single wrong hex literal silently invalidates a test case.
- Header duplication risk: `static const` data this large can increase compile time and binary size if included broadly.
- Truncation/merge-conflict risk is nontrivial because the file is mechanically generated-looking and extremely long.
- The semantics of the second field for `withSecret` are not visible here; avoid assuming it is always a seed in all tables.

Study notes:
- Treat this file as generated golden data, not handwritten logic.
- When reading surrounding tests, look for loops that interpret entries as `{len, param, expected}` and for how “with secret” supplies the secret bytes.
- If debugging failures, compare by mode first: plain XXH3 vs seeded XXH3 vs XXH3-with-secret, since this chunk clearly separates those datasets.

### Chunk 10: `chunk-25975022aab9-00010-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a generated-style golden-vector header for xxHash sanity tests. It is data-only: no functions or macros are visible here, just static C initializers that encode expected hashes for known input lengths and seeds.

Important visible symbols:

- Tail of `XSUM_XXH3_withSecret_testdata`: entries for input lengths `2361` through `4160`, all with seed `0x0000000000000000ULL`, each mapped to one expected 64-bit `XXH3` hash using a custom secret.
- Start of `static const XSUM_testdata128_t XSUM_XXH128_testdata[]`: 128-bit expected hash vectors. Visible entries cover lengths `0` through part of `220`.
- `XSUM_XXH128_testdata` uses three seed cases per length:
  - `0x0000000000000000ULL`
  - `0x000000009E3779B1ULL`
  - `0x9E3779B185EBCA8DULL`
- 128-bit outputs are represented as two `ULL` words inside braces, e.g. `{ low_or_first64, high_or_second64 }`; the exact semantic ordering depends on the consumer/type definition, which is not visible in this chunk.

Dependencies and integration:

- Depends on `XSUM_testdata128_t` being defined earlier or by an includer.
- Uses `ULL` suffixed constants, so it expects C/C++ compilation with 64-bit unsigned long long support.
- The arrays are likely consumed by xxHash test code that iterates vectors, computes `XXH3`/`XXH128`, and compares against these expected constants.
- Being `static const` in a header means each including translation unit can get its own internal-copy table; appropriate for test fixtures but potentially large.

Risks:

- These constants are golden outputs; manual edits are high risk and should be regenerated or verified against the upstream generator/test harness.
- The comment indexes, such as `XSUM_XXH128_testdata[300]`, provide a useful consistency check; mismatches between index comments and initializer order can signal corruption.
- For 128-bit vectors, swapping the two 64-bit halves would silently invalidate tests unless the consumer normalizes ordering.
- Large headers like this increase compile memory/time and can hide accidental truncation; this chunk begins and ends mid-file, so include guards, type definitions, and array termination for `XSUM_XXH128_testdata` are not visible.

Study notes:

- Treat this file as ABI/test-vector data rather than algorithm implementation.
- The visible pattern is systematic: length-major order, then seed variants, then expected digest.
- For debugging a failing vector, use the comment index and tuple fields: input length, seed, expected hash words.
- Do not infer algorithm behavior from individual constants; their role is regression validation for deterministic xxHash outputs.

### Chunk 11: `chunk-25975022aab9-00011-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

Partial chunk of a generated/static sanity-test vector table for `XXH128`/`XSUM_XXH128_testdata`. The visible data is a long sequence of C aggregate initializers, each shaped like:

```c
{ input_length, seed, { expected_low64, expected_high64 } }
```

Visible entries cover test-vector comments roughly `XSUM_XXH128_testdata[660]` through `[2846]`, with input lengths increasing from about `220` to `949`. For each length, the table repeats three seed cases:

- `0x0000000000000000ULL`
- `0x000000009E3779B1ULL`
- `0x9E3779B185EBCA8DULL`

The expected result is represented as two `ULL` 64-bit hex words, likely the two halves of a 128-bit hash result. The file is pure data in this chunk: no functions, macros, includes, type declarations, or control flow are visible.

Dependencies are implicit: consumers must define the containing array type and field order before including or compiling this header. The `ULL` suffix means this expects a C/C++ compiler with 64-bit unsigned long long support. The comments provide positional indexes and are useful for detecting accidental insertion, deletion, or reordering.

Integration role: this table is ABI/tooling-relevant as a regression oracle for the bundled `xxhash` implementation inside `mold`. Tests can hash deterministic input buffers of the listed lengths and seeds, then compare against these fixed 128-bit outputs to catch changes in algorithm behavior, endian handling, length handling, or seed processing.

Risks: manual edits are high risk because a single wrong hex digit silently invalidates a test oracle. The chunk begins and ends mid-table, so the declaration name, type, input-data generation method, and closing syntax are not visible. Large headers like this can also increase compile time, but the main correctness risk is preserving exact ordering and value integrity.

Study notes: treat this as generated golden data, not logic. When debugging failures, first identify the vector index, length, and seed from the comment and initializer, then compare which 64-bit half differs. Patterns around boundary lengths may matter for `XXH128` block/tail handling, but only the raw expected outputs are visible here.

### Chunk 12: `chunk-25975022aab9-00012-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a pure test-data segment, not executable logic. It contains a long contiguous slice of XXH128 expected-result vectors, with each entry encoding an input length, a seed, and a 128-bit expected digest split into two `ULL` words. The visible comments label entries as `XSUM_XXH128_testdata[...]`, while the surrounding array context appears to be `M_XXH128_testdata`.

Important visible structure:
- Repeating record form: `{ <len>, <seed>, { <u64>, <u64> } }`
- Input lengths in this chunk advance sequentially from `949` upward into the `1600+` range.
- For each length, the same three seeds recur:
  - `0x0000000000000000ULL`
  - `0x000000009E3779B1ULL`
  - `0x9E3779B185EBCA8DULL`
- The digest payload is represented as two 64-bit limbs, so consumer code must already know the struct field order and how those limbs map to an `XXH128` result.

Dependencies and integration role:
- This header depends on externally defined array/struct types in the including test code; those definitions are not visible here.
- It is an oracle dataset for the xxHash test suite: tests can iterate over these literals and compare computed XXH128 outputs against fixed expected values.
- Because the file is third-party test collateral, it also acts as a regression lock for implementation changes, compiler changes, and possibly cross-platform behavior.

Risks:
- The main risk is representation coupling: if the consumer interprets the two 64-bit words in a different order than intended, tests may fail despite a correct hash core.
- This file is large and mechanically generated-looking, so hand edits are high-risk and hard to review.
- Since only literals are present, corruption or truncation would likely surface only through downstream test failures.

Study notes:
- The visible pattern strongly suggests exhaustive or pseudo-exhaustive coverage over message lengths and a fixed seed set rather than ad hoc spot checks.
- The comments’ monotonically increasing vector IDs are useful for pinpointing failures in test logs.
- There is no algorithmic insight in this chunk itself; the value is in the breadth and determinism of the reference data.

### Chunk 13: `chunk-25975022aab9-00013-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a contiguous middle segment of a large C/C++ header initializer for `XSUM_XXH128_testdata`. It contains golden sanity-test vectors for the `XXH128` hash: each visible row has an input length, a seed, and the expected 128-bit digest represented as two `ULL` 64-bit words.

Important visible structure:
- Entries cover input lengths roughly `1677` through `2405`.
- For almost every full length in view, there are three seed cases:
  - `0x0000000000000000ULL`
  - `0x000000009E3779B1ULL`
  - `0x9E3779B185EBCA8DULL`
- Comments name the logical array index, e.g. `XSUM_XXH128_testdata[6000]`.
- The index pattern appears deterministic: for length `N`, rows map to `3*N + seedOrdinal`, useful for spotting missing or reordered vectors.
- The chunk starts mid-initializer and ends mid-line, so the array declaration, struct type, includes, and closing syntax are not visible.

Dependencies are minimal at this level: only C/C++ integer literal syntax and whatever test harness defines the vector struct and consumes `XSUM_XXH128_testdata`. Integration-wise, this file is test data for the vendored `xxhash` suite under `mold`; it likely guards against algorithm, seed handling, length-boundary, or endian/layout regressions in `XXH128`.

Risks are mostly data integrity risks. A single changed hex literal can silently invalidate or weaken a golden test. The 128-bit expected value ordering must match the consumer’s interpretation of the two 64-bit words. Because this is a huge header, it can also contribute to compile time and test binary size, but no runtime mold behavior is visible here.

Study notes: treat this as generated or canonical data, not hand-authored logic. When reviewing changes, verify row count/order, the length-to-index pattern, seed ordering, and whether the surrounding generator or upstream xxhash source should be the authority for updates.

### Chunk 14: `chunk-25975022aab9-00014-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a generated-looking block of XXH128 sanity test vectors. It is a partial view of a large C/C++ header: the snippet starts mid-entry and ends truncated, so the surrounding declaration, type name, include guards, and consumers are not visible.

The visible data is a dense initializer list for `XSUM_XXH128_testdata[...]` entries. Each row has the shape `{ input_length, seed, { expected_part0, expected_part1 } }`, using `ULL` 64-bit integer literals. The covered input lengths run from about `2405` through `3133`, with three seed variants repeated for each length: `0x0000000000000000ULL`, `0x000000009E3779B1ULL`, and `0x9E3779B185EBCA8DULL`. Comments number entries from roughly `XSUM_XXH128_testdata[7217]` to `XSUM_XXH128_testdata[9400]`.

There are no functions or control flow here. The file’s integration role is as fixed expected-output data for xxHash test code, likely validating XXH128 output stability over many input sizes and seeds. Dependencies are implicit: the surrounding array/struct definition must match this three-field initializer layout, and the compiler must support `unsigned long long` literals.

Risks are mostly data integrity risks. A single changed hex literal can silently invalidate a known-answer test, and the two 64-bit words must stay in the exact order expected by the consuming test harness. Because this is a very large header, it can also affect test compile time and reviewability. Study this as golden-vector coverage rather than handwritten logic: preserve formatting, regenerate from the upstream/test-vector generator when possible, and avoid manual edits unless verifying one exact vector.

### Chunk 15: `chunk-25975022aab9-00015-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial view of a large C/C++ header containing precomputed sanity-test vectors for `XXH128`/`XSUM_XXH128` validation. The visible data is a dense initializer list of records shaped like:

```c
{ length, seed, { low64, high64 } }
```

Each row maps an input length and seed to an expected 128-bit hash represented as two `ULL` 64-bit words. The visible range covers `XSUM_XXH128_testdata` comments roughly from index `9402` through `11571`, with input lengths increasing from about `3134` to `3857`. For each length, there are three seed cases: `0x0000000000000000ULL`, `0x000000009E3779B1ULL`, and `0x9E3779B185EBCA8DULL`.

Important symbols/configuration visible here are the `XSUM_XXH128_testdata[...]` comments, the fixed seed constants, and the expected 128-bit digest pairs. The file depends on surrounding declarations not shown here: the array name, element type, include guards, and any test harness consuming these records are outside the chunk. The `ULL` suffix makes these constants explicitly unsigned 64-bit literals for C/C++ compilation.

Integration role: this header is test data, not algorithm implementation. It likely feeds xxHash sanity tests to detect regressions in `XXH128` behavior, including seed handling and length-dependent block/tail paths. In the `mold` repository, it is third-party xxHash test infrastructure rather than linker logic.

Risks are mostly maintenance and portability risks. The file is huge and generated-looking, so manual edits can silently corrupt expected values. The first and last lines in this chunk are incomplete due to chunk boundaries, so syntax cannot be judged from this excerpt alone. Because the data verifies ABI-observable hash outputs, changing constants without regenerating from a trusted source would weaken regression coverage.

Study notes: read this as golden data. The most useful pattern is three vectors per input length, exercising unseeded, 32-bit-looking seeded, and full 64-bit seeded `XXH128` cases. When debugging a failing sanity test, match the reported vector index or `(length, seed)` pair against this table, then inspect the implementation path for that length boundary rather than treating the constants as handwritten logic.

### Chunk 16: `chunk-25975022aab9-00016-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is generated/static test-vector data for xxHash sanity tests, not executable logic. It contains the tail of `XSUM_XXH128_testdata[]` and the beginning of `static const XSUM_testdata128_t XSUM_XXH128_withSecret_testdata[]`.

Important visible symbols and structure:
- `XSUM_XXH128_testdata[]`: visible entries cover indexes roughly `11573` through `12482`, with input lengths `3857` through `4160`.
- `XSUM_XXH128_withSecret_testdata[]`: starts at index `0`; visible entries cover lengths `0` through a partial `1168`.
- Each element has the form `{ length, seed, { hash_word0, hash_word1 } }`, using `ULL` 64-bit constants.
- Visible seeds in `XSUM_XXH128_testdata[]` repeat per length: `0x0000000000000000ULL`, `0x000000009E3779B1ULL`, and `0x9E3779B185EBCA8DULL`.
- Visible `XSUM_XXH128_withSecret_testdata[]` entries use seed `0x0000000000000000ULL`.

Dependencies and integration role:
- Depends on the `XSUM_testdata128_t` type being defined elsewhere in the same header or included test infrastructure.
- Intended to be consumed by xxHash test code that iterates these arrays and compares computed XXH128 results against known expected 128-bit outputs.
- The `withSecret` array is specifically for XXH128 variants using a supplied secret; the secret itself and validation loop are not visible in this chunk.

Risks:
- This is high-volume golden data. Any manual edit, reformatting bug, truncation, or word-order swap can create false test failures or mask implementation regressions.
- The chunk begins and ends mid-file; include guards, typedefs, earlier arrays, closing braces, and consumer code are not visible.
- Hash word ordering is ABI/test-contract sensitive; callers must interpret the two `uint64`-sized words exactly as the generator/test harness expects.
- Large `static const` arrays in a header can increase compile time and object size for each translation unit that includes them, depending on how the full file is used.

Study notes:
- Treat comments like `/* XSUM_XXH128_testdata[12000] */` as index anchors for auditing generated data.
- Length coverage here is dense and includes boundary-adjacent values around `4096`, useful for catching block-size, tail, and secret-handling regressions.
- Do not derive algorithm behavior from these constants alone; they are fixtures, not implementation.

### Chunk 17: `chunk-25975022aab9-00017-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is a partial view of a generated/static sanity-test vector header for xxHash. The visible data is a long sequence of initializer rows labeled in comments as `XSUM_XXH128_withSecret_testdata[...]`, covering the tail of entry `1168`, complete entries `1169` through `3168`, and the beginning of `3169`.

Important visible structure:

- Each row has the form `{ n, 0x0000000000000000ULL, { 0x...ULL, 0x...ULL } }`.
- The first field increments monotonically and matches the comment index.
- The second field is always zero in this chunk.
- The third field is a pair of 64-bit unsigned constants, likely representing the expected 128-bit hash result split into two `ULL` words.
- Constants use the `ULL` suffix, so consumers depend on C/C++ unsigned 64-bit integer literal handling.

Dependencies are not visible in this chunk, but the data clearly depends on surrounding declarations elsewhere in the same header or including test code: the element type, array name, and any xxHash-specific result type are outside the provided range.

Integration role: this is reference data for sanity/regression tests of `XXH128` using a secret, probably consumed by a test loop that recomputes hashes and compares against these expected pairs. Because the vector set is dense and sequential, it likely exercises many input lengths or case indices.

Risks and maintenance notes:

- The chunk begins and ends mid-initializer context, so array boundaries, type definitions, and final syntax cannot be verified here.
- Any accidental edit to a hex literal silently changes the oracle and can invalidate test coverage.
- The order of the two 64-bit words is semantically important; do not swap them unless the consuming type definition proves the order.
- The file is large generated data, so manual formatting changes add review noise and risk.
- Since all visible second fields are zero, tests may not cover nonzero values for that field in this range.

Study notes: treat this file as a golden-vector artifact, not algorithmic implementation. When debugging failures, inspect the consumer loop and result comparison semantics before assuming these literals are wrong.

### Chunk 18: `chunk-25975022aab9-00018-of-00018`

## `sources/mold/third-party/xxhash/tests/sanity_test_vectors.h`

This chunk is generated/static sanity-test data for xxHash, not executable logic. It contains the tail of `XSUM_XXH128_withSecret_testdata`, with entries indexed roughly `3169` through `4160`, followed by a complete visible array:

`static const XSUM_testdata_sample_t XSUM_XXH3_generateSecret_testdata[]`

Important visible symbols/configuration:
- `XSUM_XXH128_withSecret_testdata`: stores expected 128-bit hash outputs as two `ULL` 64-bit words for many input sizes/cases. The second field is consistently `0x0000000000000000ULL` in this chunk.
- `XSUM_XXH3_generateSecret_testdata`: stores samples for generated-secret testing. Each row has two numeric parameters and a 5-byte expected sample, e.g. seed/length-like values such as `0`, `1`, `135`, `692` crossed with `192`, `240`, `277`, `9867`.
- `XSUM_testdata_sample_t`: required type, defined outside this chunk.
- Constants use `ULL`, so this header depends on a C/C++ compiler accepting unsigned long long integer literals.

Dependencies and integration role:
- Intended to be included by xxhash sanity-test code.
- Acts as an oracle table: implementation outputs are compared byte-for-byte or word-for-word against these fixed vectors.
- Relevant to mold only through the vendored `third-party/xxhash` test suite; this chunk does not appear to affect linker runtime behavior directly.

Risks:
- Any manual edit to constants can silently invalidate test coverage or create false failures.
- Word ordering in the 128-bit result tuples matters; consumers must interpret the two 64-bit fields consistently.
- The chunk begins mid-entry, so the first visible line is incomplete and should not be studied as a standalone initializer.
- Large generated headers can be noisy in diffs; regeneration should be preferred over hand-maintenance.

Study notes:
- Treat this file as test fixture data.
- The useful thing to understand is the shape of the vectors, not the individual hash values.
- `XSUM_XXH3_generateSecret_testdata` specifically validates secret generation behavior across several input parameter combinations and expected byte samples.
