Subclass of <a href="https://github.com/sasso-effe/XVLauncher/wiki/Downloader">Downloader</a> that handle updates from GitLab repository.

## Constructor(window, url, oldPath, newPath, handler)

Constructor method.

| Name | Description |
| ---- | ----------- |
| window | *XVLauncher.MainWindow*<br><a href="https://github.com/sasso-effe/XVLauncher/wiki/MainWindow">MainWindow</a> instance where are placed GUI elements to be updated to show progress. |
| url | *System.String*<br> |
| oldPath | *System.Collections.Generic.List{System.String}*<br>List of path that do not exists in the new update, because file have been mooved or deleted. |
| newPath | *System.Collections.Generic.List{System.String}*<br>List of new path |
| handler | *XVLauncher.UpdateHandler*<br>An instance of <a href="https://github.com/sasso-effe/XVLauncher/wiki/UpdateHandler">UpdateHandler</a> |