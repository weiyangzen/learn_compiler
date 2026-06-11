# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-ssse3.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-ssse3.s`
- Purpose: regression test for SSSE3 scheduling/resource data across both MMX and XMM encodings.
- Important coverage: absolute value (`pabs*`), byte align (`palignr`), horizontal add/sub families (`phadd*`, `phsub*`), mixed multiply-add and rounded multiply (`pmaddubsw`, `pmulhrsw`), byte shuffle (`pshufb`), and sign ops (`psign*`).
- Visible configuration details: many basic SSSE3 transforms are modeled as cheap 1-uop, `0.50` throughput ops, while horizontal add/sub instructions expand to `3` or `4` uops and `1.50` throughput. MMX memory forms generally show one cycle less latency than XMM memory forms.
- Dependencies/integration: standard `llvm-mca` golden-file structure; also exercises opcode families that exist in both MMX and XMM register classes.
- Risks/study notes: the MMX/XMM duplication is the main value here. If one encoding family regresses while the other stays stable, this file should localize it quickly.
