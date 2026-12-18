# 俄罗斯方块 · Maya 插件 v2.2.0

适用于 Windows 版 Maya 2022，使用 Python 3。

## 安装
从 [GitHub Releases](https://github.com/awase/tetris-maya/releases/latest) 下载 **TetrisMaya.zip**，完整解压。保留 maya_ai 文件夹和 install_maya_ai.py 的相对位置。将 install_maya_ai.py 拖进 Maya 视口，保存工作后重启。安装脚本将原插件与启动文件备份到 scripts 下的 .tetris-backup- 开头的目录。

## 更新
打开顶部菜单「俄罗斯方块 → 更新设置」。默认勾选自动更新。启动后后台检查 GitHub，下载新版并验证 RSA 签名、SHA-256，提示保存场景并重启。取消勾选后仍可点击「检查更新」，发现新版后点击「下载更新」。更新只替换 maya_ai，独立接收器与 UE 端插件需要单独管理。

## 源码
发行包中的 maya_ai 目录包含 Python 源码和运行资源。模型材质工具包括统一上色和合并命名，UE 桥接包括传送与坐标处理。Datasmith 导出与桥接已内置静态网格转换，无需 Blender。GLB 仍沿用 Blender 流程。桥接功能需要相应的外部软件及接收端。