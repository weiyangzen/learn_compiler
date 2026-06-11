# Research: sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_opc_vocab.json

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/test/Analysis/IR2Vec/Inputs/dummy_3D_nonzero_opc_vocab.json`
- Purpose: valid 3D IR2Vec vocabulary where opcode vectors dominate and other sections are mostly zero.
- Key symbols/config: broad opcode coverage, including newer `PtrToAddr`; `Arguments` mostly zero except `ICMP_sge`/etc. with one non-zero entry.
- Dependencies/integration: tests opcode-centric embedding paths.
- Risks/study notes: mixed non-zero sparsity is deliberate; case-sensitive opcode spellings matter.
