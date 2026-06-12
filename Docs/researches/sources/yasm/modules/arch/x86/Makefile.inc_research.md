# Research: sources/yasm/modules/arch/x86/Makefile.inc

## Purpose
`Makefile.inc` is the Automake-style build manifest for Yasm's x86 architecture module. It lists handwritten x86 sources, generated lookup/instruction sources, distribution files, clean rules, and includes the x86 test makefile fragment.

## Important APIs/Data Structures
- `libyasm_a_SOURCES` receives handwritten x86 sources and the public/internal header `x86arch.h`.
- `nodist_libyasm_a_SOURCES` receives generated files `x86cpu.c` and `x86regtmod.c`.
- `YASM_MODULES += arch_x86` registers the module with the build.
- `BUILT_SOURCES`, `EXTRA_DIST`, `MAINTAINERCLEANFILES`, and `CLEANFILES` track generated and distributed instruction/gperf artifacts.
- Rules generate `x86insn_nasm.gperf`, `x86insn_gas.gperf`, `x86insns.c`, `x86insn_nasm.c`, `x86insn_gas.c`, `x86cpu.c`, and `x86regtmod.c`.

## Control Flow
When included by the top-level makefile, this fragment appends x86 module sources to the library and records `arch_x86` as an available module. If Python is available, `gen_x86_insn.py` regenerates instruction tables; otherwise, checked-in gperf files are copied with a warning. The generated gperf inputs are then converted to C by `genperf`, and the fragment finally includes `modules/arch/x86/tests/Makefile.inc` to add x86 tests.

## Dependencies
The fragment depends on the surrounding Automake variables and conventions, optional `HAVE_PYTHON`, `$(PYTHON)`, `gen_x86_insn.py`, distributed fallback gperf files, `genperf$(EXEEXT)`, and source gperf files `modules/arch/x86/x86cpu.gperf` and `modules/arch/x86/x86regtmod.gperf`.

## Integration Points
This is the non-CMake counterpart to `modules/arch/x86/CMakeLists.txt`. It integrates the x86 backend into `libyasm.a`, packages generated and source generator files for distribution, defines cleanup behavior for generated artifacts, and pulls x86 architecture tests into the build.

## Risks
- The Python-unavailable fallback copies only the generated gperf inputs, while `x86insns.c` is listed as a built and distributed source; distribution tarballs must contain compatible generated files.
- Dependency drift with the CMake file can hide build failures in one build system.
- Incorrect clean/dist classifications can either leave stale generated code in the tree or omit required files from release archives.
- The explicit `modules/arch/x86/x86id.c` dependency on generated instruction C files is important for parallel builds and must be preserved.

## Test/Build Signals
Useful signals include successful Automake builds with and without Python, successful generation through `genperf`, `libyasm.a` containing the x86 module objects, distribution checks that include required generated files, clean targets removing generated artifacts, and passing tests from `modules/arch/x86/tests/Makefile.inc`.
