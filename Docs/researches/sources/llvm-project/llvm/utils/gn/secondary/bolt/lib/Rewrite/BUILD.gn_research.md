# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Rewrite/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/lib/Rewrite/BUILD.gn`
Builds `LLVMBOLTRewrite`, the top-level rewriting/linking layer. Sources cover pass management, DWARF rewriting, JITLink, build IDs, kernel/Mach-O rewrites, probes, and metadata; optional `AARCH64_AVAILABLE`/`X86_AVAILABLE` defines gate target backends. This is the integration point that turns analyzed binaries into rewritten outputs; risk is target-conditional behavior diverging across configurations.
