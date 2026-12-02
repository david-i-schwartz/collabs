# collabs
Small browser games built from ideas pitched by invited collaborators.

Site: https://david-i-schwartz.github.io/collabs/

## Games



## How it works

- People Dave Schwartz invites pitch a game idea. Approved ideas are built as single-file HTML games that follow `HOUSE-RULES.md`.
- `src/` holds the published copy of each game, one HTML file each. `site.json` lists them.
- `node tools/cli.js site site.json .` builds a folder for each game and the front page. To add, update or remove a game, follow `AGENTS.md`.

## License

The build tools in `tools/` are licensed under the GNU General Public License v3.0 (see `LICENSE`). Terms for the games themselves, which grow out of collaborators' ideas, are still being worked out; until they're settled, ask before reusing a game.
