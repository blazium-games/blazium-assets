<p align="center">
  <img src=".github/banner.png" width="100%" alt="Blazium assets: logos, the Blazia mascot, store art and marketing videos">
</p>

# blazium-assets

The artwork, store art and videos behind [Blazium](https://blazium.app): logos, the Blazia mascot, Steam and itch.io graphics, Discord emoji, game jam banners, sample games and every marketing video recorded so far.

If you are writing about Blazium or making something for the community, take what you need from here. Use the logo as it is: don't recolor, stretch or redraw it.

## What's in each folder

| Folder | What it holds |
|---|---|
| [Blazium Engine - Brand Kit](Blazium%20Engine%20-%20Brand%20Kit) | The flame logo on its own (PNG, SVG and a 3D version), the logo with the wordmark in horizontal and vertical layouts, light and dark variants, and avatars. Start here. |
| [Mascots/Blazia](Mascots/Blazia) | Blazia, the Blazium mascot: final art, a transparent version, her color palette, character sheets, showcase art and early drafts. |
| [Marketing/Videos](Marketing/Videos) | Every marketing video, named and catalogued: Hub and tool tours, and one test walkthrough per engine module. See [its README](Marketing/Videos/README.md) and `catalog.json`. |
| [Blazium_Loop.mp4](Blazium_Loop.mp4) | The looping logo animation. |
| [Digital-Stores](Digital-Stores) | Steam capsules, library art and screenshots, and the itch.io cover, logo and social image, at the sizes each store asks for. |
| [Discord](Discord) | Server icon, cover photo, static and animated emoji, and the community bot's art. |
| [GameJam](GameJam) | Game jam logos and banners, including the help and judges headers. |
| [Website](Website) | Source files for blazium.app graphics: buttons, feature art, homepage pattern and the blog image template. |
| [DocsAssets](DocsAssets) | The logo used on docs.blazium.app. |
| [GitHub](GitHub), [IndieDB](IndieDB) | Profile and banner art for those sites. |
| [Drag-n-Drop Assets](Drag-n-Drop%20Assets) | Ready-made images with their sizes in the file name, for quick use in posts. |
| [Commit-It](Commit-It) | "Commit It", the Blazium theme song: audio, B-side, video and album art. |
| [Games](Games) | Small sample games (hangman, quiz, tic-tac-toe) made with Blazium. |

## Colors

| Swatch | Hex | Use |
|---|---|---|
| ![](.github/swatch-ff80ff.png) | `#ff80ff` | Pink, the top of the flame gradient |
| ![](.github/swatch-af40df.png) | `#af40df` | Gradient middle |
| ![](.github/swatch-6000bf.png) | `#6000bf` | Purple, the bottom of the flame gradient |
| ![](.github/swatch-220f25.png) | `#220f25` | Purple background |
| ![](.github/swatch-404040.png) | `#404040` | Dark gray |

## Fonts

- Roboto Bold for `Blazium`, with -4.0 character spacing.
- Poppins Regular for `Game Engine`.

## Marketing videos

`Marketing/Videos` keeps every recording in one place so it can be reused. As of 2026-12-19 it has:

- the full Blazium Hub tour and five short clips cut from it,
- tours of the CLI, the toolchain (including a Nintendo 64 build in an emulator), the crash reporter, the Blazium Games launcher, and the AI skills and subagents,
- a walkthrough for each of the engine's first-party modules: a title card, the module's test project, the real test run on the released Blazium 0.9.83 editor, and a result card. Each comes with a title card PNG and a results PNG.

[`Marketing/Videos/README.md`](Marketing/Videos/README.md) lists each video with its length, what it shows, how it was made, the test result, where it is used, and whether it is ready to publish. Clips marked `needs-fix` show failing tests and should not go in marketing until the module is fixed and the clip re-recorded.

## SVG images

Run SVGs through svgo before using them, to keep files small:

```bash
npm install -g svgo
svgo --config ./svg.config.mjs -rf path/to/directory_with_svgs -o path/to/output_directory
```

`svg.config.mjs` is in the root of this repository.
