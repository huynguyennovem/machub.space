# MacHub Changelog

> Release notes for MacHub.

## Version 1.4.0 Git Setup pins a GitHub CLI account

Git Setup can now drop a `.envrc` into the repository so the GitHub CLI keeps using one account in that folder.

- **Pin GitHub CLI account:** A new switch writes `export GH_TOKEN=$(gh auth token --user <account>)` to `.envrc` once the clone or sync finishes and adds `.envrc` to `.gitignore`, so `gh` and tools that read `GH_TOKEN` stop switching to whichever account is active elsewhere.
- **Pick the account:** Choose from the accounts signed in to the GitHub CLI; MacHub preselects the one matching your SSH alias. Without `gh`, type the username. Works for github.com repositories. When direnv is installed, MacHub runs `direnv allow` for you so the shell loads the file right away.

## Version 1.3.0 Screen Reader reads your screen aloud

A new Screen Reader tool captures any region of the screen and reads its text aloud in the voice you choose.

- **Capture and listen:** Select a region and MacHub recognizes its text with Apple Vision, then reads it aloud. Turn off automatic reading to edit the text first, or select part of the text to read only that part.
- **Follow along:** The word being spoken is highlighted, and you can pause, resume or stop at any time.
- **Voices:** Pick any voice installed on your Mac, searchable by name or language, or leave it on Auto to match the language of the text. Get more voices opens the macOS Spoken Content settings, and new voices show up when you return to MacHub.
- **Speed, pitch and volume:** Click a step from 0.5× to 2× for speed, fine-tune pitch and volume, and preview the voice. Changes apply while it is reading.
- **On your Mac:** Text recognition and speech both run on your Mac. Only your voice settings are saved, in local preferences.

## Version 1.2.0 Git Setup syncs existing folders

The Git Clone tool is now Git Setup and can set up remotes for a folder you already have, without cloning.

- **Sync existing folder:** A new mode points an existing folder at the repository's remotes without cloning. It runs git init only when the folder is not a repository yet, then adds or updates origin (and the optional web and upstream remotes). It never fetches or pulls, so your files stay untouched.
- **Renamed:** Git Clone is now Git Setup, since it both clones and wires up remotes.

## Version 1.1.0 About page and optional usage statistics

This release adds an About page and, only if you choose it, anonymous usage statistics.

- **About:** A new page right under Settings with the version, the changelog, the author on X, the support page and a Buy me a coffee button. Version and Changelog moved here from Settings.
- **Usage statistics (optional):** MacHub asks once whether to share anonymous usage statistics. Nothing is sent unless you choose Share, and you can change it anytime in Settings › Privacy. See the [Privacy Policy](https://machub.space/privacy/#usage-stats).

## Version 1.0.0 Initial release

The first public release includes 14 tools in four groups, light and dark themes and a collapsible sidebar.

- **Path Checker:** Paste or drop a path and instantly see whether it is a file, a folder or missing. Reveal it in Finder, copy it, and revisit your last 50 checks.
- **File Utilities:** Bookmark the files you edit often, like ~/.zshrc or /etc/hosts, and open them in any app or run a saved shell command on them.
- **Dir Utilities:** Tag and filter your workspace folders, then open them in Finder, VS Code, Cursor, Android Studio, Xcode, IntelliJ, iTerm and more.
- **Payload Decoder:** Auto-detects and unwraps layered payloads (JWT, JSON, URL encoding, hex, Gzip, Base64) up to eight layers deep, shown as a JSON tree.
- **Data Format:** Pretty-print or minify JSON, XML, HTML, YAML, CSV, query strings, SQL and CSS, with find and a tree view.
- **Text Diff:** Side-by-side diff with line and character-level highlights, next/previous navigation and search.
- **Base64 Image:** Decode one or many base64 strings or data URIs into images you can preview, repair, copy or save in bulk.
- **Device Logs:** Live adb logcat, flutter logs and iOS syslog (devices and simulators) with level, package and text filters.
- **Package Analyzer:** Inspect any APK, AAB or IPA: versions, SDKs, permissions, signing, native libraries, provisioning and a size breakdown.
- **Project Analyzer:** Scan a folder for languages, lines of code, largest files and detected stacks, with a git change summary.
- **AAB to APK:** Convert an Android App Bundle into an installable universal APK with bundletool, then install it on a connected device.
- **Screenshot OCR:** Capture any region and read its text with Apple Vision, on your Mac. Optionally translate it into 15 languages.
- **Custom Commands:** Save the shell commands you keep retyping and run them in the background or in Terminal.
- **Git Clone:** Clone through the right SSH account alias and add web and upstream remotes in one go.

---

*Markdown version of [https://machub.space/changelog/](https://machub.space/changelog/) for AI/LLM consumption.*
