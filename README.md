# lostin-play

Web builds of Lostin.games demos, served by GitHub Pages at https://play.lostin.games.
Each game is one folder (e.g. `wellspring/`), exported from Godot with thread support off,
and embedded on its page at lostin.games. Replace a folder's files to update that demo.

## Updating a demo so players get it straight away
GitHub Pages and browsers cache files for about 10 minutes, and every build uses the same file names.
So each upload gets a version tag:
1. In `wellspring/index.html`, the `GODOT_CONFIG` line has `"mainPack":"index.pck?v=<tag>"`
   (add it right after `"executable":"index",` if a fresh export doesn't have it) and a matching
   `"index.pck?v=<tag>"` entry in `fileSizes`.
2. On the site, `data/games.json` → `play.url` ends with the same `?v=<tag>`.
Change the tag (e.g. `0.3-20261101`) in both places with every new build.
