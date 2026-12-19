# oh-my-posh-themes

这里收录我日常使用的 [Oh My Posh](https://ohmyposh.dev/) 主题。每个主题都放在同名目录里，单独取用其中的 `.omp.json` 文件即可。

## [Clean Detailed Plus](clean-detailed-plus/README.md)

我经常在多个分支之间切换，希望能一眼看清当前分支和所在目录。这个主题把 Git 分支和工作区状态放在首行右侧，完整路径则放到输入光标前。

![Clean Detailed Plus 项目预览，右侧显示 Node.js 版本和 Git 分支，输入行显示完整路径](clean-detailed-plus/clean-detailed-plus-project.png)

[查看主题配置](clean-detailed-plus/clean-detailed-plus.omp.json) · [状态标记与更多预览](clean-detailed-plus/README.md)

## 快速启用

先按 [macOS 安装指南](https://ohmyposh.dev/docs/installation/macos) 或 [Windows 安装指南](https://ohmyposh.dev/docs/installation/windows) 安装 Oh My Posh。本页预览使用 Oh My Posh `33.4.2` 与 `Hurmit Nerd Font`。请按[字体指南](https://ohmyposh.dev/docs/installation/fonts)安装字体，并在终端设置中选中它。

### 先看效果

在仓库根目录运行以下命令即可预览，无需修改 Shell 启动文件。

```sh
oh-my-posh print preview --config ./clean-detailed-plus/clean-detailed-plus.omp.json
```

### 设为默认主题

将 [clean-detailed-plus.omp.json](clean-detailed-plus/clean-detailed-plus.omp.json) 复制到用户主目录下的 `.config/oh-my-posh/`，目录不存在时先创建。根据所用的 Shell 选择对应配置。已有 `oh-my-posh init` 时，只需替换原来的 `--config` 路径。

#### macOS · zsh

在 `~/.zshrc` 中使用以下配置。

```zsh
eval "$(oh-my-posh init zsh --config "$HOME/.config/oh-my-posh/clean-detailed-plus.omp.json")"
```

#### Windows · PowerShell 7

在 PowerShell 的 `$PROFILE` 文件中使用以下配置。

```powershell
oh-my-posh init pwsh --config "$HOME/.config/oh-my-posh/clean-detailed-plus.omp.json" | Invoke-Expression
```

保存后打开新的终端标签页。如果希望直接使用仓库里的主题，可将 `--config` 后的路径改为该文件的绝对路径。详见 [Oh My Posh 自定义主题指南](https://ohmyposh.dev/docs/installation/customize)。

[更新记录](CHANGELOG.md) · [MIT 许可](LICENSE)
