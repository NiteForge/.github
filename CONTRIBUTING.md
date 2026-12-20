# Contributing to NiteForge

Thank you for your interest in contributing to **NiteForge**! I maintain this ecosystem as a solo developer, and clear bug reports, translations, and pull requests are always appreciated.

## Reporting Bugs
- Before opening a new issue, please search existing issues to avoid duplicates.
- Use the **Bug Report** template and include your Playnite version, plugin version, theme, and relevant entries from `%APPDATA%\Playnite\extensions.log`.

## Requesting Features
- Use the **Feature Request** template and clearly explain the use case and expected behavior.

## Submitting Pull Requests
1. Fork the repository and create a dedicated branch from the default branch (e.g. `fix/short-description` or `feat/short-description`).
2. Keep changes focused and clean:
   - Target `.NET Framework 4.6.2` and `PlayniteSDK 6.18.0` (Playnite 10 is 32-bit x86 and ships `Newtonsoft.Json 10.0.3`).
   - Do not include `Playnite.SDK.dll` or debug `.pdb` files in packaged `.pext` releases.
   - Follow safe coding practices (validate external URIs/paths, avoid blocking the WPF UI thread, add null guards).
3. Test your changes directly in Playnite before opening a PR.
4. Fill out the Pull Request template with a clear summary of what changed and how you verified it.

## Code of Conduct
Please be respectful and constructive in all interactions. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
