# Research: sources/perfetto/src/protozero/gen_field_helpers.cc

Source group: `group-007494-6f03161c77ac`
Grouped report: `Docs/researches/groups/group-007494-6f03161c77ac_research.md`

## `sources/perfetto/src/protozero/gen_field_helpers.cc`
Purpose: out-of-line helpers and explicit template instantiations used by generated `.gen.cc` code. Important symbols: `DeserializeString`, `SerializeTinyVarInt`, `SerializeString`, `SerializeUnknownFields`, `MessageSerializer`, and explicit instantiations for packed repeated varint decoding, fixed/extended varint serialization, and `EqualsField<std::string>`. Integration role: this is the linker anchor for code emitted by `cppgen_plugin`; missing instantiations here would surface as link errors rather than compile errors.
