# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-movbe.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-movbe.s`
Purpose: verifies Znver4 modeling for endian-swapping memory moves in 16/32/64-bit forms.

Important symbols/configuration: six instructions cover store and load directions for `movbe` with `%cx/%ecx/%rcx` and `(%rax)`.

Dependencies/integration: relies on the move-endian instruction definitions plus normal AGU/LSU/load/store resources.

Observed model behavior: store forms are `2` uOps, latency `1`, throughput `1.00`, and consume AGUs, ALUs, LSUs, and store resources. Load forms are `1` uOp with `MayLoad`; word load latency is `4`, dword/qword are `5`, and dword/qword loads have better ALU throughput (`0.33`) than the word form (`1.00`).

Risks/study notes: useful for spotting asymmetric modeling between load and store forms. Because the file is tiny, any scheduler change will be very visible.
