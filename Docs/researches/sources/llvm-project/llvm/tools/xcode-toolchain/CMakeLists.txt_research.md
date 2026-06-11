# Research: sources/llvm-project/llvm/tools/xcode-toolchain/CMakeLists.txt

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/xcode-toolchain/CMakeLists.txt`
- Purpose: adds install targets that package an LLVM build as an Xcode external toolchain on Apple platforms.
- Configuration flow: early-return unless `APPLE` and `LLVM_CREATE_XCODE_TOOLCHAIN` are enabled; determines `XCODE_VERSION` from CMake or `xcodebuild -version`; derives `COMPAT_VERSION` (`1` for pre-8.0.0, else `2`); discovers the system toolchain root via `xcrun -find otool`.
- Important outputs: creates `${CMAKE_INSTALL_PREFIX}/Toolchains/LLVM${PACKAGE_VERSION}.xctoolchain/`, generates `Info.plist` with `CFBundleIdentifier=org.llvm.${PACKAGE_VERSION}` and compatibility version, and defines `install-xcode-toolchain` to install LLVM under `.../usr/`.
- Integration role: wraps normal LLVM install targets so `/usr/bin/<tool>` and `xcrun` can resolve against the external toolchain when `TOOLCHAINS`/`EXTERNAL_TOOLCHAINS_DIR` are set.
- Distribution support: if `LLVM_DISTRIBUTION_COMPONENTS` is set, adds per-component toolchain install targets and an aggregate `install-distribution-toolchain`, but explicitly forbids multi-config generators with distributions.
- Risks: strongly tied to Apple/Xcode command-line tools and `PlistBuddy`; version detection failure silently falls back to `99`; regex extraction of the toolchains directory assumes Apple path layout.
- Study notes: this is packaging/install plumbing only. The generated `Info.plist` and install prefixing are the core mechanics.
