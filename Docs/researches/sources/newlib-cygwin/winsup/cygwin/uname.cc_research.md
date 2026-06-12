# Research: sources/newlib-cygwin/winsup/cygwin/uname.cc

## Purpose
Implements Cygwin `uname` ABI entry points for current and legacy applications.

## Important APIs/data structures
Exports `uname_x(struct utsname *)` and legacy `uname(struct utsname *)`; uses `old_utsname`, `cygwin_version`, `wincap`, `cygwin_gethostname`, and `getdomainname`.

## Control flow
`uname_x` clears the modern structure, formats sysname from OS/build/machine data, fills hostname, machine, release, version, and domain; legacy `uname` fills shorter old fields with pre-API-335 formatting.

## Dependencies
Depends on `<sys/utsname.h>`, `<netdb.h>`, `cygwin_version.h`, `cygtls.h`, Cygwin exception macros, and `wincap`.

## Integration points
Used by POSIX applications, scripts, diagnostics, and tests that inspect Cygwin release and host identity.

## Risks
String-size compatibility is delicate because the legacy entry writes an old smaller layout; output formatting changes can break scripts parsing `uname`.

## Test/build signals
The testsuite lists LTP `uname01`; build signal is preserving both exported ABI entry points.
