# Working on Collabs

Instructions for any AI assistant (Claude, ChatGPT, Gemini, Qwen, Copilot or another) and for people. Follow them when adding, updating or removing a game.

This repository is the public site **Collabs**: https://david-i-schwartz.github.io/collabs/
It holds small games built from ideas that people Dave Schwartz invites have pitched to him. Each game is one HTML file that runs in a phone or computer browser. GitHub Pages serves the `main` branch as it is.

It works like the Web & Mobile Apps site (https://github.com/david-i-schwartz/web-mobile-apps), with the same build tool and the same house rules. Its `AGENTS.md` has more detail on building and checking.

## Before a game goes here

A game goes on this site only when all of these are true:

1. Dave approved the pitch.
2. The person who pitched it has tried the draft and said yes.
3. Dave and that person agreed it can be public, and how they want to be credited. The terms for collaborators' ideas are still being worked out, so ask every time.

Until then, a draft stays off this repository. The repository is public, so anything committed here can be found, even if the front page doesn't link to it.

## Layout

- `src/` holds the published copy of each game: one HTML file per game.
- `site.json` lists the games: which file, which folder, and the name and colour for games that don't carry a spec.
- `tools/` is the build tool, from Manifest's kit (1.28.3). It needs Node 18 or later and nothing to install. Keep it in step with the copy in web-mobile-apps, except `tools/tests/house-rules.json`, which is this site's own.
- The game folders, `install/`, `index.html` (the front page), `manifest.webmanifest`, the icons, and `README.md` are **built**. Never edit them by hand: every build rewrites them.
- `HOUSE-RULES.md` lists the rules every game follows. Read it. It's a copy of the file in web-mobile-apps and RIT Drive `Claude Apps`; change it there and copy it here, never only here. Rules 1 to 18 apply to every game on this site. Read rules 16 and 17 as meaning this site and this repository. A Networked games section applies only to a game that goes online. A section for games built from other people's ideas is still to be agreed; until it is, "Before a game goes here" below is the rule.

## Add a game

1. Check the game against `HOUSE-RULES.md`. Open it in a browser and check the console shows no errors.
2. Choose a folder name: lowercase letters, digits and hyphens.
3. Save the file as `src/<folder>.html`. The build puts one bar at the top of every page, with the way back and Share, so never put that bar in the game's own file.
4. If it's the first game, take "The first games are on the way." out of `tagline` in `site.json`.
5. Add it to `site.json`, inside `"apps"`, with `"section": "Games"`:
   ```json
   {"file": "src/<folder>.html", "folder": "<folder>", "code": "ABC", "name": "Game Name",
    "tagline": "One plain sentence about the game.", "accent": "#B5542D", "section": "Games"}
   ```
   Then raise `version` and `date`, and rewrite `changes`, under `"app"` in `site.json`.
6. Build, from the repository's top folder: `node tools/cli.js site site.json .`
7. Check it at a phone size (390 px wide) and a desktop size, in light and dark mode, with no console errors. If Playwright is available, run `python3 tools/tests/house_rules.py . <folder>`. `tools/tests/phones.py` needs TIG on the site, so run it on a copy of this repository in another folder, with `src/tig.html` from web-mobile-apps added to that copy's `src/` and `site.json` and the copy rebuilt. Never commit TIG here.
8. Run `git status`. It should list only the files you meant to change. Commit and push to `main`.
9. Tell Dave the new address.

## Update or remove a game

To update, replace `src/<folder>.html`, then build, check, commit and push. To remove, delete its entry in `site.json`, its `src/` file and its built folder, then build, check, commit and push. Remove a game whenever the person who pitched it asks.

## Don't

- Don't commit pitches, notes, plans, emails, invite codes or anything private. This repository is public.
- Don't name anyone who pitched an idea except as their game's credits say, in the way they asked.
- Don't publish anything Dave marks private, confidential or under a non-disclosure agreement, and don't mention it here.
- Don't add libraries, trackers, analytics or anything that loads from another site.
- Don't edit built files. Change `src/` or `site.json`, then build.
