# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZProcessors.td

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZProcessors.td`

- Purpose: declares named processor models/aliases exposed to LLVM users for `-mcpu=` style selection.
- Important symbols/configuration: `ProcessorModel<name, SchedModel, FeatureList>` entries for `generic`, `arch8`/`z10`, `arch9`/`z196`, through `arch15`/`z17`; each pair maps architecture-level aliases and machine-brand aliases to the same scheduling model and feature list.
- Dependencies: depends on scheduling models like `Z196Model`, `Z13Model`, `Z17Model` and feature list records such as `Arch11SupportedFeatures.List`, all defined elsewhere in the backend.
- Integration role: ties front-end CPU names to backend feature enablement and scheduler selection, including the aliasing policy documented in the file header.
- Risks: this file is small but user-facing. Wrong aliasing or feature-list association would change generated code for `-mcpu=` selections across the toolchain. `generic` explicitly uses `NoSchedModel`, so performance tuning is intentionally weaker there.
- Study notes: treat it as the public CPU-name registry for SystemZ. The comments explain the compatibility policy: LLVM tracks both architecture edition names and common machine names.
