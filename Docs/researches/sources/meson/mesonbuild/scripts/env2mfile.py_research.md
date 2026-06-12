# Research: sources/meson/mesonbuild/scripts/env2mfile.py

## Purpose
Generates Meson native, cross, or Android machine files from environment variables, Debian architecture metadata, or installed Android SDK/NDK toolchains.

## Important APIs/Data Structures
`MachineInfo` is the central dataclass with compiler, binary, property, compile/link argument, CMake, and host-machine fields. `add_arguments()` defines CLI modes. Detection helpers populate `MachineInfo`; `write_machine_file()` serializes it to Meson machine-file sections.

## Control Flow
`run(options)` warns that the feature is experimental, selects cross/native/android mode, detects data, and writes the output. Cross mode either invokes `dpkg-architecture` or reads environment variables plus explicit host properties. Native mode reads compiler/tool env vars and searches defaults. Android mode scans SDK NDK directories and emits one cross file per compiler target.

## Dependencies
Uses Meson `envconfig`, `mlog`, compiler metadata, and compiler default-name tables. External commands/tools include `dpkg-architecture`, host compilers, binutils, CMake, Android SDK/NDK tools, and environment variables such as `CC`, `CFLAGS`, `PKG_CONFIG_LIBDIR`, and `_FOR_BUILD` variants.

## Integration Points
Supports `meson env2mfile` style workflows that bootstrap reproducible machine files for later `meson setup --native-file` or `--cross-file` use.

## Risks
Generated files reflect the current shell environment and PATH, so they can be non-reproducible. Debian parsing assumes specific `DEB_HOST_*` keys. Cross env detection exits if any host property is missing. Android detection hardcodes expected SDK locations and NDK executable naming.

## Test/Build Signals
Tests should assert generated sections and paths for controlled env vars, Debian fixture output, and Android fixture directories. Failure signals are `sys.exit`, missing tools, malformed machine info, or invalid generated Meson machine files.
