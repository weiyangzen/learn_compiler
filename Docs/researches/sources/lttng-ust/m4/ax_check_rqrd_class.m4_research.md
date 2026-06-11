# Research: sources/lttng-ust/m4/ax_check_rqrd_class.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_check_rqrd_class.m4`
Purpose: required-class wrapper around `AX_CHECK_CLASS`. It transforms a dotted class name, runs the class test, and aborts configure with `AC_MSG_ERROR` if `HAVE_LAST_CLASS` is `no`. Integration role is hard dependency enforcement for Java components. Study note: it relies on the side effect contract of `AX_CHECK_CLASS`, not an explicit return value.
