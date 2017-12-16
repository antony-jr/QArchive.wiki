The Compressor Takes care of **compression** of archives with the help of libarchive.   
This class runs on a seperate thread to avoid blocking by **libarchive**.

## Table of Contents
* [Class Anatomy](https://github.com/antony-jr/QArchive/wiki/Class-QArchive::Compressor#class-anatomy)

# Class Anatomy

### Constructors

| Compressor(QObject *parent = NULL) |                                                                                    |
|-----------------------------------|-----------------------------------------------------------------------------------|
| Compressor(const QString&)         | Set the archive path only.                                                   |
| Compressor(const QString& , const QString&)| Set the archive path and add a single file or folder.                  |
| Compressor(const QString& , const QStringList&) | Set the archive path and add files and folder from the list.      |

### Methods

| void addFiles(const QString&)     | Add a file or folder to the list.                          |
|-------------------------------------|---------------------------------------------------------|
| void addFiles(const QStringList&)   | Add a set of files and folder to the list.                   |
| void removeFiles(const QString&)    | Remove's a files and folder from the list matching the QString. |
| void removeFiles(const QStringList&)    | emove's a files and folder from the list matching the QStringList. |
| void setArchive(const QString&)      | Sets the path for the new archive.                            |
| void setArchiveFormat(short)         | Sets the format of the archive.                                |
### Slots

| void start(void) 	| Starts or resumes the compression. (Inherited from QThread) 	|
|------------------	|-----------------------------------------------------------	|
| Stoping and Terminating| Refer QtDocs for information on stoping QThread.   	|  

### Signals

| void finished()                    	| Emitted when all extraction job is done.                           	|
|------------------------------------	|--------------------------------------------------------------------	|
| void compressing(const QString&)    	| Emitted with the filename beign compressing.                         	|
| void compressed(const QString&)     	| Emitted with the filename that has been compressed.                 	|
| void error(short , const QString&) 	| Emitted when something goes wrong! This does provide the filename. 	|   
