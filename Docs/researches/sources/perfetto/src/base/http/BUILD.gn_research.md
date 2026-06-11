# Research: sources/perfetto/src/base/http/BUILD.gn

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/http/BUILD.gn`
- Purpose: build manifest for the HTTP utility component and its tests.
- Important config: `http` depends on `base`, `unix_socket`, and exports `include/perfetto/ext/base/http`; sources are `http_server.cc` and `sha1.cc`. Unittests always include `sha1_unittest.cc`, but `http_server_unittest.cc` is excluded under Chromium because those tests cannot run in parallel.
- Integration/risks/study notes: this file shows the HTTP server is treated as low-level infrastructure layered on socket/base utilities. Test coverage differs by build environment, so Chromium configurations intentionally skip part of the runtime validation.
