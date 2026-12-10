# Beyond Prompts — Free Resource Packs

Official free resource packs from the **[Beyond Prompts](https://www.youtube.com/@BeyondPromptsStudio)** YouTube channel: real AI experiments, Claude Code tutorials, motion graphics and practical AI automation.

Each pack contains the prompts, source code, configuration files and guides used in a video. You can reproduce the experiment yourself, learn from it and adapt it.

## Resource packs

| Video | Resource pack | Download |
|---|---|---|
| [How to Edit Videos With Claude Code](https://youtu.be/oHmQfvwXEaw) | Claude Code Video Editing Kit | [Release v02.1.0](https://github.com/BeyondPromptsStudio/beyond-prompts-resource-packs/releases/tag/v02.1.0) |
| [Claude Code + Remotion Tutorial: Create AI Videos From Scratch](https://youtu.be/CyP0LPoQr4A) | Remotion Beginner Tutorial 01 (Halcyra Drift S) | [Release v03.1.0](https://github.com/BeyondPromptsStudio/beyond-prompts-resource-packs/releases/tag/v03.1.0) |
| Building AI Motion Graphics: Claude Code + Remotion Breakdown | AI Motion Graphics Resource Pack (ORIVANE) | [Release v04.1.0](https://github.com/BeyondPromptsStudio/beyond-prompts-resource-packs/releases/tag/v04.1.0) |

Every release page shows the SHA-256 checksum of its ZIP.

## How to download and use a pack

1. Open the release for your video from the table above, or from **[Releases](https://github.com/BeyondPromptsStudio/beyond-prompts-resource-packs/releases)**.
2. Under **Assets**, click the `.zip` file. You do **not** need a GitHub account.
3. *(Optional)* Check that the file is intact. Then compare the result with the SHA-256 shown on the release page.
   - Windows PowerShell: `Get-FileHash .\<file>.zip -Algorithm SHA256`
   - macOS or Linux: `shasum -a 256 <file>.zip`
4. Extract the ZIP. On Windows, use a short folder such as `C:\BP\`, because some Node.js projects exceed Windows path limits in deep folders.
5. Open the pack's `README.md` and follow its setup guide. Each pack lists its own requirements, such as Node.js, Claude Code or FFmpeg.

> The ZIP files are attached to releases. They are not stored in the repository's code, so the **Code → Download ZIP** button gives you this index, not the packs.

## Licensing

Every pack has its own licence. Read the `LICENSE` and `THIRD-PARTY-NOTICES.md` (or `LICENSES/`) files inside the ZIP before you reuse anything.

| Pack | Beyond Prompts' own material | Third-party components |
|---|---|---|
| v02.1.0 Video Editing Kit | MIT, `Copyright (c) 2026 Beyond Prompts` | None bundled. Tools you install yourself, such as FFmpeg, Playwright, whisper.cpp and OBS, keep their own licences. |
| v03.1.0 Remotion Tutorial 01 | MIT, `Copyright (c) 2026 Beyond Prompts` | Remotion is **not** MIT. It uses the Remotion License, and files from Remotion's project scaffold are excluded from our licence. React, the fonts and the other dependencies keep their own licences. |
| v04.1.0 AI Motion Graphics | MIT, `Copyright (c) 2026 Beyond Prompts` | Remotion is **not** MIT (Remotion License). Bundled licence texts: React (MIT), TypeScript (Apache-2.0), Manrope and JetBrains Mono (SIL OFL 1.1). |

**About Remotion.** Remotion is source-available software, not open-source software. It is free for individuals, for-profit organisations of up to 3 people and qualifying non-profits. Larger companies need a Company License. See <https://www.remotion.dev/docs/license>.

The MIT licence covers only Beyond Prompts' original code and documentation. It never covers third-party software, fonts, trademarks or services. Brand names used in the experiments, such as ORIVANE and Halcyra, are fictional.

## Reporting a problem

- Open an **[issue](https://github.com/BeyondPromptsStudio/beyond-prompts-resource-packs/issues)** and include:
  - the release version, for example `v04.1.0`;
  - your operating system;
  - your Node.js version (`node -v`);
  - the command you ran;
  - the full error message.
- **Do not** post API keys, tokens, passwords or personal information in an issue.
- Check the troubleshooting guide inside the pack first; most setup problems are covered there.

## Disclaimer

These packs document **real AI experiments**. AI-generated code and output can contain mistakes, and the results depend on model versions, tool versions and your setup. Each pack was tested in the configuration it describes, and its limitations are listed. Review generated code before using it in your own projects. Check current licence terms and pricing before any commercial use. All packs are provided "as is", without warranty.

"Claude" and "Claude Code" are trademarks of Anthropic. "Remotion" is a trademark of its owners. Beyond Prompts is an independent channel and is not affiliated with or endorsed by them.

---

**Beyond Prompts** · [YouTube @BeyondPromptsStudio](https://www.youtube.com/@BeyondPromptsStudio)
