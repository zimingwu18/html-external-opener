# HTML External Opener

在 Obsidian 笔记中点击本地 HTML 链接，用浏览器打开页面。

[安装插件](https://obsidian.md/plugins?id=html-external-opener) · [快速开始](#快速开始) · [设置](#设置) · [English](README.md)

![流程示意：Obsidian 笔记链接到同一 Vault 内的 HTML 文件，再交给外部浏览器打开。](docs/images/overview.zh-CN.svg)

把交互图表、HTML 报告或网页演示与笔记放在一起，通过普通 Markdown 链接打开。阅读视图下直接点击；编辑时可以使用命令面板。默认使用系统的 HTML 打开程序，也可以指定浏览器。

- 支持 Vault 内的 `.html`、`.htm` 文件。
- 根据当前笔记解析链接，支持中文文件名和编码后的空格。
- 提供源码模式、实时预览下的打开命令。
- 打开前检查文件是否位于 Vault 内；插件不联网、不收集使用数据。

适用于 **Obsidian 桌面版 1.5.0 及以上版本**，支持 Windows、macOS、Linux，需要本地文件系统 Vault。

## 安装

插件**已上架 Obsidian 社区插件市场**，可以直接搜索安装。

1. 打开 **设置 → 第三方插件 → 浏览**。
2. 搜索 **HTML External Opener**。
3. 点击 **安装**，然后**启用**。

[打开插件商店页面 →](https://obsidian.md/plugins?id=html-external-opener)

![安装步骤示意：浏览社区插件，搜索 HTML External Opener，安装并启用。](docs/images/install.zh-CN.svg)

<details>
<summary>手动安装</summary>

1. 从 [最新 Release](https://github.com/zimingwu18/html-external-opener/releases/latest) 下载 `main.js` 和 `manifest.json`。
2. 在 Vault 内创建 `.obsidian/plugins/html-external-opener/` 文件夹，将两个文件直接放入其中。
3. 重启 Obsidian，在 **设置 → 第三方插件** 中启用插件。

</details>

## 快速开始

### 1. 把 HTML 文件放进 Vault

将仓库的整个 [examples 文件夹](examples)复制到 Vault 中，也可以使用自己的 HTML 文件。

```text
你的 Vault/
└── examples/
    ├── Start here.md
    └── weekly-report.html
```

### 2. 在笔记里添加链接

在 `Start here.md` 中写入：

```markdown
[打开每周报告](weekly-report.html)
```

路径相对于当前笔记。如果 HTML 文件放在子文件夹里，就加上文件夹名，例如 `[打开报告](reports/weekly-report.html)`。

![相对路径示意：笔记与 HTML 文件在同一文件夹，链接指向 weekly-report.html。](docs/images/link-path.zh-CN.svg)

### 3. 打开页面

| 当前模式 | 操作 |
| --- | --- |
| **阅读视图** | 直接点击链接，在外部程序中打开 HTML。 |
| **源码模式 / 实时预览** | 将光标放进 Markdown 链接内，按 `Ctrl/Cmd + P` 打开命令面板，执行 **HTML External Opener: Open HTML link at cursor in external browser**。 |

文件名包含空格时，用尖括号包住路径，或将空格写成 `%20`：

```markdown
[打开报告](<reports/weekly report.html>)
[打开报告](reports/weekly%20report.html)
[打开报告](reports/每周报告.html)
```

## 设置

默认设置即可开始使用。如果系统把 HTML 文件交给文本编辑器，或你想固定使用某个浏览器，再填写浏览器路径。

<img src="https://github.com/user-attachments/assets/abad9ae2-fa75-49fd-a67a-9fffbe5e94a6" width="855" alt="Obsidian 中的插件设置截图，包含浏览器路径、HTML 扩展名和渲染链接拦截开关。" />

*此处为设置界面的截图；前面的流程配图是示意图。*

| 设置项 | 默认值 | 用途 |
| --- | --- | --- |
| **Browser executable path** | 留空 | 使用系统的 HTML 文件关联；填写浏览器可执行文件的绝对路径后，改用指定浏览器。 |
| **HTML extensions** | `html, htm` | 插件处理的扩展名，用英文逗号分隔。 |
| **Intercept rendered Markdown links** | 开启 | 控制是否自动打开渲染后的本地 HTML 链接；关闭后仍可使用编辑器命令。 |

Windows 上的 Chrome 路径示例：

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
```

请以你电脑上的实际路径为准。macOS 需要填写应用包内的可执行文件，例如 `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`。

## 常见问题

| 现象 | 排查方法 |
| --- | --- |
| 点击没有打开页面 | 确认插件已启用，切换到阅读视图，并开启 **Intercept rendered Markdown links**。编辑模式下请使用命令面板。 |
| 提示找不到 HTML 文件 | 检查文件名和相对于当前笔记的路径，确认文件位于同一 Vault 内。 |
| HTML 被文本编辑器打开 | 修改系统对 HTML 文件的默认打开程序，或填写 **Browser executable path**。 |
| 指定浏览器无法启动 | 填写实际存在的可执行文件的绝对路径，不要附加命令行参数。 |
| 页面能打开，但脚本或请求失败 | 部分模块导入、请求或 Service Worker 需要通过本地 Web 服务器运行。 |
| `#section` 锚点没有生效 | 指定浏览器可执行文件。系统默认打开方式不会传递锚点。 |

如果仍有问题，请[提交 Issue](https://github.com/zimingwu18/html-external-opener/issues/new?template=bug_report.md)，附上 Obsidian 版本、操作系统、示例链接和实际表现。

## 使用范围与隐私

插件只处理当前 Vault 内的本地文件，不拦截 `https:`、`mailto:`、`file:` 等外部协议。不支持 Obsidian 移动端、远程或自定义 Vault 适配器。

打开前会检查文件真实路径，拒绝越界文件和指向 Vault 外部的符号链接。指定浏览器通过不使用 shell 的方式启动。插件不发送网络请求，也不收集使用数据。

HTML 页面本身仍可能执行 JavaScript 或加载远程资源，请只打开可信来源的页面。安全问题的反馈方式见 [SECURITY.md](SECURITY.md)。

## 参与贡献

欢迎反馈问题、完善文档或提交范围明确的改动。本地开发需要 **Node.js 20 及以上版本**：

```bash
npm ci
npm run check
```

上述命令会运行测试、构建插件并检查 manifest。构建结果位于 `main.js` 和 `release-assets/`，无需提交到 Git。

[贡献指南](CONTRIBUTING.md) · [更新记录](CHANGELOG.md) · [发布检查清单](PUBLISHING.md) · [MIT 许可证](LICENSE)
