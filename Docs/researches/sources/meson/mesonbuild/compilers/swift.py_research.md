# Research: sources/meson/mesonbuild/compilers/swift.py

## Purpose
This file implements Meson's Swift compiler support. It translates Meson build operations into `swiftc` arguments, handles macOS SDK path normalization, and forwards selected C/C++ standard flags for Objective-C header import and Swift C++ interoperability.

## Important APIs and Data Structures
`swift_optimization_args` maps Meson optimization levels to Swift optimization flags. `SwiftCompiler` declares `language = 'swift'`, `id = 'llvm'`, and `LINKER_OPTION_STYLE = PrefixArgumentLinkerOptionStyle('-Xlinker')`. It exposes hooks for depfiles, module naming, module generation, imported Objective-C headers, standard selection, C++ interoperability, parse-as-library mode, and sanity-check commands.

## Control Flow
Initialization calls the base compiler and, on Darwin, invokes `xcrun --show-sdk-path` to locate the active SDK or raises a Meson exception with Xcode guidance. Dependency compile args are passed through, but Darwin `-I` arguments pointing at old `MacOSX*.sdk` paths are rewritten to the current SDK. `get_option_std_args()` emits `-swift-version`, then selects a C, Objective-C, C++, or Objective-C++ compiler from the target and forwards its standard flags as `-Xcc` arguments. C++ interoperability checks target state and requires Swift >= 5.9.

## Dependencies
The file uses `subprocess`, regexes, `mlog`, `options`, Meson version comparison and exceptions, compiler base classes, and `first()` for language selection.

## Integration Points
Swift targets use this class for module emission and depfile naming. Mixed-language targets integrate through `target.compilers`, `target.uses_swift_cpp_interop()`, and dependency compile args. Linker args are forwarded through `-Xlinker` via the configured option style.

## Risks
Darwin setup depends on Xcode command-line tools and license state. SDK path rewriting only handles include arguments matching a macOS SDK pattern and is explicitly not tested beyond macOS. C++ interoperability requires both target opt-in and Swift version support. Optimization levels `1`, `2`, `3`, and `s` all map to `-O`, which may not capture user expectations for size optimization.

## Test and Build Signals
Build signals include `-emit-dependencies`, `.d` depfiles, `-module-name`, `-emit-module`, `-import-objc-header`, and `-swift-version`. Darwin tests should validate SDK include rewriting and Xcode error paths. Mixed-language tests should verify forwarded `-Xcc -std=...` args and Swift 5.9 gating for C++ interop.
