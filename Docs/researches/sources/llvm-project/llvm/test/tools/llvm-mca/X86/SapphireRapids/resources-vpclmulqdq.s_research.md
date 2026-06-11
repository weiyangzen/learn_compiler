# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-vpclmulqdq.s

Source group: `group-007142-2bfdafcd12ea`
Grouped report: `Docs/researches/groups/group-007142-2bfdafcd12ea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-vpclmulqdq.s`
Purpose: focused regression for the AVX carry-less multiply instruction `vpclmulqdq` in 256-bit form.

Important symbols/configuration: only two cases are checked, register-source and memory-source, both with immediate selector `$11`. The `CHECK` tables show a single execution resource on port 5 plus the normal load overhead for the memory form.

Dependencies/integration role: acts as a pinpoint scheduler lock for a cryptography-relevant instruction that often appears with VAES in GHASH/AES-GCM style kernels.

Risks: because coverage is intentionally minimal, it only guards this one width/form/immediate pattern; if other widths or encodings drift, this file will not catch them. Still, it is a strong canary for the basic Sapphire Rapids `vpclmulqdq` model.

Study notes: register form is `1` uOp, latency `3`, throughput `1.00`; memory form adds one uOp and load pressure but leaves the core multiply on port 5.
