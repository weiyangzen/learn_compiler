# Research: sources/lttng-tools/tests/utils/testapp/Makefile.am

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/Makefile.am`
Purpose: Automake build description for the suite of test applications and helper libraries.

Important symbols/configuration: conditional builds under `HAVE_LIBLTTNG_UST_CTL`, `HAVE_MODULES_USERSPACE_CALLSTACK_CONTEXT`, `IS_LINUX`, and `TEST_SDT_UPROBE`; reusable warning suppression for tracepoint-generated code; many-event-class code generation controlled by `MANY_EVENTS_NUM_EVENTS_PER_SOURCE`; static `gen-many-event-classes` links against ten generated probe libraries; special linker flags such as `-static`, `-no-pie`, and `-shared -module -avoid-version`; `libdynsym.strip-stamp` post-process strips the shared object; DTrace rules generate `foobar_provider.h/.o`.

Dependencies/integration: ties test binaries to repo libraries (`liblttng-ctl`, `libcommon-lgpl`, `libtestutils`, `argpar`), UST libs, `popt`, DTrace, and Python code generation. It defines exactly which helper binaries `environment.py` can launch.

Risks: build graph is complex and condition-heavy; generated-source lists are manual and must stay synchronized with the generator; static linking of `gen-many-event-classes` is notable and may expose portability/linker issues.

Study notes: for tooling/ABI work, this file is the authoritative map from helper source to produced binary and reveals which tests depend on predictable symbol addresses or generated tracepoint providers.
