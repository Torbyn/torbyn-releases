# Torbyn downloads

**English** · [Español](README.es.md)

This is where the installers of **Torbyn Control**, the Windows desktop app, will be published. If a file is not on the [Releases page](https://github.com/Torbyn/torbyn-releases/releases) of this repository, it is not an official download.

## Is the app available?

**Not yet.** It is in private testing. Before the first public download we need to publish terms and a privacy policy that match what the app does. There is no date yet.

Meanwhile, two things are available and open:

- [The open core](https://github.com/Torbyn/torbyn-core), a command-line version for Windows and Claude Code.
- [The receipt verifier](https://github.com/Torbyn/torbyn-core/tree/main/verifier).

You can ask for early access at [torbyn.com](https://torbyn.com).

## How to check a download

Every release will list the SHA-256 of each file. In PowerShell:

```powershell
Get-FileHash .\the-file-you-downloaded.exe
```

If the result is different, do not open the file. The first installers will not have a Windows code-signing certificate, so Windows will say that the publisher is unknown. The release notes will say so too.

## Security

Report problems [in private](https://github.com/Torbyn/torbyn-core/security/advisories/new). Do not open a public issue.
