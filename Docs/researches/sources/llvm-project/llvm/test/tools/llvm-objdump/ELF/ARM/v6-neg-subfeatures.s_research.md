# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-neg-subfeatures.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6-neg-subfeatures.s`
Purpose: negative test showing that EABI attributes can suppress disassembly even when assembly used `-mattr=+vfp2`. The key contradiction is `.eabi_attribute Tag_FP_arch, 1` with `vadd.f32`; expected output is `unknown`. Integration role is attribute-driven feature filtering at disassembly time; risk is confusing assembler-capability vs object-advertised-capability paths.
