# Research: sources/uclibc-ng/libc/inet/ethers.c

## Purpose
Implements programmatic access to `/etc/ethers`: parsing individual lines and mapping between hostnames and Ethernet addresses.

## Important APIs/Data Structures
Exports `ether_line`, `ether_ntohost`, `and ether_hostton. Uses struct ether_addr`, `ETHER_LINE_LEN`, `ETHER_FILE_NAME`, `helper parsers __ether_line and __ether_line_w`, and file I/O buffers.

## Control Flow
Line parsing first calls `ether_aton_r`, skips whitespace, and returns the hostname portion. File lookup opens `ETHER_FILE_NAME`, reads each line, strips comments for writable buffers, parses address/name pairs, compares either address or hostname, copies the match, then closes the file.

## Dependencies
Depends on `ether_aton_r`, stdio file I/O, string comparison/copy helpers, character classification, and `<netinet/ether.h>`.

## Integration Points
Built with `ether_addr.c` when the inet makefile selects ether helpers. Provides libc compatibility APIs for systems using `/etc/ethers`.

## Risks
`ether_ntohost` and `ether_hostton` copy names without explicit destination length checks because the historical API has no length argument. Comment stripping and case-insensitive hostname comparison rely on writable line buffers in file lookup paths.

## Test/Build Signals
Tests should cover comments, blank lines, malformed addresses, address-to-host lookup, host-to-address lookup, and destination buffer sizing expected by callers.
