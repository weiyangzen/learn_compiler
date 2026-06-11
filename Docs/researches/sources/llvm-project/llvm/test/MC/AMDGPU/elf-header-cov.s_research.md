# Research: sources/llvm-project/llvm/test/MC/AMDGPU/elf-header-cov.s

Source group: `group-006755-35947b204b81`
Grouped report: `Docs/researches/groups/group-006755-35947b204b81_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/elf-header-cov.s`
Purpose: verifies `.amdhsa_code_object_version` affects ELF header ABI version only for the HSA OS triple. Important configuration uses `sed` substitution to test code object versions 4 and 5, and negative runs on `amdpal`, `mesa3d`, and bare vendor/os triples where the directive must be unknown. Dependencies are AMDGPU ELF streamer logic, object writer header emission, `llvm-readobj --file-headers`, and triple-specific directive availability. Integration role: ties assembler directives to object-format ABI metadata. Risks/study notes: concise but high-impact for toolchain interoperability because it validates emitted ELF OS/ABI and ABIVersion fields.
