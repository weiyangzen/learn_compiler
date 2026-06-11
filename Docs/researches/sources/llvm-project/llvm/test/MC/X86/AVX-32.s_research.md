# Research: sources/llvm-project/llvm/test/MC/X86/AVX-32.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/AVX-32.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX-32.s/chunk-2ab99e8f7b38-00001-of-00002_research.md` |
| 2 | 262144-345590 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/AVX-32.s/chunk-2ab99e8f7b38-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2ab99e8f7b38-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/AVX-32.s` (partial chunk)

- **Purpose:** This is an LLVM MC-layer assembler encoding regression test for **32-bit X86 AVX instructions**. The `// RUN:` line drives `llvm-mc -triple i386-unknown-unknown --show-encoding` and pipes output to `FileCheck`, so the file validates that textual AVX assembly lowers to the exact expected machine-code bytes.

- **Important visible constructs:**
  - `// RUN:` defines the test harness contract.
  - `// CHECK:` lines assert both normalized disassembly text and raw byte encodings.
  - `{vex3}` appears early to force a **3-byte VEX prefix** for `vaddpd`, contrasting with the default 2-byte VEX form and proving prefix-selection logic.
  - The file is essentially a long table of instruction/encoding pairs, not executable program logic.

- **Coverage pattern in this chunk:** The visible portion systematically exercises many AVX/SSE-transition instructions across repeated operand forms:
  - Arithmetic/logic: `vadd*`, `vaddsub*`, `vand*`, `vor*`, `vdiv*`, `vmul*`, `vmax*`, `vmin*`
  - Blends/permutations: `vblend*`, `vperm*`, `vpshuf*`, `vpalignr`
  - Broadcast/extract/insert: `vbroadcast*`, `vextract*`, `vinsert*`, `vpextr*`, `vpinsr*`
  - Conversion/comparison: `vcvt*`, `vcomis*`, `vcmpeq*`
  - Moves/load-store: `vmov*`, `vlddqu`, `vldmxcsr`, `vmaskmov*`, `vmovnt*`
  - Integer/vector ops: `vpabs*`, `vpadd*`, `vpack*`, `vpcmp*`, `vpmovsx*`, `vpmovzx*`, `vpmul*`
  - String/SSE4.2-style vector compare forms: `vpcmpestri/m`, `vpcmpistri/m`

- **Operand/configuration dimensions being tested:**
  - Register widths: `%xmm1` and `%ymm4`
  - Addressing modes:
    - base+index+scale+disp32: `(%edx,%eax,4)` with both positive and negative 32-bit displacements
    - base-only disp32: `485498096(%edx)`
    - absolute disp32: `485498096`
    - disp8 indexed: `64(%edx,%eax)`
    - base-only no displacement: `(%edx)`
    - register-register forms
  - Immediate-bearing encodings: e.g. `vblendpd $0`, `vdppd $0`, `vpermilpd $0`, `vpextr* $0`
  - Load vs store encodings for move/extract/mask instructions

- **Dependencies and integration role:**
  - Depends on LLVM’s **MC assembler/disassembler output format**, `llvm-mc`, and `FileCheck`.
  - Integrates into LLVM’s `llvm/test/MC/X86` suite as a **golden encoding oracle** for AVX on 32-bit targets.
  - This test primarily guards the X86 backend pieces that choose:
    - VEX prefix form (`0xC5` vs `0xC4`)
    - opcode bytes
    - ModRM/SIB formation
    - displacement sizing/encoding
    - immediate placement

- **Notable study points from the chunk:**
  - The same mnemonic is repeated over many addressing forms; this is intentional and reveals how only ModRM/SIB/displacement bytes change while opcode/VEX structure stays stable.
  - The first `vaddpd` pair is especially instructive for learning LLVM’s VEX-prefix policy:
    - default encoding uses a 2-byte VEX prefix
    - `{vex3}` forces the longer 3-byte form for the same semantic instruction
  - Immediate-controlled AVX instructions show the immediate byte appended at the end of the encoding.
  - Absolute memory operands in 32-bit mode are explicitly tested, which matters for legacy X86 addressing behavior.

