<h1 align="center">EVE Offline Emulator: Downloads</h1>

<p align="center"><b>Public download links for EVE Offline Emulator releases.</b></p>

<h2 align="center"><b>Join the community: <a href="https://discord.gg/3bEnCw5dDv">discord.gg/3bEnCw5dDv</a></b></h2>

---

## What is EVE Offline Emulator?

EVE Offline Emulator is a **local, single-player EVE Online server emulator**.
You run the server on your own computer and connect to it with the EVE client,
with no connection to the official game.

It picks up from **EveJS 261223.2** and continues it as a new project:

- **Multithreaded Performance edition**: the server is built to spread its work
  across your CPU cores, so large and busy universes stay responsive.
- **Playerbots built in**: the universe is filled with characters who play on
  their own. They live in their own corporations, mine, build, trade, run
  planetary colonies, patrol, fight wars, claim space and talk in Local, and
  they join your corporation or fleet when you ask. Their chat can be driven by
  a language model of your choice (Ollama, NVIDIA NIM, OpenRouter, an
  OpenAI-compatible API or the Claude API).
- **Windows and Linux**: Docker or native on Windows; native on Linux, with the
  EVE client running under Proton.
- **Localhost only**: the server and the client run on the same computer. It is
  not meant for public or shared hosting.

## What is in this repository?

Only download links. Release packages are large, so they are hosted on
[Pixeldrain](https://pixeldrain.com) and other file hosts, and this repository
keeps the list of links in one place.

**👉 [See all download links in LINKS.md](LINKS.md)**

## How to download

1. Open [LINKS.md](LINKS.md) and pick the newest release.
2. Download it from any of the listed mirrors. They contain the same files.
3. Check the SHA-256 checksum listed next to the release before you extract it:
   - Windows (PowerShell): `Get-FileHash .\file.zip -Algorithm SHA256`
   - Linux: `sha256sum file.zip`
4. Follow the setup guide included in the package.

If a link is dead or a checksum does not match, report it on the
[Discord](https://discord.gg/3bEnCw5dDv) and do not use that file.

## What we do not share

We do not host or link the EVE Online client, game files, or any other content
owned by CCP Games. You need your own copy of the EVE client. Links to such
content will not be added here.

## Help and community

- **Discord**: [discord.gg/3bEnCw5dDv](https://discord.gg/3bEnCw5dDv) for
  news, help, bug reports and new releases.

## Disclaimer

EVE Offline Emulator is a fan project for learning and offline play. It is not
affiliated with, endorsed by, or connected to CCP Games. EVE Online and all
related names and marks are trademarks of CCP ehf. The server software is free
software under the GNU Affero General Public License v3.0.
