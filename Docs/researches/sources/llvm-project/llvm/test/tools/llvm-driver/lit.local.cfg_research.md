# Research: sources/llvm-project/llvm/test/tools/llvm-driver/lit.local.cfg

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-driver/lit.local.cfg`
- Purpose/role: Enables `lld`-dependent tests only when `lit.llvm.llvm_config.use_lld(required=False)` succeeds.
- Key content: Imports `llvm_config` and adds `lld` feature conditionally.
- Risks/study notes: Standard environment/capability gating for driver tests.
