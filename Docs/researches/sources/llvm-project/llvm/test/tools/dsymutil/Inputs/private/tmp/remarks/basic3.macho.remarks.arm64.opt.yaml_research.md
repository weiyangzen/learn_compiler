# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic3.macho.remarks.arm64.opt.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/private/tmp/remarks/basic3.macho.remarks.arm64.opt.yaml`
ARM64 remark input with branching structure: `unused2` and `bar` miss inlining `foo`, `inc` is inlined into `bar`, and instruction-mix entries are split across `entry`, `if.then`, and `if.end` blocks. Its integration value is testing block-granular remark attachment; risk comes from line/column and block-name exactness.
