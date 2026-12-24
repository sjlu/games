# Games

Little games for little kids, at https://games.stevenlu.com

The home page is a grid where you pick a game. Each game is a plain folder in `public/`.
To add one, make `public/<name>/index.html` with a square `icon.svg`, then copy a tile in
`public/index.html` and change its folder, colour and name.

Try it on your computer:

    python3 -m http.server 8000 --directory public

Cloudflare Pages publishes `public/` whenever `main` is pushed. There is no build step.
