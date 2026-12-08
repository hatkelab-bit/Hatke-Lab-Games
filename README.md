# HatkeLab Arcade

A lightweight static HTML5 game portal. It starts with Pixel Dash and is designed to grow as you add games.

## Run locally
Open `index.html` in a browser. The game pages are standalone HTML files, so no build tools or server are required for basic local use.

## Add another game
1. Create a folder inside `games/`, for example `games/space-rush/`.
2. Put that game's playable HTML file in the folder as `index.html`.
3. Open `games.js`.
4. Add another object inside the `HATKELAB_GAMES` array:

```js
{
  id: "space-rush",
  title: "Space Rush",
  description: "Pilot your ship through an asteroid field.",
  category: "arcade",
  emoji: "🚀",
  background: "linear-gradient(135deg,#38245d,#14233e)",
  url: "games/space-rush/index.html"
}
```

Use `runner`, `arcade`, or `puzzle` as the category to match the homepage filters. The card appears automatically after you save `games.js`.

## Publish online
Upload the complete `hatkelab_arcade` folder to any static web host, keeping the folder structure intact. For example, GitHub Pages, Netlify, or Cloudflare Pages can host this project.

## Project structure

```text
hatkelab_arcade/
├── index.html
├── games.js
├── README.md
└── games/
    └── pixel-dash/
        └── index.html
```
