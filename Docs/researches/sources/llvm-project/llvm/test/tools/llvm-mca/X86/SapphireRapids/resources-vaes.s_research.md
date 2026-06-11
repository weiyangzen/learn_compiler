# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-vaes.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-vaes.s`
Purpose: small regression for AVX vector AES instructions on Sapphire Rapids, using 256-bit YMM three-operand forms for encrypt/decrypt and last-round variants.

Important symbols/configuration: `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast` are each tested in register and memory-source forms. The harness remains `llvm-mca -mcpu=sapphirerapids -instruction-tables`.

Dependencies/integration role: verifies that the Sapphire Rapids model assigns identical core costs to the four VAES round instructions and that memory-source versions pick up the expected extra load uOp/resource pressure.

Risks: the file is tiny, so any backend change to VAES scheduling will immediately fail; if EVEX/VEX variants are unified incorrectly elsewhere, this test is one of the few local guards for YMM VAES cost stability.

Study notes: all four register forms are modeled identically (`1` uOp, latency `5`, throughput `0.50`), split evenly across ports 0 and 1; memory forms add the standard load-port footprint without changing the crypto execution cost.
