# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse41.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-sse41.s`
Purpose: Sapphire Rapids regression for SSE4.1 instructions: blends, dot products, extract/insert lane ops, `movntdqa`, SAD/minpos operations, widened sign/zero-extends, integer min/max, test/round instructions, and integer multiply variants.

Important symbols/configuration: same `RUN` line and `CHECK` schema. Notable printed forms include implicit-mask canonicalization for `blendvpd/blendvps/pblendvb` (`%xmm0` appears twice in checked output), and store forms for extraction instructions (`extractps`, `pextr*`) explicitly exercise `MayStore`.

Dependencies/integration role: covers a mixed bag of SSE4.1 features that are easy to regress because they combine shuffle, integer ALU, load/store, and special semantics. This file is the main instruction-table lock for those encodings on Sapphire Rapids.

Risks: dot-product instructions (`dppd`, `dpps`) are structurally complex and heavily multi-uop; extraction/insertion/store forms have more varied port mixes than ordinary ALU ops; `movntdqa` and `round*` are special-purpose instructions whose modeled costs can drift if backend tables are normalized too aggressively.

Study notes: many widen/narrow, min/max, and blend ops are cheap single-uop instructions; `pmulld` is notably heavier than `pmuldq`; `pextrb` store form is much more expensive than register extraction; `round*` use two uops even for register forms, unlike most simple shuffles/blends.
