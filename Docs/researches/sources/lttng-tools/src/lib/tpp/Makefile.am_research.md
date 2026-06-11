# Research: sources/lttng-tools/src/lib/tpp/Makefile.am

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/tpp/Makefile.am`
- Purpose: Automake definitions for installing multiple tracepoint probe-provider shared libraries plus matching pkg-config files.
- Key symbols/config: builds `libtpp-client.la`, `libtpp-common.la`, `libtpp-consumerd.la`, `libtpp-relayd.la`, `libtpp-sessiond.la`; all link with `$(UST_LIBS)`, use `$(UST_CFLAGS)`, and install under `$(lttnglibdir)`.
- Dependencies/integration: ties the TPP subtree to LTTng-UST probe generation and shared-library packaging.
- Risks/study notes: all providers are currently skeletal; build plumbing is present even though headers define no actual tracepoint events yet.
