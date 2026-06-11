# Research: sources/lttng-tools/include/Makefile.am

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/Makefile.am`
Header-install manifest plus rules to regenerate `version.i` and `version-git.i` on every build while only rewriting files when content changes. It defines the public header surface (`lttng/...`), internal non-installed headers, include install directories for action/condition/event-rule namespaces, and version metadata extraction from Git and `version/*` files. ABI-wise this file is important because it enumerates installed public headers; risks are shell-heavy generation logic, fallback behavior differences inside/outside Git trees, and sanitization rules that may alter free-form version text.
