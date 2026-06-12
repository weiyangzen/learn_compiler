# Research: sources/meson/mesonbuild/scripts/regen_checker.py

## Purpose
Checks whether Meson build definitions need regeneration, and invokes Meson's internal regenerate command when inputs are newer than the stored regeneration timestamp.

## Important APIs/Data Structures
`need_regen(regeninfo, regen_timestamp)` compares depfile mtimes to the dumpfile mtime. `regen(regeninfo, meson_command, backend)` constructs the internal regenerate command. `run(args)` loads `regeninfo.dump` and `coredata.dat`.

## Control Flow
`run()` reads the private directory, unpickles `RegenInfo` and `CoreData`, extracts the backend option, computes the dumpfile timestamp, and either regenerates or touches the Visual Studio regeneration timestamp.

## Dependencies
Depends on Meson `CoreData`, backend `RegenInfo`, `OptionKey`, and `Vs2010Backend.touch_regen_timestamp` on the no-regeneration path.

## Integration Points
Used by generated backend regeneration targets, especially Visual Studio and possibly Xcode-style workflows.

## Risks
Pickled data must match the current Meson code. Missing depfiles or private files cause exceptions. The no-op path imports the VS backend even for the general check to keep Visual Studio clean behavior correct.

## Test/Build Signals
Signals include "Everything is up-to-date" for no regen and a successful `meson --internal regenerate` call when needed. Tests should adjust mtimes and verify backend option propagation.
