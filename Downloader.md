Abstract class that provides the template method Download(). It is implemented by <a href="https://github.com/sasso-effe/XVLauncher/wiki/WebDownloader">WebDownloader</a> and <a href="https://github.com/sasso-effe/XVLauncher/wiki/MegaDownloader">MegaDownloader</a>.

### Constructor(window, url)

Constructor method.

| Name | Description |
| ---- | ----------- |
| window | *XVLauncher.MainWindow*<br><a href="https://github.com/sasso-effe/XVLauncher/wiki/MainWindow">MainWindow</a> instance where are placed GUI elements to be updated to show progress. |
| url | *System.String*<br> |

### Download

Template method that only handle exceptions and do some simples GUI changes. Real Download implementation is delegated to sublasses that must implement the abstract method <a href="https://github.com/sasso-effe/XVLauncher/wiki/Downloader#downloadimplementation">Downloader.DownloadImplementation</a>.



### DownloadImplementation

Abstract method to be implemented by subclasses, that must provide download implementation, possibly asynchronously.  It is called by the template method <a href="https://github.com/sasso-effe/XVLauncher/wiki/Downloader#download">Downloader.Download</a>
