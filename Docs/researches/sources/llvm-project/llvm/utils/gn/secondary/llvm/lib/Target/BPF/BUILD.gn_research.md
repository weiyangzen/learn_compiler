# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/BUILD.gn

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/BPF/BUILD.gn`
Purpose: defines the BPF backend and aggregate `group("BPF")`. Key symbols: TableGen for calling conv, DAG/fast/global isel, pseudo lowering, SD node info, register bank; sources include many BPF-specific IR/MI peepholes, DI/static-offset preservation, BTF debug, and GISel pieces. Dependencies: config, Analysis, CodeGen, AsmPrinter, GlobalISel, SelectionDAG, IR, MC, Support, Target, TargetParser. Integration: compact but modern backend with both SelectionDAG and GISel support. Risks/study: BTF debug and verifier-oriented passes likely matter for kernel-facing correctness.
