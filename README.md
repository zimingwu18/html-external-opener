# HTML External Opener

Open local HTML pages from your Obsidian notes in a browser.

[![Community plugin](https://img.shields.io/badge/Obsidian-Community_plugin-7856b8?logo=obsidian&logoColor=white)](https://obsidian.md/plugins?id=html-external-opener)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fobsidianmd%2Fobsidian-releases%2Fmaster%2Fcommunity-plugin-stats.json&query=%24%5B%27html-external-opener%27%5D.downloads&label=downloads&color=536b56)](https://obsidian.md/plugins?id=html-external-opener)
[![Release](https://img.shields.io/github/v/release/zimingwu18/html-external-opener?color=555555)](https://github.com/zimingwu18/html-external-opener/releases/latest)
[![MIT License](https://img.shields.io/github/license/zimingwu18/html-external-opener?color=555555)](LICENSE)

**[Install in Obsidian](https://obsidian.md/plugins?id=html-external-opener)** �� [Quick start](#quick-start) �� [Settings](#settings) �� **[��������](README.zh-CN.md)**

![Overview diagram: a note links to an HTML file in the same Vault, which opens in an external browser.](docs/images/overview.svg)

Keep a report, interactive chart, or standalone demo next to your notes. Add a normal Markdown link, then click it in Reading View to open the page externally. Use your system's default HTML application or choose a browser in settings.

- Opens `.html` and `.htm` files stored in your Vault.
- Resolves links from the current note, including Chinese filenames and encoded spaces.
- Provides an editor command for Source Mode and Live Preview.
- Checks that the target stays inside the Vault. No telemetry or network requests from the plugin.

Requires **Obsidian Desktop 1.5.0+** and a local filesystem Vault. Supports Windows, macOS, and Linux.

## Install

Available now in **Obsidian Community plugins**.

1. Open **Settings �� Community plugins �� Browse**.
2. Search for **HTML External Opener**.
3. Select **Install**, then **Enable**.

[Open the plugin listing ��](https://obsidian.md/plugins?id=html-external-opener)

![Installation guide: browse Community plugins, search HTML External Opener, then install and enable.](docs/images/install.svg)

<details>
<summary>Manual installation</summary>

1. Download `main.js` and `manifest.json` from the [latest release](https://github.com/zimingwu18/html-external-opener/releases/latest).
2. Create `.obsidian/plugins/html-external-opener/` inside your Vault and put both files directly in it.
3. Restart Obsidian and enable **HTML External Opener** in **Settings �� Community plugins**.

</details>

## Quick start

### 1. Put an HTML file next to your note

Copy this repository's entire [examples folder](examples) into your Vault, or use an HTML file you already have.

```text
Your Vault/
������ examples/
    ������ Start here.md
    ������ weekly-report.html
```

### 2. Add a Markdown link

Inside `Start here.md`:

```markdown
[Open weekly report](weekly-report.html)
```

The path is relative to the note. For a file in a subfolder, include that folder: `[Open report](reports/weekly-report.html)`.

![Link guide: the note and HTML file share a folder; the Markdown link points to weekly-report.html.](docs/images/link-path.svg)

### 3. Open the page

| Where you are | What to do |
| --- | --- |
| **Reading View** | Click the link. The local HTML page opens externally. |
| **Source Mode / Live Preview** | Put the cursor inside the Markdown link. Open the Command Palette (`Ctrl/Cmd + P`) and run **HTML External Opener: Open HTML link at cursor in external browser**. |

For filenames with spaces, use angle brackets or URL encoding:

```markdown
[Open report](<reports/weekly report.html>)
[Open report](reports/weekly%20report.html)
[�򿪱���](reports/ÿ�ܱ���.html)
```

## Settings

Start with the defaults. Set a browser path if your system opens HTML files in an editor, or you prefer a particular browser.

<img src="https://github.com/user-attachments/assets/abad9ae2-fa75-49fd-a67a-9fffbe5e94a6" width="855" alt="HTML External Opener settings in Obsidian: browser executable path, HTML extensions, and rendered-link interception." />

*Settings screenshot. The workflow illustrations above are diagrams.*

| Setting | Default | When to change it |
| --- | --- | --- |
| **Browser executable path** | Empty: system's HTML file association | Set an absolute path to a browser executable to always use that browser. |
| **HTML extensions** | `html, htm` | Edit the comma-separated list of extensions handled by the plugin. |
| **Intercept rendered Markdown links** | On | Turn off automatic opening from rendered links; the editor command remains available. |

Example Chrome executable path on Windows:

```text
C:\Program Files\Google\Chrome\Application\chrome.exe
```

Use the actual path on your machine. On macOS, use the executable inside the app bundle, such as `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`.

## Troubleshooting

| What happens | What to check |
| --- | --- |
| Clicking a link does not open the page | Confirm the plugin is enabled, use Reading View, and turn on **Intercept rendered Markdown links**. In the editor, use the command above. |
| ��HTML file not found in this Vault�� | Check the filename and the path relative to the current note. Keep the file inside the same Vault. |
| The page opens in a text editor | Change the system's default application for HTML files, or set **Browser executable path**. |
| A custom browser will not launch | Enter an absolute path to an existing executable, without command-line flags. |
| The page opens, but a script or request fails | Pages requiring a web server, some module imports, or service workers may need a local development server. |
| A `#section` link loses its fragment | Configure a browser executable. The system-default opening method does not forward fragments. |

Still stuck? [Open an issue](https://github.com/zimingwu18/html-external-opener/issues/new?template=bug_report.md) with your Obsidian version, OS, example link, and what happened.

## Scope and privacy

The plugin handles Vault-local files. It does not intercept external protocols such as `https:`, `mailto:`, or `file:`. Obsidian Mobile and remote/custom Vault adapters are not supported.

Before opening a file, it checks the real filesystem path and rejects files or symlinks that resolve outside the Vault. A configured browser is launched without a shell command. The plugin makes no network requests and collects no usage data.

HTML pages can run JavaScript and load remote resources in your browser. Only open pages you trust. See [SECURITY.md](SECURITY.md) for security reporting.

## Contributing

Bug reports, documentation fixes, and focused pull requests are welcome. For local development, use **Node.js 20+**:

```bash
npm ci
npm run check
```

This runs the tests, builds the plugin, and checks the manifest. Build output goes to `main.js` and `release-assets/`; generated files are excluded from Git.

[Contribution guide](CONTRIBUTING.md) �� [Changelog](CHANGELOG.md) �� [Release checklist](PUBLISHING.md) �� [MIT License](LICENSE)
