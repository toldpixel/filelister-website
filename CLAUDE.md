index.html, one page, in this order:
1. Hero: headline that says the benefit in one line (e.g. "A list of all your files.
   Ready to print or open in Excel in seconds."), one sentence below, the main button
   "Download for Windows (free)" linking to /download/windows, and a small info line
   "Version 0.2.0 · Windows 10 and 11 · ~85 MB". Next to it the main screenshot.
2. "How it works": 3 steps with short text: Drop a folder → See every file → Save as Excel or print.
3. Features: 6 short cards for what exists in v0.2 (folder tree with file counts, search and
   sort, Excel with clickable links, network drives, fast with 100,000+ files, files never leave
   your computer). Mark "Print and PDF" honestly as "Coming soon".
4. Who it's for: offices, archives, project folders, anyone who needs to document folders.
5. FAQ: Is it free? Does it send my files anywhere? Windows only? (Mac planned: link
   "Email me when it's ready" as a mailto link for now) What does the Windows warning mean?
6. Footer: Impressum, Datenschutz, Changelog, feedback email.

thanks.html: "Your download is starting" + 3 install steps with placeholders for screenshots,
a short explanation of the Windows SmartScreen warning for the beta ("More info → Run anyway"),
and a feedback link. The download button on index.html should open thanks.html and start the
download (/download/windows) at the same time, without JavaScript tricks that break the plain link.

Also create: changelog.html (filled from the 0.1.0 entry below), impressum.html and
datenschutz.html as clearly marked placeholders, version.json (latest 0.1.0, placeholders for
the rest), and _redirects with the download rule from CLAUDE.md (use the placeholder <OWNER>).

Design: calm and modern, lots of whitespace, one accent color similar to the app's blue
(AtlantaFX Primer Light), system font stack or one self-hosted font, works on phones.
No external requests of any kind.

Changelog 0.1.0: [paste the 0.1.0 section of the app's CHANGELOG.md here]

When done: list what I still need to fill in (placeholders), then commit.

## version.json format

`https://folderscribe.com/version.json` is read by the app's "A new version is available" check.
It is served as `Content-Type: application/json` with `Cache-Control: max-age=300` (see `_headers`).

```json
{
  "latest": "0.1.0",
  "releaseDate": "2026-11-27",
  "downloadUrl": "https://folderscribe.com/download/windows",
  "notesUrl": "https://folderscribe.com/changelog.html",
  "critical": false
}
```

| Field | Type | Required | Meaning |
|---|---|---|---|
| `latest` | string | yes | Newest released version, `X.Y.Z`, the same as `<version>` in the app's `pom.xml`. |
| `releaseDate` | string | yes | Release date of `latest`, `YYYY-MM-DD`. |
| `downloadUrl` | string | yes | Where the "Download" button in the app leads. |
| `notesUrl` | string | yes | The changelog page, for "What's new". |
| `critical` | boolean | yes | `true` only for an important fix (e.g. data loss or security): the app urges the update more clearly. Normally `false`. |
| `sha256` | string | optional for now | SHA-256 hash of the installer (.msi), 64 hex characters, so the app can check the download. |

Rules:
- The app must ignore fields it doesn't know, so new fields can be added without breaking older versions.
- Update this file at every release, together with the download rule in `_redirects` and `changelog.html`.
## Release checklist (every new version)

The installer is published as a GitHub release of this public repository, `toldpixel/filelister-website`
(Releases page; the website files themselves are not affected). For version X.Y.Z:

1. In the app: "release vX.Y.Z", then `.\build-installer.ps1` → `Folderscribe-X.Y.Z.msi`; note its size and SHA-256.
2. Create the release `vX.Y.Z` in `filelister-website` and upload the `.msi` with exactly that file name.
3. Website, in this order, then push (Cloudflare deploys right away):
   - `_redirects`: version and file name in the download rule
   - `version.json`: `latest`, `releaseDate`, `sha256`
   - `changelog.html`: the new section on top, copied from the app's CHANGELOG.md
   - version line and size in `index.html` and `de/index.html`; version in `thanks.html` and `de/danke.html` (link text and feedback subject)
4. Check: https://folderscribe.com/download/windows downloads the new file.

Never push the website before step 2: the download link and the app's update message would point to a missing file.

## Languages

English pages in the root, German pages in `de/` (`de/index.html`, `de/danke.html`). Every change to the
English pages needs the same change in German. Impressum and Datenschutz exist only in German; the changelog only in English.
