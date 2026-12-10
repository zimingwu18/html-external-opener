# Release checklist

HTML External Opener is already listed in the Obsidian Community plugins directory. Use this checklist for subsequent releases.

## 1. Prepare the version

- Update `manifest.json` and `package.json`, and keep `package-lock.json` in sync.
- Describe user-visible changes in [CHANGELOG.md](CHANGELOG.md).
- Review the English and Chinese READMEs if behavior or settings changed.
- Run `npm ci` and `npm run check` with Node.js 20 or later.

## 2. Test in Obsidian Desktop

Use a separate test Vault. Copy the generated `main.js` and `manifest.json` into `.obsidian/plugins/html-external-opener/`, then enable or reload the plugin.

- Copy the repository's `examples` folder into the Vault. Open its report link from Reading View.
- Open the same link using the editor command in Source Mode and Live Preview.
- Check a Chinese filename and a filename with URL-encoded spaces.
- Check a configured browser executable as well as the system default HTML application.
- Confirm external `https://` links are not intercepted.
- Confirm missing files and paths outside the Vault do not launch an external application.

Automated tests cover parsing, extension filtering, unsafe protocols, settings migration, and path containment. They do not replace testing in the Obsidian desktop application. Record the OS and Obsidian versions you checked.

## 3. Publish the release

1. Commit and push the reviewed source changes.
2. Create a GitHub Release with a tag that **exactly matches** `manifest.json`'s version, without a `v` prefix.
3. Write release notes explaining the changes and any compatibility requirements.
4. Attach `release-assets/main.js` and `release-assets/manifest.json` as **individual files**. A source archive is not a substitute for these assets.
5. Publish the release and verify both assets are downloadable.

Generated `main.js` and `release-assets/` are excluded from source control. The current plugin does not require `styles.css`.

If you raise the minimum Obsidian version, follow Obsidian's current plugin versioning guidance and provide the appropriate `versions.json` mapping before publishing.

## 4. Verify the update

Check the Community plugin listing and install or update the published version in a test Vault. A new directory submission is not needed for each release.
