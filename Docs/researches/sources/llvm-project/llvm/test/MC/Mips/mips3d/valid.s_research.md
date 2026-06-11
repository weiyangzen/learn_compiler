# Research: sources/llvm-project/llvm/test/MC/Mips/mips3d/valid.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3d/valid.s`
Minimal positive test for the `mips3d` extension enabled by `-mattr=mips3d` on `mips64r2`. It covers only four instructions (`addr.ps`, `cvt.ps.pw`, `cvt.pw.ps`, `mulr.ps`) and checks exact encodings. This is targeted extension gating; the main gap is that it provides no negative or printer-variant coverage.
