# Research: sources/newlib-cygwin/include/vms/dst.h

## Purpose
Defines Alpha VMS Debug Symbol Table record types and selected external record layouts for modules, routines, line programs, blocks, sources, and type records.

## Important APIs/Data Structures
`vms_dst_header` prefixes records with length and type. Structures model module begin, routine begin/end, PC-line commands, prolog/epilog, block begin/end, source declarations, and record begin. Macros enumerate DST record kinds, languages, line-number commands, source commands, and type-specification tags.

## Control Flow
Debug readers iterate DST records by header length/type, dispatch by `DST__K_*`, and interpret variable trailing ASCIC data or command streams based on the selected record kind.

## Dependencies
Standalone VMS debug-format header.

## Integration Points
Used with `vms/dmt.h` and image debug-table headers to expose VMS debug symbols and line information in BFD.

## Risks
Many records have variable trailing ASCIC payloads not represented as fixed fields. Line/source command streams require bounds checking against record length.

## Test/Build Signals
Debug fixtures should validate record dispatch, C/C++/Ada language tags, line-command interpretation, and malformed variable-length payload rejection.
