# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512dq.s

Source group: `group-007119-a76944769117`
Grouped report: `Docs/researches/groups/group-007119-a76944769117_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512dq.s`

- Purpose: `llvm-mca` regression test for Ice Lake Server AVX-512 DQ scheduling data. It covers a broad slice of mask-register ops, full-width `zmm` logic/broadcast/convert instructions, insert/extract ops, FP classification, range/reduce instructions, and `vpmullq`.
- Important configuration: same fixed `RUN:` contract as the previous file, so all expectations are specific to `icelake-server` instruction tables. The `CHECK` blocks validate instruction metrics plus aggregate and per-instruction resource pressure.
- Important symbols/instruction groups:
  - Mask ops: `kadd*`, `kand*`, `kmovb`, `knotb`, `korb`, `kortestb`, `kshift*`, `ktest*`, `kxor*`.
  - Vector logic: `vandn*`, `vand*`, `vor*`, `vxor*`.
  - Broadcasts: `vbroadcastf32x2/x8`, `vbroadcastf64x2`, `vbroadcasti32x2/x8`, `vbroadcasti64x2`.
  - Conversions: `vcvt*qq*`, `vcvtt*qq*`, `vcvtuqq*` families with masked and broadcast-memory forms.
  - Lane movement: `vextract*`, `vinsert*`, `vpextr*`, `vpinsr*`.
  - Classification/reduction/range: `vfpclass*`, `vrange*`, `vreduce*`.
  - Mask/vector moves: `vpmovm2d/q`, `vpmovd2m`, `vpmovq2m`.
  - Arithmetic hotspot: `vpmullq`.
- Dependencies: relies on `llvm-mca`, `FileCheck`, EVEX syntax support, and the Ice Lake Server X86 scheduling/resource model. Special encodings like `{sae}`, `{k1}`, `{z}`, scalar/vector mixed widths, and broadcast-memory forms all exercise backend modeling paths.
- Integration role: this is a high-coverage backend scheduling fixture for AVX-512 DQ. It validates that LLVM’s machine model assigns consistent load/store flags, uop counts, latencies, and port usage across many encoding variants of the same semantic families.
- Visible performance/model notes:
  - Most logical ops (`vand*`, `vor*`, `vxor*`) are modeled as cheap `1`-uop vector ALU operations, with memory forms adding load pressure.
  - Broadcast and insert-from-memory forms commonly split pressure across ALU plus load ports.
  - Conversion families are more varied: many `zmm` register forms are cheap in throughput but memory forms add latency and load-port usage; `ps<->qq` conversions often consume more uops than `pd<->qq`.
  - `vpmullq` stands out as the expensive integer-vector op here (`3` uops, `15` latency for register form, `22` for memory form).
  - Aggregate pressure shows the test intentionally stresses many execution resources, especially `ICXPort0`, `ICXPort5`, and load ports `ICXPort2/3`.
- Risks:
  - This file is especially fragile because of its size and the sheer number of numeric expectations; scheduler retuning will cause a large diff surface.
  - Coverage is wide but still schedule-only: it will not catch semantic bugs in instruction lowering or encoding if the modeled metrics stay unchanged.
  - Alias/spelling normalization matters: the checks include printed canonical forms such as decimal immediates (`$171`) and reordered mask/zeroing text, so output-format changes can fail the test even when the model is correct.
- Study notes: the file is best read by family, not linearly. Each family establishes a pattern across register, memory, broadcast-memory, mask, zeroing, and sometimes `{sae}` forms; the interesting part is where those variants do or do not change uop count, latency, and port distribution.
