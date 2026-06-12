# Research: sources/uclibc-ng/extra/scripts/getent

## Purpose
This shell script approximates glibc's `getent` utility for local text databases under `/etc`.

## Important APIs/Data Structures
The selected database name maps to `/etc/$1 and to a database-specific regular expression. Supported databases include passwd`, `shadow`, `group`, `aliases`, `hosts`, `networks`, `ethers`, `netgroup`, `protocols`, `services`, `and rpc`.

## Control Flow
The script normalizes `PATH`, selects a match pattern by database, validates the file exists, prints the whole file when only a database is supplied, or strips comments and emits the first matching line for a key.

## Dependencies
It depends on POSIX shell, `cat`, `sed`, `grep`, `and local /etc` database files. It does not use NSS or DNS.

## Integration Points
This is a lightweight utility included in uClibc environments where full glibc `getent` behavior is unavailable.

## Risks
The comments document known limitations: only first match, no DNS search, no case-insensitive matching for some databases, and possible false positives. Regex construction does not escape user-supplied keys.

## Test/Build Signals
`getent passwd` should print `/etc/passwd`; `getent passwd root` should print the root entry or exit 2 if not found.
