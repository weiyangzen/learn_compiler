# Research: sources/llvm-project/llvm/test/MC/X86/avx512ifmavl-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512ifmavl-att.s`
This is the VL companion to the IFMA test above, covering XMM and YMM forms of `vpmadd52luq` and `vpmadd52huq` in AT&T syntax. It emphasizes how EVEX `L`/`L'` width changes interact with masking, zeroing, memory broadcast counts (`{1to2}` for XMM, `{1to4}` for YMM), and width-specific displacement thresholds such as `2032/2048` for XMM and `4064/4096` for YMM. Its integration role is verifying that LLVM’s MC layer selects the right tuple type and compressed displacement scaling for VL IFMA, not just the opcode. Risks: there is no ZMM coverage here because that is split into the non-VL file, so cross-file consistency is implicit rather than enforced in one place. Study note: compare this with `avx512ifma-att.s` to understand how the same mnemonic’s legal broadcast count and disp8 scaling change with vector width.
