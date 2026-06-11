# Research: sources/mold/third-party/zstd/Package.swift

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zstd/Package.swift`
- **Purpose / configuration:** Swift Package Manager manifest exposing `libzstd` as a C library product for Apple platforms (`macOS 10.10`, `iOS/tvOS 9`). It builds the `lib` subtree from `common`, `compress`, `decompress`, and `dictBuilder`, with GNU11/C++14 language standards.
- **Integration / risks / notes:** This is a packaging surface, not core logic; it maps zstd’s C sources into SwiftPM without tests or executable products. Risk is divergence from Make/CMake/Meson defaults since only a subset of build-time flags is represented here.
