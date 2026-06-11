# Research: sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s/chunk-0522e34fa2bd-00001-of-00002_research.md` |
| 2 | 262144-331749 | `Docs/researches/chunks/sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s/chunk-0522e34fa2bd-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0522e34fa2bd-00001-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s`

This chunk is an LLVM MC regression test for 32-bit x86 assembly encoding. It runs `llvm-mc -triple i386-unknown-unknown` with `--show-encoding` and checks the assembly printer plus exact emitted bytes using `FileCheck`. A second RUN line invokes `-output-asm-variant=1` with `INTEL`, though this visible chunk only shows `CHECK` expectations; any `INTEL` expectations are outside this partial view or not visible here.

There are no program symbols, functions, or data definitions. The important “configuration” is the i386 target triple and the explicit expected encodings beside each instruction. The test exercises a wide instruction surface: x87 loads/stores/arithmetic/control, integer ALU groups, sign/zero extension moves, push/pop, flag/control ops, calls/jumps including `notrack`, `setcc`, NOP forms, system/privileged instructions, MMX/SSE/SSE2/SSE3-style packed and scalar operations, VMX memory forms, and the start of SSSE3 `phaddw` coverage.

A recurring pattern is deliberate address-form coverage: complex SIB addressing like `0xdeadbeef(%ebx,%ecx,8)` and absolute 32-bit displacements such as `0x45`, `0x7eed`, `0xbabecafe`, and `0x12345678`. The expected byte arrays validate little-endian displacement/immediate layout, ModRM/SIB selection, opcode extensions, and operand-size/prefix bytes such as `0x66`, `0xf2`, `0xf3`, `0x0f`, and `0x0f 0x38`.

The file integrates with LLVM’s lit test suite as assembler/disassembler-printer coverage for the X86 backend’s MC layer. It guards TableGen instruction definitions, parser aliases, operand-size inference, prefix handling, and encoder logic against regressions. Several checks also validate canonical printing behavior, such as `sal*` printing as `shl*`, `leavel` printing as `leave`, `sysexitl` printing as `sysexit`, and x87 alias/default operand formatting.

Risks are mostly maintenance risks: this is a large golden-output test, so broad encoding or printer changes can create noisy failures. It is also easy to add an instruction with a correct encoding but mismatched printed spelling, whitespace, prefix, or operand-size suffix. The visible chunk ends mid-`phaddw` check, so conclusions about later coverage or `INTEL` checks should not be drawn from this chunk alone.

Study notes: treat each instruction/check pair as an ABI-level contract for emitted machine code. When debugging failures, compare opcode, prefix, ModRM, SIB, displacement, and immediate fields separately; most repeated blocks differ only by opcode extension or address form.

### Chunk 2: `chunk-0522e34fa2bd-00002-of-00002`

## `sources/llvm-project/llvm/test/MC/X86/x86-32-coverage.s`

Purpose: this chunk is the tail of a large LLVM MC 32-bit x86 assembler/disassembler coverage test. It pairs AT&T-syntax assembly instructions with `// CHECK:` expectations for canonical printed operands and exact machine-code encodings. The visible section primarily exercises instruction encoding in 32-bit mode across SSSE3/SSE4/AES/VMX/SVM/system extensions and many addressing/immediate edge cases.

Important symbols/configuration: there are no functions or symbols here; the meaningful “API” is the test pattern. Each source instruction is followed or preceded by FileCheck directives checking mnemonic normalization and byte encoding. The chunk repeatedly uses `%mm3`, `%xmm5`, `%eax/%ecx/%ebx`, absolute displacements such as `0x45`, `0x7eed`, `0xbabecafe`, `0x12345678`, and indexed memory like `0xdeadbeef(%ebx,%ecx,8)` to validate ModRM/SIB/displacement behavior. It also includes named regression references such as `rdar://8017638`, `rdar://7910087`, `radr://7901779`, `radr://7928400`, `radr://7914715`, and `PR13253`.

Dependencies: this file depends on LLVM’s MC assembler/disassembler behavior, X86 instruction tables, and the LLVM lit/FileCheck test harness. The visible checks cover operand parsing, canonical printing, and encodings for `0f 38`/`0f 3a` opcode-map instructions, legacy x87, branch/call/jump forms, virtualization/system instructions, and newer extension instructions such as `clflushopt`, `clwb`, `cldemote`, `movdiri`, `movdir64b`, `enqcmd`, `serialize`, `tdcall`, and `hreset`.

Integration role: as an MC test, this is a regression net for X86 backend tablegen descriptions and parser/printer changes. It ensures AT&T syntax accepted by `llvm-mc` remains stable and that emitted bytes match architecture encoding rules in 32-bit mode. The exact byte checks make this relevant to assembler ABI/tooling compatibility, binary generation, disassembly round-tripping, and instruction database maintenance.

Risks: because the test is exact, harmless-looking printer formatting changes, mnemonic alias changes, operand-size inference changes, or immediate signedness changes can break it. The chunk stresses tricky cases: implicit `%xmm0` operands for `pblendvb`/`blendvpd`/`blendvps`, signed versus unsigned 8-bit immediates for blend/dot-product/insert instructions, address-size overrides for 16-bit addressing operands in 32-bit mode, direct absolute operands versus memory-indirect operands for `call`/`jmp`, and special registers like `%eiz`. Any refactor in X86 operand parsing or instruction aliases should run this test.

Study notes: read the file as a catalog of encoding patterns rather than executable assembly logic. The repeated memory cases show how absolute 32-bit displacements are printed as unsigned decimal in checks, and how little-endian displacement bytes appear in encodings. The MMX versus XMM forms often differ only by operand-size prefix `0x66`. The AES/SSE4 immediate forms demonstrate `0f 3a` plus trailing imm8. The later system-instruction cases are useful examples for prefix-sensitive encodings: `umonitor`, `umwait`, `tpause`, `enqcmd/enqcmds`, `xsusldtrk`, and `tdcall` all validate specific mandatory prefix choices.
