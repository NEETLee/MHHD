# 怪物猎人 HD（MHHD）单机版

这里提供 Windows 单机版下载和更新公告。单机版免费，禁止倒卖。

[下载安装器](https://github.com/NEETLee/MHHD/releases) · [下载语言包 / Language packs](https://github.com/NEETLee/MHHD-Translations/releases) · [翻译工程 / Edit translations](https://github.com/NEETLee/MHHD-Translations#readme)

## 下载

请到 [Releases](https://github.com/NEETLee/MHHD/releases) 下载安装器，并按对应版本的说明准备原版游戏客户端。若列表为空，表示首个公开版本尚未发布。

单机游玩无需注册或联网。

## 使用语言包

游戏默认使用简体中文。想换成 **English、日本語或繁體中文**，可以在 [语言包 Releases](https://github.com/NEETLee/MHHD-Translations/releases) 选择对应的 ZIP。若暂时没有成品，也可以按下方说明自行打包。

1. 在发布页的 **Assets** 中下载文件名带有 `en-us`、`ja-jp` 或 `zh-hant` 的语言 ZIP，保持压缩状态。
2. 打开启动器的「Mod 管理 → 语言 Mod」，点「安装语言 ZIP」，选择文件并启用。下次启动游戏时生效。
3. 同一时间只能启用一种游戏语言。升级同一语言包请点「更新语言 ZIP」，停用后恢复原版简体中文。

启动器的界面语言可以在设置里单独选择。译文还在完善，未翻译的内容和图片里的文字可能仍显示中文。

## 自己修改翻译

[MHHD-Translations](https://github.com/NEETLee/MHHD-Translations#readme) 提供现有译文、可视化编辑器和 Windows 离线打包工具。可以只改自己在意的几句话，无需申请权限或提交译文。

克隆仓库，或用 **Code → Download ZIP** 下载并解压翻译工程。按仓库说明，用 `MHHD-Text.exe` 从自己的游戏目录导出原文，打开 `Edit.html` 搜索和修改，再用打包工具生成语言 ZIP。成品位于 `dist/`。首次使用自制包时请选择「安装语言 ZIP」，原有发布版可以保留。
