# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-color-helper.h

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-color-helper.h`
Purpose: public interface for palette sampling used by XRay graph tools.

Important symbols/configuration:
- `SequentialScheme` and `DivergingScheme` enumerate supported palettes.
- `ColorMap` and `BoundMap` are `ArrayRef<std::tuple<uint8_t,uint8_t,uint8_t>>`.
- Main API is `getColorTuple(double)` and `getColorString(double)`; default color helpers return black.

Dependencies/integration:
- Lightweight header used by graph renderers; no XRay-specific types beyond namespace placement.
- Relies on fixed palette tables defined in the `.cpp`.

Risks:
- `ArrayRef` members are non-owning; correct only because constructors bind them to static arrays.
- Comments and spelling are stale in places, including examples referring to a non-existent `Spectral` scheme.

Study notes:
- Good place to audit if adding more palettes or changing graph color semantics.
