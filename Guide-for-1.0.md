QtCipherSqlitePlugin 1.0 is released. It is based on wxSqlite3 4.0 and adds so many new features. This is a users guide for 1.0.

## Compile from source
To compile version 1.0, clone this project and checkout tag 1.0. There are three subdirectories as follows:
* sqlitecipher: source of QtCipherSqlitePlugin.
* test: unit test for QtCipherSqlitePlugin.
* testapp: an execuable application which uses QtCipherSqlitePlugin.

### Build instructions
```
git clone https://github.com/devbean/QtCipherSqlitePlugin.git
cd QtCipherSqlitePlugin
git checkout 1.0
cd sqlitecipher
mkdir -p build && cd build
qmake ../qsqlcipher.pro
# Or if the sqlcipher library was built with the ENABLE_COLUMN_METADATA macro
# defined, enable it also for qsqlcipher. Replace the above qmake command with
# qmake ../qsqlcipher.pro DEFINES+=ENABLE_COLUMN_METADATA
make
make install  # most propably with sudo
```

### Compile using Qt Creator
To compile the plugin, open the .pro file using Qt Creator, build it. It will be built in shadow target directory if there is no error. Then copy compiled dll (sqlitecipher(d).dll and sqlitecipher(d).lib for Qt4 and sqlitecipher(d).dll for Qt5) to Qt's plugin directory plugins/sqldrivers.

## Use