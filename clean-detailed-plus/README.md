# Clean Detailed Plus

[返回主题列表与启用步骤](../README.md) · [主题配置](clean-detailed-plus.omp.json)

双行提示符。第一行显示运行环境和上一条命令的结果，第二行显示粉色文件夹图标和完整路径，紧接着就能输入命令。

## 在项目中

![命令成功，显示绿色圆勾、Node.js 版本、分支名和改动数量](clean-detailed-plus-project.png)

图中，`11ms` 后的绿色圆勾表示上一条命令执行成功。右侧的 `22.22.3` 是 Node.js 版本，`feat/keyboard-shortcuts` 是当前分支。

| 分支后的标记 | 示例含义 |
| --- | --- |
| `↑1` | 本地分支比上游分支领先 1 个提交 |
| 编辑图标后的 `~2` | 工作区有 2 个文件已修改，尚未暂存 |
| 勾选框后的 `+1` | 暂存区有 1 个新增文件 |

## 在普通目录中

![主目录中的失败状态，耗时后显示红色圆叉，右侧只保留时钟](clean-detailed-plus.png)

红色圆叉表示上一条命令失败或被中断。刚打开终端、尚未执行命令时，状态图标留空。可以在 zsh 中依次执行 `true` 和 `false`，观察圆勾和圆叉的切换。

## 常见问题

**为什么右侧有时只显示时钟？**

进入 Git 仓库后会显示分支和改动，离开后自动隐藏。检测到 Node.js 项目且能读取版本时，才会显示版本号。

**为什么分屏时偶尔多出一行？**

主题优先保留完整分支名和绝对路径。首行空间不足时，右侧信息会换行。路径仍然放在输入光标前。

**为什么两个终端的圆勾和圆叉大小不同？**

先检查每个终端的字体设置。在 kitty 和 ELYTerminal 中都选择 `Hurmit Nerd Font` 普通版，可以减少图标大小的差异。`Hurmit Nerd Font Mono` 的圆形图标较小。

## 设计来源

基于 [clean-detailed](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/clean-detailed.omp.json)，去掉内存用量，借鉴 [wholespace](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/themes/wholespace.omp.json) 的 Node.js 标签和粉色路径，并采用 Powerlevel10k 风格的边框。

上游主题版权为 `Copyright 2022 Jan De Dobbeleer`。参见 [Oh My Posh 上游许可](https://github.com/JanDeDobbeleer/oh-my-posh/blob/main/COPYING) 与[本仓库许可](../LICENSE)。
