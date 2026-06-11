# Research: sources/llvm-project/llvm/tools/llvm-xray/xray-extract.cpp

Source group: `group-007218-1fc07cb92d87`
Grouped report: `Docs/researches/groups/group-007218-1fc07cb92d87_research.md`

## `sources/llvm-project/llvm/tools/llvm-xray/xray-extract.cpp`
Purpose: implements `llvm-xray extract`, dumping instrumentation-map contents as YAML.

Important symbols/configuration:
- CLI flags: input path, output path, `-symbolize`, `-demangle`/`-no-demangle`.
- `exportAsYAML` walks `InstrumentationMap::sleds()` and emits `YAMLXRaySledEntry` objects containing function id, sled address, function address, kind, always-instrument bit, optional symbol, and version.

Dependencies/integration:
- Uses `loadInstrumentationMap` from the xray support layer, `FuncIdConversionHelper` for symbolization, and LLVM YAML output.
- Registered through `CommandRegistration`.

Risks:
- If `Map.getFunctionId(Sled.Function)` fails for a sled, `exportAsYAML` just returns early with no error propagation.
- Demangling choice depends on command-line option position ordering, matching the pattern used elsewhere in these tools.

Study notes:
- This is a thin bridge from binary/XRay metadata to YAML; useful for inspecting instrumentation coverage without parsing traces.
