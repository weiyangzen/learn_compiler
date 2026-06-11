# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrMemory.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrMemory.td`
Defines scalar memory access patterns for loads/stores and memory-size/grow ops. The important machinery is `AddrOps32`/`AddrOps64` complex patterns for splitting static offsets from dynamic addresses, paired A32/A64 load/store multiclasses, extending/truncating memory ops, and `HasFP16`-gated half-precision memory instructions. It integrates tightly with SelectionDAG load/store nodes via `LoadPat`/`StorePat`, and with the operand/mapping infrastructure from `WebAssemblyInstrInfo.td`. Risks/study notes: comments note current syntax-vs-binary operand-order mismatch, alignment is present but still TODO-shaped (“optional alignment”), and address selection is a critical hidden dependency because many later patterns assume `SelectAddrOperands{32,64}` normalize addressing correctly.
