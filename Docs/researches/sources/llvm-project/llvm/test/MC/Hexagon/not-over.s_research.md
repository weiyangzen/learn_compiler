# Research: sources/llvm-project/llvm/test/MC/Hexagon/not-over.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/not-over.s`
Checks that valid packets are not over-rejected as invalid, including fat packets that slim after compound formation. Important scenarios mix loads, new-value compare-jumps, `jumpr lr`, loop packets, and simple full packets; it depends on packet-classification logic rather than encoding bytes. Risk is that it documents expected permissiveness more than exact semantics; study as a non-regression suite for false-positive packet errors.
