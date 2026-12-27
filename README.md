<p align="center"><img src="img/banner-en.png" alt="torbyn-releases. Nothing to download yet. The Windows app will be published here." width="860"></p>

# Torbyn downloads

**English** · [Español](README.es.md) · [torbyn.com](https://torbyn.com) · [All of Torbyn](https://github.com/Torbyn)

**Follow Torbyn:** [Instagram](https://www.instagram.com/torbynai/) · [X](https://x.com/TorbynAi) · [YouTube](https://www.youtube.com/@TorbynAi) · [LinkedIn](https://www.linkedin.com/company/torbyn)

The installers of **Torbyn Control**, the Windows desktop app, will be published here. **There is nothing to download yet**: the app is in private testing and there is no date.

## What you can use today

| Part | What it is |
|---|---|
| [Open core](https://github.com/Torbyn/torbyn-core) | A command-line version, for Windows and Claude Code. Early version |
| [Receipt verifier](https://github.com/Torbyn/torbyn-core/tree/main/verifier) | Checks a signed receipt. Works offline |

You can ask for early access at [torbyn.com](https://torbyn.com).

## How to check a download

Every release will list the SHA-256 of each file. In PowerShell:

```powershell
Get-FileHash .\the-file-you-downloaded.exe
```

If the result is different, do not open the file. The first installers will not have a Windows code-signing certificate, so Windows will say that the publisher is unknown. The release notes will say so too.

## Help and security

Report security problems [in private](https://github.com/Torbyn/torbyn-core/security/advisories/new), not in a public issue. For help, write to <support@torbyn.com>.
