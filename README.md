# OpenEmu-AltUI — Experimental UI Exploration

> **This is not a release. This is not stable. This is not intended for public use.**
>
> This repository is a personal sandbox where I'm exploring an alternative UI direction for [OpenEmu-Silicon](https://github.com/nickybmon/OpenEmu-Silicon). The code here is experimental and may be broken, incomplete, or abandoned at any time. If you're looking for a working build, go to the main project.

---

## What this is

OpenEmu-Silicon is my community-maintained fork of OpenEmu that runs natively on Apple Silicon. It works, it's stable, and it has a growing set of features — but the UI is fundamentally the same one OpenEmu shipped years ago.

This repo is where I'm figuring out what a more modern take on that UI could look like. No commitments on whether any of this ships. It may be integrated into the main project someday, or it may stay here as a reference, or it may go nowhere. All of those outcomes are fine.

---

## What's being explored

- **SwiftUI library shell** — a ground-up rewrite of the game library in SwiftUI, replacing the legacy AppKit-based view
- **Gallery views** — grid and collection layouts with a focus on cover art as the primary navigation surface
- **Hero art pin** — a large, pinned hero image for the selected game at the top of the library
- **Curated home screen** — a "home" view with editorial-style art pulled from [SteamGridDB](https://www.steamgriddb.com/)

---

## Screenshots

**Home screen** — curated hero art, recently played row, and quick-resume save states

![Home screen](docs/screenshots/home.png)

**Game detail** — full-bleed hero art with cover, play time, achievements progress, and in-game screenshots

![Game detail](docs/screenshots/game-detail.png)

---

## Main project

Everything stable lives at **[nickybmon/OpenEmu-Silicon](https://github.com/nickybmon/OpenEmu-Silicon)**. That's where releases are cut, issues are tracked, and contributions are welcome.

---

## License

Same as the main project: BSD 2-Clause for the OpenEmu app and SDK. Individual emulation cores carry their own licenses. See the main repo for full details.
