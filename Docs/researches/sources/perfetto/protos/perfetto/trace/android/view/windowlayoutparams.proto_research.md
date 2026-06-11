# Research: sources/perfetto/protos/perfetto/trace/android/view/windowlayoutparams.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/android/view/windowlayoutparams.proto`
Purpose: structured subset of `WindowManager.LayoutParams` plus provided insets metadata. Key symbols: many typed integer fields via `typedef`, nested `RotationAnimation`, `InsetsFrameProviderProto`, `InsetsSizeOverrideProto`, repeated `params_for_rotation`, and imported `PixelFormatProto.Format`/`ViewDisplayProto.ColorMode`. Dependencies: imports pixel format, insets, rect, display, typedef. Integration role: central window attributes schema reused across WM and view root dumps. Risks/study: numerous bitflag fields are raw uints with only descriptor metadata for meaning; recursion via `params_for_rotation` is noteworthy.
