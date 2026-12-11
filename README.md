# Word Game V2

A Scrabble-like word game you play in the browser against an AI opponent.

**Live demo:** https://nevehallon.github.io/word-game-V2

## Features

- **AI opponent.** The computer builds its moves from a word trie and a reverse (suffix) trie, then picks a play by score.
- **Adjustable difficulty.** A settings slider caps how many points the AI may score per move. At the top of the range the cap is removed.
- **Move validation.** Every word your play forms is checked against the dictionary before it is accepted.
- **Full turn options.** Play a word, pass, swap tiles, recall tiles to the rack, or shuffle your rack. Blank tiles are supported.
- **Drag and drop.** Move tiles between the rack and the board (Angular CDK, with touch gestures via Hammer.js).
- **Play history with definitions.** A history table lists each move and its score. Click a word to see its definitions and, when available, hear its pronunciation.
- **Tile bag view.** Shows how many of each letter are left in the bag.
- **Guided tour.** An optional walkthrough of the controls (driver.js) that you can turn off in settings.
- **Board zoom and dark/light theme.**
- **Local caching.** The dictionary tries are saved in the browser with localForage, so later visits load faster.

## Tech stack

**Client (this repo):** Angular 16, Angular Material and CDK, TypeScript, RxJS, Nx, anime.js, Hammer.js, driver.js, localForage, lodash-es. Deployed to GitHub Pages with `angular-cli-ghpages`.

**Server:** [nevehallon/word-game-server](https://github.com/nevehallon/word-game-server), built with Express and TypeScript (helmet, compression, cors, cheerio, trie-prefix-tree). It runs at https://word-game-js-server.onrender.com.

## Architecture

```
Angular client (GitHub Pages)  <-- HTTP/JSON -->  Express server (Render)
```

The server owns the word list and exposes these endpoints:

| Endpoint | Purpose |
| --- | --- |
| `GET /wordTrieStr` | Serialized word trie and reverse trie. The client caches them and uses them locally to validate moves and to generate AI moves. |
| `GET /wordFinder?letters=&numBlanks=` | Words that can be formed from a rack, including blanks. The AI uses this on its opening move. |
| `GET /defineWords?words=` | Definitions and pronunciation audio for words that have been played. |

When the client starts, it calls `/wordFinder` to check that the server is reachable. Then it loads the tries and starts the game.

## Lineage

1. [scrabble-game](https://github.com/nevehallon/scrabble-game) (2020): the first version, built with vanilla JavaScript and jQuery plus a Node server.
2. **word-game-V2** (2021): this repo. A rewrite in Angular that has since been converted to TypeScript and updated to Angular 16 / Nx.
3. v3: in private development.

## Local development

This project uses [Bun](https://bun.sh) (`bun.lockb`). In development the client expects the server at `http://localhost:42069` (`src/environments/environment.ts`).

```bash
# Client
git clone https://github.com/nevehallon/word-game-V2.git
cd word-game-V2
bun install
bun run start        # nx serve

# Server (in a sibling directory)
git clone https://github.com/nevehallon/word-game-server.git
cd word-game-server
bun install
PORT=42069 bun run dev
```

If both repos are cloned side by side, `bun run dev:c` starts the client and the server together. Make sure the server gets `PORT=42069`, because its default port is 80.

Other scripts:

| Command | Description |
| --- | --- |
| `bun run build` | Production build (`nx build`) |
| `bun run test` | Unit tests (`nx test`, Karma/Jasmine) |
| `bun run lint` | Lint (`nx lint`) |
| `bun run e2e` | End-to-end tests (`nx e2e`) |
| `bun run deploy` | Deploy to GitHub Pages (`nx deploy --base-href=word-game-V2`) |

## License

[MIT](LICENSE) © 2021 Neveh Allon

---

SCRABBLE® is a registered trademark. All intellectual property rights in and to the game are owned in the U.S.A and Canada by Hasbro Inc., and throughout the rest of the world by J.W. Spear & Sons Limited of Maidenhead, Berkshire, England, a subsidiary of Mattel Inc. This project is not associated with any of the owners.
