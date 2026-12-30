# Spill

A relaxed puzzle game. Swipe each can to pour its paint, and fill the whole board. 48 packs, 4,800 levels.

It is a plain web page with no build step and no server. Progress is saved on the player's own device.

## Put it online with GitHub Pages

1. Make a new repo and upload everything in this folder, keeping `fonts` and `icons` as folders.
2. In the repo, open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two the game is at https://matthale365.github.io/Spill/.

## Keep the repo private

GitHub Pages needs a public repo on a free account, or a paid plan for a private one. Cloudflare Pages is free and can publish from a private repo: in its dashboard choose **Create application**, **Pages**, **Connect to Git**, pick the repo, leave the build command empty and set the output folder to `/`.

## Add it to a phone

- **iPhone or iPad:** open the link, tap **Share**, then **Add to Home Screen**.
- **Android:** open the link in Chrome and tap **Install** on the start screen, or use the browser menu.

## Updating

Replace the changed files and push. Players get the new version the second time they open the game after that.

## Files

- `index.html`: the whole game, levels included
- `music.mp3`: the soundtrack, cut to loop without a gap
- `sw.js`: offline play
- `manifest.webmanifest`, `icons/`: name and icon on the Home Screen
- `fonts/`: Nunito, under the SIL Open Font License

## Creations

Players can build their own levels under **Made by you** at the bottom of the pack list. A shared link holds the whole level after the `#`, so there is no server. Level names go through a basic filter whose words are based on the [List of Dirty, Naughty, Obscene, and Otherwise Bad Words](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words) (CC BY 4.0).
