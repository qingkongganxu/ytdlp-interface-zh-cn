# yt-dlp-interface 简体中文本地化版

这是一个非官方的简体中文本地化与界面优化版本，基于 `Terence0816/ytdlp-interface-zh-TW` v2.19.1。翻译已编译进程序，无需单独安装语言包。

## 下载使用

Windows x64 程序：[`dist/ytdlp-interface.exe`](dist/ytdlp-interface.exe)。程序需要同目录中的 yt-dlp、FFmpeg 等依赖；源码构建包包含所需的依赖归档。

## 构建

需要 MSVC v143（含 ATL）、Windows SDK、CMake 和 Windows 的 `tar`/7-Zip。运行：

```bat
build_zh_cn.bat Release x64 v143
```

上游来源：

- 原项目：[ErrorFlynn/ytdlp-interface](https://github.com/ErrorFlynn/ytdlp-interface)
- 简体化基础：[Terence0816/ytdlp-interface-zh-TW](https://github.com/Terence0816/ytdlp-interface-zh-TW)

## 隐私

仓库不包含个人设置文件、浏览器 Cookie、下载媒体、日志、构建缓存或本机绝对路径。请勿把自己的 `ytdlp-interface.json` 上传到仓库。

## 许可证

程序遵循根目录中的 MIT 许可证；`ytdlp-interface dependencies.7z` 内的第三方依赖各自保留其许可证和版权声明。
