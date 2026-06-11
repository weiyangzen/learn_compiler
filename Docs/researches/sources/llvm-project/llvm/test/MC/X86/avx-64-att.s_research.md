# Research: sources/llvm-project/llvm/test/MC/X86/avx-64-att.s

Source group: `group-006965-94fb23d82bd4`
Grouped report: `Docs/researches/groups/group-006965-94fb23d82bd4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-64-att.s`

Purpose: 64-bit companion regression test for AVX-family encoding in AT&T syntax. It validates `llvm-mc -triple x86_64-unknown-unknown --show-encoding` output for extended registers, 64-bit addressing, 64-bit GPR conversions, and AVX/AVX2-era encodings that are specific to or meaningfully different on x86_64.

Important symbols/configuration: same `RUN`/`CHECK` harness, but the corpus stresses high registers (`xmm8+`, `ymm8+`, `r8+`), RIP-relative and stack-relative addressing, mixed 32-bit/64-bit address forms, gather instructions, `vpextrq`/`vpinsrq`, forced `{vex3}` encodings, and alias-sensitive moves such as `vmovq`/`vmovd`. Many checks exist mainly to prove correct VEX prefix byte selection when R/X/B/W bits are involved.

Dependencies: depends on LLVM X86 MC parsing/encoding for 64-bit mode, especially register-extension handling, address-size overrides (`0x67` cases), VEX2 vs VEX3 selection, and canonical pretty-printing of AT&T syntax. FileCheck again locks the backend’s emitted mnemonic and byte stream.

Integration role: this file protects the x86_64 MC encoder against regressions that do not appear in 32-bit mode, especially around high-register access, 64-bit scalar integer conversions, complex SIB encodings, gather addressing, and explicit VEX3 requests. It is effectively a spec-by-example for many edge encodings in LLVM’s assembler.

Risks: same brittleness as the 32-bit file, with extra sensitivity to register-numbering and prefix-selection changes. The breadth is valuable, but the monolithic layout makes maintenance expensive and can obscure why a specific encoding variant is present.

Study notes: focus on how high registers force different VEX prefix bytes, when W/L bits matter, and how the same mnemonic can intentionally encode differently under `{vex3}`. The gather, extract/insert, and mixed-width conversion cases are especially good references for ABI/binary-tooling work because they exercise operand-size, address-size, and register-extension interactions simultaneously.
