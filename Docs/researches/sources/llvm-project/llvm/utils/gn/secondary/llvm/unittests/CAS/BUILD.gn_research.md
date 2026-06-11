# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CAS/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/unittests/CAS/BUILD.gn`
Defines `CASTests` against `CAS`, `Support`, and `Testing/Support`, with extra on-disk CAS tests gated by `llvm_enable_ondisk_cas`. Role is to partition memory-only and persistent-CAS coverage at build time. Risk/study: conditional source inclusion means test coverage changes materially with config.
