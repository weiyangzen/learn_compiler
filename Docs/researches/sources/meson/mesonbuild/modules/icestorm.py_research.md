# Research: sources/meson/mesonbuild/modules/icestorm.py

## Purpose
This unstable module provides a Meson `FPGA/Icestorm` helper for building and programming iCE40 FPGA projects. It turns HDL sources and a constraint file into synthesis, place-and-route, bitstream packing, upload, and timing targets.

## Important APIs/Data Structures
`IceStormModule` exposes a single `project()` method. `ProjectKwargs` describes `sources` and required `constraint_file`. The module caches detected external tools in `self.tools`: `yosys`, `arachne-pnr`, `icepack`, `iceprog`, and `icetime`.

## Control Flow
On first `project()` call, `detect_tools()` locates all required Icestorm tools. `project()` merges positional sources with keyword sources and converts strings to Meson file objects. It then creates a `yosys` custom target producing `<project>.blif`, an `arachne-pnr` custom target producing `<project>.asc`, an `icepack` custom target producing `<project>.bin` and building by default, plus run targets for upload and timing analysis.

## Dependencies
The module depends on Meson build/custom/run target classes, source conversion helpers from the interpreter, and the external Icestorm toolchain. It hardcodes the arachne device as `1k`.

## Integration Points
The method returns no primary value but returns all generated targets for backend registration. The `.bin` target is the default build output; upload and timing are named run targets `<project>-upload` and `<project>-time`.

## Risks
The flow is tightly bound to the legacy arachne-pnr iCE40 1k path and has no kwargs for device/package, nextpnr, timing options, or programmer configuration. All tools are required up front. Source and constraint ordering matters for `arachne-pnr`, where the constraint file and BLIF target are passed through `@INPUT@`.

## Test/Build Signals
Build signals are successful detection of all five tools and creation of BLIF, ASC, BIN, upload, and timing targets. Tests should assert command lines, source merging, generated target names, default build behavior for the bitstream, and failure when tools or the constraint file are absent.
