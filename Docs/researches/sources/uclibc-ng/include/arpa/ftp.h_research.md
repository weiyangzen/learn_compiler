# Research: sources/uclibc-ng/include/arpa/ftp.h

## Purpose
This header defines FTP protocol constants from historical BSD/RFC-765 interfaces.

## Important APIs/Data Structures
It defines reply classes (`PRELIM`, `COMPLETE`, `etc.)`, `transfer type codes`, `form codes`, `structure codes`, `mode codes`, `record tokens`, `and block header flags. If FTP_NAMES` is defined, it also defines name arrays for type/form/structure/mode values.

## Control Flow
There is no runtime flow. Optional arrays are controlled by preprocessor macro `FTP_NAMES`.

## Dependencies
It has no external includes.

## Integration Points
FTP clients/servers or compatibility code can use these symbolic constants to parse or generate protocol commands.

## Risks
Defining `FTP_NAMES` in multiple translation units can create multiple definitions of the name arrays. Constants reflect old FTP protocol definitions and not a full modern client API.

## Test/Build Signals
Including the header should provide protocol constants; a translation unit with `FTP_NAMES` should also define the lookup arrays.
