# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/macros.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/macros.hpp`
Defines frequently used math macros: `MYMAX`, `MYMIN`, `VDOT`, `RAYPNT`, `VSUB`, `VCROSS`. Integration role is performance-oriented inline math across geometry, shading, and intersection code. Risks: macro argument side effects are possible, style is inconsistent with function-based vector helpers, and duplicate naming conventions (`VCROSS` vs `VCross`) coexist.
