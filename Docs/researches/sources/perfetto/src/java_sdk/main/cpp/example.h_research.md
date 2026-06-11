# Research: sources/perfetto/src/java_sdk/main/cpp/example.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/example.h`
Purpose: public declaration for the native sample entrypoint used by JNI. It keeps the JNI wrapper decoupled from implementation details.

Important symbol: `int run_main(const std::string& output_file_path);`. Integration role: single-function bridge contract. Study note: no namespace wrapping, so it is a plain global helper for the sample.
