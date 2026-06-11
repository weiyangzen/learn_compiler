# Research: sources/llvm-project/llvm/test/ObjectYAML/wasm/dylink_tls_exports.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/wasm/dylink_tls_exports.yaml`
Purpose: verify `dylink.0` `ExportInfo` entries, especially TLS export flags. Important symbols are named export records with `Flags: [ TLS ]` and consistency with the ordinary `EXPORT` section. Integration role: coverage for the extended dylink metadata schema beyond the base loader fields.
