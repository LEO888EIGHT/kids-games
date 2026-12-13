# kids-games

Educational games for kids under 10, built to play in a tablet browser.

| Game | Play | Source |
|---|---|---|
| Sparkle Closet (dress-up with read-along, counting and pattern missions, a paint studio, a sticker book and photo voice notes; a grown-up can add AI photos on the setup screen) | https://leo888eight.github.io/kids-games/sparkle-closet-photo/ | `sparkle-closet-photo/index.html` |
| Brick Bay (3D brick-building workshop) | https://leo888eight.github.io/kids-games/brick-bay/ | `brick-bay/index.html` |
| Royal Chuckles Chess (3D chess with the Rookery Royals: photo-real pieces, Olive the Owl coach, 8 piece lessons, a gentle computer player and two-player mode) | https://leo888eight.github.io/kids-games/chess/ | `chess/` |

Each game is one self-contained HTML file, except Royal Chuckles Chess, which keeps its 3D model, art, fonts and three.js beside `chess/index.html` and works offline after the first visit. After changing CSS classes in `chess/index.html`, rebuild `chess/app.css` with `npx tailwindcss@3 -c chess/tailwind.config.js -o chess/app.css --minify`, and bump `VERSION` in `chess/sw.js`. The home page at https://leo888eight.github.io/kids-games/ links to every game.

The old `sparkle-closet/` address now forwards to the merged game in `sparkle-closet-photo/`.
