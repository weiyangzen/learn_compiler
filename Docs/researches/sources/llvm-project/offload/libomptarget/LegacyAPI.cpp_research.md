# Research: sources/llvm-project/offload/libomptarget/LegacyAPI.cpp

## Purpose
This file preserves older libomptarget ABI entry points by forwarding them to the current mapper and kernel interfaces.

## Important APIs/Data Structures
It exports legacy `__tgt_target_data_*`, `__tgt_target*`, `__tgt_target_teams*`, `__kmpc_push_target_tripcount*`, and `__tgt_target_kernel_nowait` entry points. It builds `KernelArgsTy` objects for old target/teams calls and uses OMPT return-address RAII when OMPT support is enabled.

## Control Flow
Most data-region functions call the corresponding `_mapper` variant with null location, names, and mappers. Nowait forms ignore dependency lists and forward to the synchronous mapper path. Legacy target calls construct `KernelArgsTy` and call `__tgt_target_kernel`. Deprecated tripcount functions only log a warning. Kernel-nowait forwards to `__tgt_target_kernel`.

## Dependencies
The file depends on `OpenMP/OMPT/Interface.h`, `omptarget.h`, `private.h`, profiling macros, debug output, and current mapper/kernel functions implemented in `interface.cpp`.

## Integration Points
It lets binaries compiled against older libomptarget ABI versions continue to run while centralizing behavior in the newer implementation. It also preserves OMPT return-address capture around legacy entry points.

## Risks
Nowait dependency arguments are accepted but not honored in these compatibility wrappers. Deprecated tripcount calls are no-ops. KernelArgs initialization must remain compatible with the upgrade path in `interface.cpp`.

## Test/Build Signals
ABI tests should verify old symbols still link and forward correctly. Behavioral tests should cover legacy data begin/end/update, target, teams, nowait wrappers, and warning behavior for deprecated tripcount calls.
