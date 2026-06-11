# Research: sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorConfigFile.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorConfigFile.cpp`
- Purpose: serializes/deserializes `InstrumentationConfig` to/from JSON and expands config-path list files.
- `writeConfigToJSON()` emits base configuration options plus per-location instrumentation choices, including enabled flags, filters, argument toggles, replacement flags, and descriptions.
- `readConfigFromJSON()` parses the JSON object, maps `"configuration"` entries back onto `BaseConfigurationOption`s, updates per-opportunity enable/filter/argument flags, and disables unseen opportunities by default.
- `readConfigPathsFile()` reads newline-separated config paths, resolves relative paths against the paths-file directory, and appends them into the CLI `ConfigFiles` list.
- Dependencies: LLVM JSON, VFS, `MemoryBuffer`, `StringSaver`, and `DiagnosticInfoInstrumentation` for non-fatal warnings.
- Risks/study notes: parsing is permissive but warning-heavy. Unknown keys and type mismatches are diagnosed then ignored; malformed structure disables/ignores pieces rather than hard-failing the entire pass. Relative path expansion is visible here, not hidden elsewhere.
