# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.h

Source group: `group-006543-42f31df460f2`
Grouped report: `Docs/researches/groups/group-006543-42f31df460f2_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXMCExpr.h`
Purpose: declares the two NVPTX target-expression node types used by the MC layer.

Key symbols/configuration: `NVPTXFloatMCExpr` with `VariantKind`, convenience creators for bf16/f16/f32/f64 constants, and `NVPTXGenericMCSymbolRefExpr` wrapper around `MCSymbolRefExpr`.

Dependencies/integration: subclasses `MCTargetExpr`; both override print/evaluation hooks and always return non-relocatable here.

Risks: `classof` checks only `MCExpr::Target`, so external code must know the concrete type before downcasting.

Study notes: this header is the type boundary between NVPTX asm syntax requirements and LLVM’s generic MC expression system.
