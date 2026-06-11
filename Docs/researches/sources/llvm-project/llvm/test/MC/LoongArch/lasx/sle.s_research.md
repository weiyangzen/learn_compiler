# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/sle.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/sle.s`
Purpose: covers signed/unsigned less-or-equal compare instructions and immediate forms: `xvsle.*`, `xvslei.*`, `xvsle.*u`, and `xvslei.*u`. Role: comparator-family regression across widths and signedness. Study note: the immediate examples include negative signed forms and positive unsigned forms, matching parser expectations.
