# artofwind.com, the website of the sailing game Art of Wind

- Only the website lives here. The game has its own private repository, in the folder `sailing-game` next to this one. Its `AGENTS.md` points back here.
- Everything in this folder becomes public, its history too: no private data, no postal address, no email address but artofwindgame@gmail.com, no code or notes of the game.
- Plain HTML and CSS, no build step, no script but the few lines that choose the language. GitHub Pages serves `main` at artofwind.com, a minute after every push. The file `CNAME` holds the domain: never delete it.
- The domain is at Porkbun: four A records to GitHub (185.199.108.153 to 185.199.111.153) and `www` as CNAME to `doruktaneli.github.io`. The MX and TXT records there are for email forwarding.
- Builds of the game never go into git. They go into this repository's GitHub Releases, always under the same file names, so `releases/latest/download/<file>` keeps working.
- Ask before anything goes online: creating the public repository, pushing, releases, domain settings.
- Pictures come from the game itself, compressed for the web, without readable real names or logos.

## Two languages

- `index.html` is English, `tr/index.html` Turkish, the same page with the same pictures. **Every change goes into both.** The game has the same two languages; a third one starts there.
- Whoever's browser prefers Turkish to English is sent from `/` to `/tr/` by the script at the top of `index.html`. The link at the top right changes the language, and that choice is kept (`localStorage`, `lang`) and wins. `/tr/` never sends anybody away, so its links can be shared. Never by country.
- Turkish as in the game: "sen", "rüzgâr", its words for boats and sailing (`game/src/ui/texts.gd` there). Names of buttons and settings exactly as the Turkish Windows, macOS and Android show them, looked up, not translated: those of macOS stand in the `.loctable` files of the system.
- The data credits stay in English in both, in the words of the licences.

## In step with the game

The page repeats facts of the game. Whoever changes one of them, here or there, changes the other side in the same go:

- **File names** of the downloads: `ArtOfWind-Windows.zip`, `ArtOfWind-macOS.zip`, `ArtOfWind.apk`. **Sizes** on the buttons, in millions of bytes, rounded to ten.
- **What a computer or phone needs**, the devices it was tried on, the steps to install it, how long the first start takes.
- **Name, description, contact address**, and the credits, in the exact words of the game's `CREDITS.md`.
- **Pictures:** the game's repository takes them and makes `img/` (`tools/site/shoot.sh`, then `web.py`). When boats, sea or town look different, take them again. Never change `img/` by hand.
- **Logo:** `favicon.ico`, `icon.png` and `apple-touch-icon.png` are the icon of the game, made by `tools/icon/icon.py site` there. Never change one alone.
- **Releases:** every release here holds all three files, also those that are not new, because `releases/latest` only looks into the newest one. See below.

## A new version of the game

The user decides about every one. Building and testing is described in the game's repository, `tools/notes/release.md`; from there come three finished files. Then here:

1. Bring `index.html` and `tr/index.html` up to date with the list above. Look at it at desktop and phone width.
2. Make the release as a draft, which only the owner can see: `gh release create v0.2 --draft --title "Art of Wind 0.2" --notes "..." ArtOfWind-Windows.zip ArtOfWind-macOS.zip ArtOfWind.apk`. The text says what is new for players and ends with the commit of the game that it was built from.
3. Download the files from the draft on a Windows PC, a Mac and an Android phone, and follow the steps of the page as a stranger would. The GitHub app on a phone calls a draft empty: paste the link of the file (`gh release view v0.2 --json assets`) into a browser that is logged in to GitHub.
4. After the user's OK: `gh release edit v0.2 --draft=false --latest`, push the page, and see that all three links work: `curl -sIL -o /dev/null -w "%{http_code}" https://github.com/DorukTaneli/artofwind-website/releases/latest/download/ArtOfWind.apk`.

**Only one platform has changed:** no new release, or the other two links break. Replace that one file in the newest release, `gh release upload v0.2 ArtOfWind.apk --clobber`, and add its commit to the text. Its link is dead while it uploads.
