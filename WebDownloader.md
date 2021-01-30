## WebDownloader

Subclass of <a href="#downloader">Downloader</a> that use <a href="https://docs.microsoft.com/dotnet/api/system.net.webclient">System.Net.WebClient</a> to download a zipped version of the project from a direct download url.

## Constructor(window, url)

Constructor method.

| Name | Description |
| ---- | ----------- |
| window | *XVLauncher.MainWindow*<br><a href="https://github.com/sasso-effe/XVLauncher/wiki/MainWindow">MainWindow</a> where are placed GUI elements to be updated to show progress. |
| url | *System.String*<br>direct link to download a .zip including the .exe to be launched and all the files needed. |