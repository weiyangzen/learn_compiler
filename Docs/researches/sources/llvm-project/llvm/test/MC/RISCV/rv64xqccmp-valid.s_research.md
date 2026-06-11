# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64xqccmp-valid.s`
Positive coverage for `+xqccmp` compressed move, pop/popret/popretz, push, and pushfp encodings with varied register-list shapes and stack deltas. It deliberately uses `--mattr=-c,+xqccmp` on objdump to isolate this extension from generic compressed decoding; risk/study note is that semantic frame layout effects are not exercised, only encoding/legal form selection.
