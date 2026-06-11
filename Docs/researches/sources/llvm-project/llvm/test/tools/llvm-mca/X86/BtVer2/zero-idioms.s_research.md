# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/zero-idioms.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/zero-idioms.s`
- Purpose: broad BtVer2 regression test that many scalar, MMX, SSE, and AVX self-operations are treated as zero idioms or dependency-breaking instructions.
- Important configuration: run uses `-timeline -register-file-stats -iterations=1`; the test checks not just latency/resource use but also physical register mappings.
- Key symbols/data: 71 instructions spanning `sub/xor`, `pcmpgt*`, `psub*`, `psubs*`, `psubus*`, `andn*`, `pandn`, `xor*`, `pxor`, `vpxor`; every checked instruction has `1` uOp, `0` latency, `0.50` throughput, zero resource pressure, and register-file mapping counts remain `0`.
- Dependencies/integration: this exercises zero-idiom recognition across multiple ISA families in `llvm-mca`’s rename/dependency model, not just execution units.
- Risks/study notes: the test is intentionally aggressive; any change to zero-idiom detection, PRF accounting, or treatment of destination-equals-source vector ops will break many lines at once. The contrast between zero latency and the still-present dispatch/retire timeline (`DR`) is the main behavior to study.
