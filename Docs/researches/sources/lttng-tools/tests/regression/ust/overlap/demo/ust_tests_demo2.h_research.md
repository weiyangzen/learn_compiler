# Research: sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo2.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/demo/ust_tests_demo2.h`
Purpose: declares provider `ust_tests_demo2` with one rich `loop` event covering many CTF field encodings. It is the main payload-shape stressor in the overlap demo.
Study notes: notable fields include `ctf_integer_network`, `ctf_array`, `ctf_sequence`, `ctf_string`, and both float/double fields; loglevel is `TRACE_WARNING`. Risk is high sensitivity to field order and field-type encoding since this header is effectively metadata coverage.
