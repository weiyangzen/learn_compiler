# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9a-tlbip.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9a-tlbip.s`
- Purpose: comprehensive positive/negative test for `tlbip` aliases over `sysp` encodings, with split gating between `+d128` and `+tlbid`.
- Important symbols/configuration: early section requires `+d128` for classic paired-register `tlbip` forms; later section allows `+tlbid`-only assembly for `*is`/`*os` variants. Covers `IPAS2*`, `VAE*`, `VALE*`, `VAAE*`, `VAALE*`, `RVAE*`, `RVALE*`, `RIPAS2*` across EL1/2/3 and NXS/IS/OS combinations.
- Dependencies: runs with `+d128`, without features, and with `+tlbid` only; disassembly without `+d128` falls back to raw `sysp`. Check ordering relies on combined stdout/stderr comments noted in-file.
- Integration role: this is the most complete alias-mapping regression for `tlbip`, verifying feature gating, printed mnemonic selection, and exact opfield translation from `sysp`.
- Risks/study notes: very alias-heavy and therefore brittle to canonical-printer changes. The comment about keeping failing cases first matters: the test intentionally depends on stderr/stdout ordering from `2>&1`, so restructuring cases can silently break FileCheck matching.
