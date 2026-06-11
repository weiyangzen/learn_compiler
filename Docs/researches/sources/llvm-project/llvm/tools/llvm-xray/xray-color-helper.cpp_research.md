# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-color-helper.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-color-helper.cpp`
Purpose: implements gradient-based color selection for XRay graph rendering.

Important symbols/configuration:
- Hardcoded sequential palettes (`Greys`, `OrRd`, `PuBu`) and one diverging palette (`PiYG`), with separate out-of-bounds colors.
- `convertToHSV`, `convertToRGB`, `interpolateHue`, and `interpolateHSV` do perceptual interpolation in HSV space.
- `ColorHelper::getColorTuple` maps an input point into the palette interval and interpolates between adjacent anchors.
- `getColorString` formats RGB tuples as `#RRGGBB`.

Dependencies/integration:
- Backing arrays are exposed through `ArrayRef` members initialized by the constructors.
- Used by graph/diff rendering code to color nodes and edges.

Risks:
- `SectionNo = floor(OffsetP / SectionWidth)` can equal `MaxIndex` at the exact upper bound, but access is clamped only on `RGBColor1`; `RGBColor0 = ColorMap[SectionNo]` still assumes valid indexing.
- Out-of-range semantics differ by palette type: sequential clamps to end colors, diverging uses special missing-data colors.
- Some comments still describe polynomial mapping, but implementation is palette interpolation.

Study notes:
- The code chooses HSV interpolation to avoid harsher RGB transitions, which matters for graph readability.
