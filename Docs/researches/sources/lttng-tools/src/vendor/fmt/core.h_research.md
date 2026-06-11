# Research: sources/lttng-tools/src/vendor/fmt/core.h

Source group: `group-007341-adc297fb395e`
Grouped report: `Docs/researches/groups/group-007341-adc297fb395e_research.md`

## `sources/lttng-tools/src/vendor/fmt/core.h`
Purpose: compatibility shim. It preserves older include paths while redirecting users to the full `format.h` API.

Important symbols/configuration:
No symbols of its own; only a comment warning that the file may be removed in future versions and a single `#include "format.h"`.

Dependencies:
Entirely depends on `format.h`.

Integration role:
Lets existing code include `fmt/core.h` without source changes, even though this vendored version wants consumers to prefer `fmt/base.h` or `fmt/format.h`.

Risks:
Because it is intentionally thin, any expectation that `core.h` is a minimal dependency boundary is false in this vendor copy: it drags in full `format.h`.
Future upstream removal is called out explicitly, so this path is a maintenance compatibility layer, not a stable design center.

Study notes:
Treat this as include-compatibility only; there is no implementation logic here.
