# Research: sources/perfetto/tools/gen_bigtrace_grpc_protos.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_bigtrace_grpc_protos.py`
Purpose: generate Python gRPC/protobuf code for Bigtrace and rewrite imports to the local package layout. Important logic invokes `grpc_tools.protoc` twice and then runs `sed -i -e s/protos\.perfetto/perfetto\.bigtrace\.protos\.perfetto/` across generated files. Dependencies are external `python`, `grpc_tools.protoc`, and `sed`. Integration role: build/bootstrap script for Python Bigtrace client/server codegen. Risks: platform dependence is high (`sed -i` flavor, hardcoded interpreter name `python`), subprocess return codes are ignored, and rewritten import paths are string-hacked rather than generated natively.
