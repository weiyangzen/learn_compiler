# Research: sources/sparse/target-bfin.c

## Purpose
`target-bfin.c` defines the Blackfin target descriptor, target macros, and Blackfin-specific builtins.

## Important APIs/Data Structures
The exported descriptor is `target_bfin`. `predefine_bfin()` defines `__BFIN__` and `__bfin__`. `builtins_bfin` declares synchronization builtins and `__builtin_bfin_norm_fr1x32`.

## Control Flow
The selected target descriptor provides the predefine callback and builtin table to target initialization.

## Dependencies
It depends on `symbol.h`, `target.h`, `machine.h`, and `builtin.h`.

## Integration Points
The descriptor configures an LP32 target and is referenced by the central target declarations in `target.h`.

## Risks
The builtin list is small and signature-specific; missing Blackfin builtins will cause headers using them to fail semantic checks. No endian or ABI variants are encoded here.

## Test/Build Signals
Signals include macro output under Blackfin target mode and recognition of the three builtin function names.
