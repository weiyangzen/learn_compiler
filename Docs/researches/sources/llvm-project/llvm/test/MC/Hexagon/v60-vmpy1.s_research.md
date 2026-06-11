# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy1.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy1.s`
Companion HVX multiply corpus for non-accumulate base forms across scalar-register and vector-register inputs. Important forms include `vdmpy`, `vrmpy`, `vtmpy`, `vmpyi`, `vmpa`, `vmpyie/o`, `vmpye/o`, and lane-width variants; integration role is broad base-form coverage for vector multiply syntax. Risk is overlap with `v60-vmpy-acc.s`; compare the two to see base vs accumulate families.
