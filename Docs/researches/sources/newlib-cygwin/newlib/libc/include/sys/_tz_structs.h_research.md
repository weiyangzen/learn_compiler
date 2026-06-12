# Research: sources/newlib-cygwin/newlib/libc/include/sys/_tz_structs.h

## Purpose
This private header defines Newlib's timezone rule storage structures used by time conversion code. It describes daylight-saving transition rules and exposes an accessor for the process/thread timezone state.

## Important APIs/Data Structures
`__tzrule_type` stores one rule: rule kind in `ch`, month/week/day selectors, seconds-of-day transition time, computed `time_t change`, and UTC offset. `__tzinfo_type` stores hemisphere/year metadata and two rules, normally standard time and daylight time. `__gettzinfo(void)` returns a pointer to the active timezone info.

## Control Flow
There is no executable control flow in the header. Compile-time control is limited to the include guard. Runtime control is implied by consumers that call `__gettzinfo()` and interpret the two rule entries.

## Dependencies
The structure uses `time_t` but does not include `time.h` or `sys/_types.h` itself, so it depends on inclusion from a context where `time_t` is already declared.

## Integration Points
Time conversion implementations such as localtime, mktime, timezone parsing, and daylight-saving calculations are the expected consumers. It integrates with Newlib internal timezone globals rather than public POSIX APIs directly.

## Risks
The missing direct include for `time_t` makes this header order-sensitive. Structure layout changes would break internal ABI between timezone parsing and conversion modules. The `long offset` field must track the type used for Newlib's timezone offset variable.

## Test/Build Signals
Build tests should include this header through the normal time implementation paths and also after `time.h` to catch declaration assumptions. Functional tests should cover POSIX TZ strings with Julian, day-of-year, and month-week-day rules across year boundaries.
