# Research: sources/uclibc-ng/extra/config/qconf.h

## Purpose
`qconf.h` declares the Qt classes, enums, signals, slots, and compatibility aliases used by the graphical Kconfig front end.

## Important APIs/Data Structures
It defines Qt3/Qt4 compatibility aliases for `Q3* classes`, `column indexes colIdx`, `list modes listMode`, `and display filters optionMode. Declared classes include ConfigSettings`, `ConfigList`, `ConfigItem`, `ConfigLineEdit`, `ConfigView`, `ConfigInfoView`, `ConfigSearchWindow`, `and ConfigMainWindow`.

## Control Flow
The header is declarative. Qt's meta-object compiler consumes `Q_OBJECT`, signals, and slots to generate dispatch code included by `qconf.cc`.

## Dependencies
It depends on Qt headers, including list views, settings, actions, text browser, main window, file dialogs, and popup menus. It also depends on Kconfig types such as `struct menu`, `struct symbol`, `and tristate`, `which are provided by qconf.cc before inclusion through lkc.h`.

## Integration Points
`qconf.cc implements all methods declared here. The declarations describe how UI components exchange Kconfig menu pointers through signals such as menuChanged`, `menuSelected`, `parentSelected`, `and gotFocus`.

## Risks
Legacy Qt compatibility makes the header sensitive to Qt version macros and installed support modules. Several classes expose mutable fields publicly, so invariants are enforced by convention. Because `struct menu *` crosses signals/slots, generated meta-object handling must match the build environment.

## Test/Build Signals
The primary signal is successful moc generation and compilation for the chosen Qt version. Runtime signals include working signal/slot navigation among menu, config, search, and help panes.
