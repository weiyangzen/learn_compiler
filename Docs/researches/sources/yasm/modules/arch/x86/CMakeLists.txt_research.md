# Research: sources/yasm/modules/arch/x86/CMakeLists.txt

## Purpose
`CMakeLists.txt` describes how the CMake build generates and compiles Yasm's x86 architecture module support files. It wires Python-generated instruction tables, gperf-generated lookup tables, and the handwritten x86 architecture sources into the `arch_x86` module.

## Important APIs/Data Structures
- `ADD_CUSTOM_COMMAND` generates `x86insns.c`, `x86insn_gas.gperf`, and `x86insn_nasm.gperf` by running `arch/x86/gen_x86_insn.py`.
- `YASM_GENPERF` converts `x86cpu.gperf`, `x86regtmod.gperf`, and generated instruction gperf files into C lookup sources.
- `YASM_ADD_MODULE(arch_x86 ...)` registers the x86 module with handwritten sources `x86arch.c`, `x86bc.c`, `x86expr.c`, and `x86id.c`, plus generated `x86cpu.c` and `x86regtmod.c`.
- `insn_DEPS` groups generated instruction sources used as object dependencies.
- `SET_SOURCE_FILES_PROPERTIES(... OBJECT_DEPENDS ...)` forces `arch/x86/x86id.c` to wait for generated instruction tables.

## Control Flow
At CMake generation time, the file declares custom build steps rather than running them immediately. During the build, Python first emits the instruction C file and gperf inputs, `YASM_GENPERF` transforms all gperf tables into C sources, `YASM_ADD_MODULE` compiles the module sources, and the explicit object dependency ensures `x86id.c` is not compiled before instruction-generation outputs exist.

## Dependencies
The build depends on `${PYTHON_EXECUTABLE}`, `arch/x86/gen_x86_insn.py`, the source gperf inputs `x86cpu.gperf` and `x86regtmod.gperf`, generated NASM/GAS instruction gperf files, and CMake helper macros `YASM_GENPERF` and `YASM_ADD_MODULE` defined by the surrounding Yasm CMake infrastructure.

## Integration Points
This file is the CMake-side integration point for the x86 architecture backend. It must remain consistent with the Automake manifest in `modules/arch/x86/Makefile.inc`, because both describe the same handwritten and generated module sources for different build systems.

## Risks
- Missing dependencies on generated files can cause parallel CMake builds to compile `x86id.c` before instruction tables are ready.
- Source-list drift between CMake and Automake can make one build system succeed while the other fails.
- Python or gperf-generation failures block x86 module builds because the generated instruction and lookup sources are compile inputs.
- Renaming generated outputs requires coordinated updates to the custom command, `YASM_GENPERF` calls, and `insn_DEPS`.

## Test/Build Signals
Strong signals are a successful CMake build with `arch_x86` enabled, generated `x86insns.c`, `x86insn_nasm.c`, `x86insn_gas.c`, `x86cpu.c`, and `x86regtmod.c` present in the build tree, no parallel-build dependency races, and passing x86 assembler tests that exercise both NASM and GAS instruction lookup.
