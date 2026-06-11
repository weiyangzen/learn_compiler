# Research: sources/perfetto/src/ipc/protoc_plugin/ipc_plugin.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/protoc_plugin/ipc_plugin.cc`
Purpose: custom `protoc` plugin that emits Perfetto IPC service and proxy C++ wrappers from protobuf `service` definitions. It generates both `.ipc.h` and `.ipc.cc`.

Important symbols/configuration: string templates like `kHeaderSvcClass`, `kHeaderProxyClass`, `kCppMethodDescriptor`, `kCppMethod`; `IPCGenerator::Generate` parses the only supported option `wrapper_namespace=...`, rejects `cc_generic_services`, emits include guards, includes `.gen.h` for the main and imported protos, and writes descriptor/forwarder code. `ForEachMethod` extracts unqualified input/output type names, and generated proxy methods call `BeginInvoke`.

Dependencies: protobuf compiler APIs, `perfetto/ext/base/string_utils.h`, runtime headers `deferred.h`, `service.h`, `service_proxy.h`, `codegen_helpers.h`. Integration role: establishes descriptor metadata and client/server method signatures used by `HostImpl` and `ServiceProxy`. Risks/study notes: comment explicitly notes cross-namespace message types are not fully qualified, so imported types in different namespaces are a known weakness; `wrapper_namespace_` is mutable state on the generator object, so repeated invocations assume per-process single generate flow.
