# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/aesd.s`
Positive encoding test for `aesd z?.b, z?.b, z?.b` under `+sve2-aes`, `+sve2,+sve-aes`, and `+ssve-aes,+sve-aes`. It is mainly a feature-gating matrix test: same instruction accepted under multiple extension spellings and rejected under plain `+sme`.