- **Risks / maintenance concerns:**
  - This is a very large golden file and is inherently brittle: any intentional printer/encoding formatting change can require mass updates.
  - Coverage is broad but shallow per mnemonic: it validates exact bytes, not semantic execution.
  - Register choices are narrow (`%xmm1`, `%ymm4`, `%edx/%eax`), so this chunk mainly tests encoding classes, not all register-number edge cases.
  - The provided chunk ends mid-file (`vpshufd` section), so completeness of the full instruction set coverage cannot be judged from this partial view alone.

- **Study notes:**
  - Best read as a pattern catalog, not line-by-line prose.
  - Compare one instruction across all operand shapes first, then compare neighboring instruction families.
  - Useful anchors:
    - `vaddpd` for basic AVX 2-byte vs 3-byte VEX behavior
    - `vmov*` families for load/store opcode asymmetry
    - `vblend*` / `vperm*` for immediate-bearing encodings
    - `vp*` integer ops for SSE4/AVX transition coverage in MC encoding tests

### Chunk 2: `chunk-2ab99e8f7b38-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/AVX-32.s`

This chunk is an LLVM MC assembler/disassembler regression test for 32-bit x86 AVX instruction encodings. It consists of AT&T-syntax AVX instructions paired with `// CHECK:` expectations for the printed instruction and exact machine-code byte encoding.

Important covered instruction families include packed shuffle/sign/shift/subtract/unpack/xor operations, reciprocal/sqrt/rounding operations, MXCSR store, test/compare-style operations, and AVX state-management instructions: `vzeroall` and `vzeroupper`. The test exercises both `%xmm` and `%ymm` forms where applicable, immediate operands such as `$0`, register operands, and several 32-bit addressing modes.

The key configuration is implicit in the FileCheck-style comments. Each instruction is expected to assemble to the listed byte sequence, including VEX prefixes such as `0xc5` and `0xc4`, opcode bytes, ModRM/SIB bytes, displacement bytes, and immediate bytes. Addressing coverage repeatedly checks:
- negative 32-bit displacement with base/index/scale: `-485498096(%edx,%eax,4)`
- positive 32-bit displacement with base/index/scale
- base plus displacement: `485498096(%edx)`
- absolute displacement: `485498096`
- small displacement with base/index: `64(%edx,%eax)`
- base-only memory: `(%edx)`
- register-only forms

Dependencies are external to the snippet: this file is intended to be run by LLVM’s lit/FileCheck test infrastructure against LLVM MC tools, likely `llvm-mc` and/or an integrated disassembler pipeline. The visible code itself has no functions or reusable symbols; the “symbols” are instruction mnemonics, operands, and expected encodings.

Its integration role is to lock down AVX 32-bit encoding behavior in the X86 backend’s MC layer. It validates instruction matching, operand parsing, VEX prefix selection, register encoding, memory addressing encoding, immediate emission, and XMM/YMM width distinctions. For example, many XMM/YMM pairs differ only in VEX prefix bits and ModRM register fields, making this useful for catching subtle encoder regressions.

Risks and maintenance concerns:
- The file is highly repetitive, so copy/paste errors in either an instruction or expected encoding are plausible.
- Because expectations are byte-exact, legitimate assembler-printer changes or encoding policy changes will require careful updates.
- This chunk starts mid-file, with an apparent truncated leading line (`hufd ...`), so full RUN lines and earlier context are unavailable here.
- The test validates assembly encoding, not instruction semantics or runtime behavior.

Study notes: focus on how AT&T operand order maps to VEX `vvvv`, ModRM `reg/rm`, and immediate bytes. The repeated address forms are a useful compact reference for 32-bit ModRM/SIB/displacement encoding under AVX. The final `vzeroall` and `vzeroupper` cases are simple sentinel checks for no-operand AVX instructions and their distinct VEX prefixes.
