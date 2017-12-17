The **Reader** makes it easy for you to list all files in an archive   
, This can be very usefull sometimes. ❤️ 

### Table of Contents
* [Class Anatomy](#class-anatomy)
* [Usage](#usage)
* [Handling error's](https://github.com/antony-jr/QArchive/wiki/Class-QArchive::Extractor#handling-errors)
* [A Simple Example](#example)

# Class Anatomy
### Constructors

| Reader(QObject *parent = NULL) |                                                  |
|--------------------------------|--------------------------------------------------|
| Reader(const QString&)         | Sets a single archive and Constructs the reader. |

### Methods

| void setArchive(const QString&) | Sets a single archive.                  |
|---------------------------------|-----------------------------------------|
| const QStringList& listFiles()  | Get the files stored in this class.     |
| void clear()                    | Clears everything stored in this class. |

### Slots

### Signals

| void archiveFiles(const QString& , const QStringList&) | Emitted when we got all the files from the archive. |
|--------------------------------------------------------|-----------------------------------------------------|
| void error(short , const QString&)                     | Emitted when something goes wrong.                  |