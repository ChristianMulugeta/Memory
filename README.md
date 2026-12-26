# Memory

A two-player card matching game built with **TypeScript, SCSS and Vite**. Players share one device, choose a theme and take turns finding pairs.

[Live demo](https://christianmulugeta.github.io/Memory/)

## Screenshots

![Four matched pairs on a 4 × 4 food board with blue leading 4–0](docs/screenshots/food.webp)

## Play a round

- Preview a theme and choose **Code Vibes**, **Gaming**, **DA Projects** or **Food**.
- Pick a 4 × 4, 4 × 6 or 6 × 6 board and choose the starting player.
- Turn over two cards. While the pair is being compared, further selections are locked to prevent an extra card from changing the result.
- Follow the scores and turn indicator. The final screen shows the winner or a draw. Leaving a round early requires confirmation.

The interface supports keyboard input, visible focus indicators, responsive layouts and reduced motion preferences. Fonts are served locally.

## Run locally

Use a current version of Node.js. From the project root, run:

```sh
npm install
npm run dev
```

Open the URL printed by Vite. Vite processes TypeScript and SCSS, so opening the source HTML directly skips a required step.

## Tests and deployment

```sh
npm test
npm run build
```

The [logic tests](tests/) use the Node.js test runner and include a regression test for delayed card comparisons.

Deploy the **contents** of `dist/` with `index.html`, `favicon.svg` and `assets/` at the same level. Relative paths allow deployment under a subdirectory.

## Project structure

- [src/](src/) — TypeScript types, game data and logic
- [scss/](scss/) — styles, bundled fonts and result effects
- [public/assets/cards/](public/assets/cards/) — 18 card designs per theme
- [design/](design/) — supplied design references
