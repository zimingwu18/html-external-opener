# Contributing

Thanks for helping improve HTML External Opener. Documentation fixes and small bug fixes can go straight to a pull request. For a larger change, open an issue first so we can agree on its scope.

## Report a problem

Use the [bug report template](https://github.com/zimingwu18/html-external-opener/issues/new?template=bug_report.md). Include your OS, Obsidian version, plugin version, a sample link, and steps to reproduce. Use a minimal example instead of sharing private Vault contents.

For a security vulnerability, follow [SECURITY.md](SECURITY.md).

## Make a change

1. Fork the repository and create a branch for your change.
2. Use Node.js 20 or later, then run `npm ci`.
3. Keep the change focused. Avoid runtime dependencies without a clear need.
4. Run `npm run check` to test, build, and validate the manifest.
5. If behavior changes, try it in an Obsidian test Vault and describe what you checked in the pull request. The [examples](examples) folder provides a starting point.
6. Submit a pull request explaining the problem and the resulting behavior. Include screenshots for visible changes.

Do not commit generated `main.js` or `release-assets/`. For documentation edits, keep [English](README.md) and [Chinese](README.zh-CN.md) instructions consistent. Editable workflow illustrations live in `docs/images/` as SVG files.
