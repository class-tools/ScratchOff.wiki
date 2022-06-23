### 资源文件

`website` 文件夹下用于存放程序运行时可能需要跳转到网页的快捷方式，**目前**程序只会使用 `issues.url`，但**将来**会使用其他文件。

`pictures` 文件夹下用于存放程序运行时需要的图片，程序使用时只使用后缀名为 `.jpg`、`.jpeg`、`.png`、`.bmp` 的文件。

`font.ttf` 是程序运行时需要的字体。

### 运行时生成

`log` 文件夹下用于存放 `.log` 日志文件，保存着每一次程序运行的详细信息，您在报告错误时可以向我们发送该次运行日志文件。

### 目录结构

```
ScratchOff
- font.ttf
- pictures/
- - ren-yc.png
- - class-tools.png
- - ...
- website/
- - releases.url
- - wiki.url
- - issues.url
- log/
- - 20220101011307.log
- - 20220620133006.log
- - latest.log
- - ...
```