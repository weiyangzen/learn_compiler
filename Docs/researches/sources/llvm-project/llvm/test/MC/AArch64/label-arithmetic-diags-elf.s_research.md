# Research: sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-diags-elf.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-diags-elf.s`
Purpose: negative ELF label-arithmetic coverage using split-file inputs. Important cases are out-of-range byte constants, oversized add/cmp immediates, undefined subtraction operands, nonrelocatable `#:lo12:` expressions, and cross-section differences; integration is ELF expression evaluation and fixup validation.
