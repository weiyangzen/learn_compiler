# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-hvc-virt-diagnostics.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-hvc-virt-diagnostics.s`
Virtualization-extension gating test for `hvc #0` and `hvc.w #0` in Thumb. With `+virtualization` they encode identically as wide forms; without it, diagnostics must mention `virtualization-extensions`. The file is a compact feature-check regression.
