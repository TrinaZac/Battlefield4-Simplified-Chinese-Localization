# Battlefield 4™ 简体中文汉化 Mod

**当前版本 v1.1.0**　[下载汉化压缩包](https://github.com/TrinaZac/Battlefield4-Simplified-Chinese-Localization/raw/refs/heads/main/Battlefield4%E2%84%A2%20Simplified%20Chinese%20Localization.zip)

本 Mod 将《Battlefield 4™》的繁体中文转换为简体中文，调整了部分菜单、装备和设置说明的用词，补充了繁体中文版遗漏的设置描述，并参考英文原文修正了部分误译。

## 1.1.0 更新内容

- 双击安装或卸载脚本后会自动申请管理员权限，修复了主菜单中文缓存文件受写入限制时安装失败的问题。
- `cas_09.cas` 只备份和修改汉化涉及的区段，减少磁盘占用。保留无关改动，检测到目标资源冲突时会停止并提示。
- 新备份统一保存在游戏目录下的 `.bf4-simplified-chinese` 文件夹中。升级时会识别并导入有效的 1.0.0 备份。
- 改进了 Steam 恢复原版资源后的修复流程，以及安装或卸载中断后的恢复处理。

## 安装与升级

1. 在 Steam 中将《Battlefield 4™》的语言设为繁体中文，等待下载或更新完成。
2. 首次安装游戏或重装后，先启动游戏进入主菜单，再退出游戏，让游戏生成前端缓存。
3. 将压缩包解压到空文件夹，保持 `Install.cmd`、`Uninstall.cmd` 和 `BF4.zh-Hans.dat` 在同一目录。
4. 双击 `Install.cmd`，在 Windows 管理员权限提示中选择“是”。等待窗口提示安装完成后再启动游戏。

从 1.0.0 升级时，请保留原有备份，直接运行新版 `Install.cmd`。安装或卸载期间请勿启动游戏或关闭脚本窗口。请保留游戏目录下的 `.bf4-simplified-chinese` 文件夹，以便修复和卸载。

## 修复

如果 Steam 验证游戏文件、游戏更新或 EA 客户端更新后部分文字恢复为繁体，请退出游戏，重新双击 `Install.cmd`。脚本会检查并修复被覆盖的汉化资源。上次操作意外中断时，请重新运行对应脚本。

## 卸载

退出游戏，双击 `Uninstall.cmd` 并允许管理员权限。脚本会还原汉化涉及的资源，确认还原成功后清理本次安装的备份。

## 兼容性与反馈

本 Mod 面向 Windows 上的 Steam 繁体中文版，兼容 Steam Build 10351742 和 27214722。已在 Windows 11 上的 Steam Build 27214722 实机验证。安装时会检查汉化涉及的资源，游戏版本号变化本身不会阻止安装。

如遇问题，请将窗口中的错误提示截图发到本仓库的 [Issues](https://github.com/TrinaZac/Battlefield4-Simplified-Chinese-Localization/issues)，或邮件联系 zac032203@gmail.com。
