# Research: sources/meson/mesonbuild/compilers/mixins/metrowerks.py

## Purpose

This file implements Metrowerks/Freescale Embedded C/C++ compiler behavior. It provides large ARM and embedded PowerPC instruction-set maps, warning/optimization/debug flags, cross-only validation, dependency-file behavior, PCH syntax, Unix argument conversion, and path normalization.

## Important APIs/Data Structures

Instruction maps include `mwccarm_instruction_set_args`, `mwcceppc_instruction_set_args`, `mwasmarm_instruction_set_args`, and `mwasmeppc_instruction_set_args`. `mwcc_optimization_args` and `mwcc_debug_args` map build settings. `MetrowerksCompiler` sets `id = 'mwcc'` and `USED_FOR_SEPARATE_LINKING_STEP = False`, then implements the compiler command surface.

## Control Flow

Construction rejects non-cross builds, sets limited base options, and installs warning levels. Dependency generation uses `-gccdep -MD`, while `depfile_for_object()` predicts older compiler depfile names. `_unix_args_to_native()` keeps `-D`/`-I`, drops rpath/search-dir/`-L` inputs, and returns the resulting native arguments. PCH use relies on `-prefix <header>.mch`.

## Dependencies

The module depends on `os`, typing, `EnvironmentException`, and `OptionKey`. Type-only imports reference `MachineInfo`, `Compiler`, and `CompileCheckMode`.

## Integration Points

`detect.py` selects Metrowerks C/C++ and assembler classes from `Metrowerks` or `Freescale` output and requires an explicit language linker entry for C/C++. These mixins shape source compilation while dedicated Metrowerks linker classes handle linking.

## Risks

The compiler can invoke a linker but is marked unsuitable for separate linking because it rejects linker-specific flags. Cross-file setup is mandatory. Large instruction maps are static and may miss variants. Older depfile naming constraints affect backend expectations.

## Test/Build Signals

Signals include native-build rejection, expected `-gccinc` always-arg, depfile names matching object stems, warning levels translating to `-warnings` modes, PCH suffix `.mch`, and dropping unsupported Unix linker/search arguments.
