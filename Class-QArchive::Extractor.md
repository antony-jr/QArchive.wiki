The Extractor Takes care of **extraction** of archives with the help of libarchive.   
This class runs on a seperate thread to avoid blocking by **libarchive**.

### Constructors

| Extractor(QObject *parent = NULL) |                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------|
| Extractor(const QString&)         | Simply add a single archive , any format Most likely will be used for 7zip. |
| Extractor(const QStringList&)     | Add all archives from the QStringList in order.                               |


### Methods

| void addArchive(const QString&)     | Add a archive to the queue.                             |
|-------------------------------------|---------------------------------------------------------|
| void addArchive(const QStringList&) | Add a set of archives to the queue.                     |
| void removeArchive(const QString&)  | Remove's a archive from the queue matching the QString. |

### Slots

| void start(void) 	| Starts or resumes the extractor. (Inherited from QThread) 	|
|------------------	|-----------------------------------------------------------	|
| void stop(void)  	| Stops or pauses the extractor. (Inherited from QThread)   	|  


