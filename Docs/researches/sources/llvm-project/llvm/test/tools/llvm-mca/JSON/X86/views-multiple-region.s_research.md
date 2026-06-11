# Research: sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-multiple-region.s

Source group: `group-007066-c73bdaf16d42`
Grouped report: `Docs/researches/groups/group-007066-c73bdaf16d42_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/JSON/X86/views-multiple-region.s`
- Purpose: checks JSON view generation for nested named MCA regions on Haswell x86. It verifies that region names are preserved as `"foo"` and `"bar"` and that each region gets its own view payload.
- Important symbols/configuration: `--timeline-max-iterations=1 --timeline --all-stats --all-views --json` requests all JSON views plus bounded timeline output. Region markers are nested: `foo` encloses four instructions total, while `bar` encloses only the middle two.
- Dependencies: same lit/`llvm-mca`/`FileCheck`/Python normalization pipeline as other JSON tests. Depends on MCA parser support for named regions and nested begin/end matching.
- Integration role: tests that the region extractor and JSON serializer cooperate correctly when one named region is contained inside another, and that both summary-style and bottleneck-style views are emitted per region.
- Risks: nested-region semantics are easy to regress if parser logic changes. The expected `InstructionIndex` values in `ResourcePressureInfo` and the cycle/dependency metrics assume stable iteration modeling and stable Haswell resource mapping.
- Study notes: `"foo"` is effectively a whole-block view with no bottleneck cycles recorded, while `"bar"` isolates the dependent two-instruction slice and shows register-dependency bottlenecks. Good comparison file for understanding how named subregions affect output scope.
