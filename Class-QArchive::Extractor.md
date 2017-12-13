The Extractor Takes care of **extraction** of archives with the help of libarchive.   
This class runs on a seperate thread to avoid blocking by **libarchive**.

### Constructors

| Extractor(QObject *parent = NULL) |                                                                                   |
|-----------------------------------|-----------------------------------------------------------------------------------|
| Extractor(const QString&)         | Simply add a single archive , any format Most likely will be used for 7zip. |
| Extractor(const QStringList&)     | Add all archives from the QStringList in order.                               |