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

## Usage

### Check if The Plugin Is Loaded
You could use this statement to check if the plugin is loaded successfully:
```c++
qDebug() << QSqlDatabase::drivers();
```
If you could find `SQLITECIPHER` in the output line, that means everything is OK.

### Use `QSqlDatabase` As Usual
If the plugin is OK, you could use `QSqlDatabase` to operate your SQLite database as usual.
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
// Set database name, which is the database file name in SQLite
dbconn.setDatabaseName("test.db");
// Set password if you like.
// Leave it empty if you don't want to use password.
dbconn.setPassword("password");
if (!dbconn.open()) {
    qDebug() << "Can not open connection: " << dbconn.lastError().driverText();
    exit(CONNECTION_FAILED);
}

QSqlQuery query;
// do anything you want...
...
// Don't forget to close the connection.
dbconn.close();
```

### Connection Options
Connection options will be used for opening database files. You can set connection options using `setConnectOptions()` function as following:
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
dbconn.setDatabaseName(DB_FILE_PATH);
dbconn.setPassword("test");
dbconn.setConnectOptions("QSQLITE_USE_CIPHER=sqlcipher; QSQLITE_CREATE_KEY");
if (!dbconn.open()) {
    qDebug() << "Can not open connection: " << dbconn.lastError().driverText();
    exit(CONNECTION_FAILED);
}
...
```
The original plugin provides following options:
* `QSQLITE_BUSY_TIMEOUT`: Set SQLite busy timeout.
* `QSQLITE_OPEN_READONLY`: Open SQLite using readonly mode.
* `QSQLITE_OPEN_URI`: Enable URI filename interpretation.
* `QSQLITE_ENABLE_SHARED_CACHE`: Enable "shared-cache" mode (disabled by default) intended for use in embedded servers.
* `QSQLITE_ENABLE_REGEXP`: Enable `regexp` function using standard Qt regular expression engine so you can use regexp in SQL like `select * from mapping where name regexp '(a|A)$'`.

While QtCipherSqlitePlugin adds more connection options.
* `QSQLITE_CREATE_KEY`: Creates a password.
* `QSQLITE_UPDATE_KEY`: Updates the password.
* `QSQLITE_REMOVE_KEY`: Removes the exsiting password.
* `QSQLITE_USE_CIPHER`: Sets encryption cipher. There are **more** options for configurating each cipher, we will show them later.

### Encrypts an Existing Database
If you want to encrypt an existing database which has no password, use connect option `QSQLITE_CREATE_KEY` as while as set a password for `QSqlDatabase`:
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
dbconn.setDatabaseName("test.db");
dbconn.setPassword("test");
dbconn.setConnectOptions("QSQLITE_CREATE_KEY");
if (!dbconn.open()) {
   // ...
}
```

### Updates the Password
If you want to update the password of an encrypted database, use connect option `QSQLITE_UPDATE_KEY` as while as set the old password for `QSqlDatabase` and specify the new one using `QSQLITE_UPDATE_KEY`:
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
dbconn.setDatabaseName("test.db");
dbconn.setPassword("test"); // the old password is 'test'
dbconn.setConnectOptions("QSQLITE_UPDATE_KEY=newtest"); // set new password 'newtest'
```

### Removes the Password
If you want to remove the password of an encrypted database, use connect option `QSQLITE_REMOVE_KEY` as while as set the password for `QSqlDatabase`:
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
dbconn.setDatabaseName("test.db");
dbconn.setPassword("test"); // the exsiting password is 'test'
dbconn.setConnectOptions("QSQLITE_REMOVE_KEY");
```

### Specifies Encrypt Cipher
From version 1.0, QtCipherSqlitePlugin supports specifying cipher algorithm at runtime. You could also specify the default cipher when compile the plugin.

#### Specifies Default Cipher at Compile Time
Default cipher is specified at compile time. In order to specify the default cipher, open 'sqlitecipher/sqlite3/sqlite3.pri', find `CODEC_TYPE=CODEC_TYPE_CHACHA20` in line `DEFINES += ...`, change the value of `CODEC_TYPE`. The valid values are:
* `CODEC_TYPE_AES128`
* `CODEC_TYPE_AES256`
* `CODEC_TYPE_CHACHA20`(Default)
* `CODEC_TYPE_SQLCIPHER`

#### Specifies Cipher at Runtime
Connection option `QSQLITE_USE_CIPHER` could specify cipher at runtime. Use code as following:
```c++
QSqlDatabase dbconn = QSqlDatabase::addDatabase("SQLITECIPHER");
dbconn.setDatabaseName("test.db");
dbconn.setPassword("test");
dbconn.setConnectOptions("QSQLITE_USE_CIPHER=sqlcipher");
```
Valid values of `QSQLITE_USE_CIPHER` are:
* `aes128cbc`
* `aes256cbc`
* `chacha20`
* `sqlcipher`

You could set detail parameters of each cipher using connection options.