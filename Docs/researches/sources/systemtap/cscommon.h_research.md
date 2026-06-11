# Research: sources/systemtap/cscommon.h

Source group: `group-007647-dc95a6e314a3`
Grouped report: `Docs/researches/groups/group-007647-dc95a6e314a3_research.md`

## `sources/systemtap/cscommon.h`
- Purpose: shared declarations/macros for compile-server/client code, especially protocol versioning and MOK file naming.
- Important symbols: MOK filename macros, `CURRENT_CS_PROTOCOL_VERSION` set to `VERSION`, `cs_protocol_version`, and NSS-only declarations for signing/MOK helpers plus `thread_arg`.
- Dependencies: conditionally includes NSS/NSPR headers under `HAVE_NSS`.
- Integration role: establishes the version-compatibility model used by compile-server transport code. The comments document protocol feature changes around version `1.6`, including localization transfer and uprobes layout.
- Risks: `cs_protocol_version` exposes raw `const char *v` and custom memory management, which makes copy semantics fragile. The header advertises backward-compatibility policy, but the actual enforcement depends on client/server code not shown here.
- Study notes: the protocol comments are high-value for understanding why `csclient.cxx` branches on `< "1.6"` and why certain response-directory conventions exist.
