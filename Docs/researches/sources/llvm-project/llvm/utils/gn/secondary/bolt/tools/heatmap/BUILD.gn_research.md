# Research: sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/heatmap/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/bolt/tools/heatmap/BUILD.gn`
Builds `llvm-bolt-heatmap`, a BOLT visualization/reporting tool. It shares the same heavy deps as `llvm-bolt`, suggesting reuse of rewrite/profile infrastructure rather than a thin reader. Integration role is standalone analysis output; risk is pulling more target/runtime surface than the tool strictly needs.
