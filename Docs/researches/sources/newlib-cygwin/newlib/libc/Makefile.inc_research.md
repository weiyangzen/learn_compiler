# Research: sources/newlib-cygwin/newlib/libc/Makefile.inc

## Purpose
This Automake include assembles libc documentation outputs and includes every libc subdirectory Makefile fragment in the required order.

## Important APIs/Data Structures
Key variables are LIBC_CHEWOUT_FILES, LIBC_CHAPTERS, LIBC_DOCBOOK_OUT_FILES, and the %C%/%D% automake-localized targets for libc.texi, libc.xml, man pages, and install-man.

## Control Flow
It builds targetdep.tex from chapter files, converts Texinfo chapters to DocBook XML, runs xsltproc/xmlto for manual output, then includes subdirectory Makefile.inc files. The include order is deliberate: documentation chapter order and object override precedence require machine last.

## Dependencies
It depends on MKDOC, TEXI2DOCBOOK, xsltproc, xmlto, move-if-change, source XML/XSL files, and all included libc subdirectory fragments.

## Integration Points
This file is the central integration point that pulls argz, ctype, stdlib, stdio, locale, iconv, sys, machine, and other libc source lists into libc_a_SOURCES and documentation variables.

## Risks
Changing include order can alter documentation structure or which object implementation wins when machine-specific files override generic files. Conditional logic is expected inside subdirectory fragments, not here.

## Test/Build Signals
Build signals include successful generation of targetdep.tex, libc.xml, %C%_man.stamp, installed man3 pages, and a libc archive source list that includes all subdirectory fragments without missing variables.
