# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Decentraland scene called **HODLywood** — a 2x2-parcel virtual world plot (grass floor, bushes, mountains, a pond, spotlights, and a Hollywood-sign billboard). It was created in the Decentraland Builder (drag-and-drop editor) and exported; `builder.json` is the Builder's project manifest and the ETH address of the original owner. It uses the legacy Decentraland SDK 6 (`decentraland-ecs` package), not the current `@dcl/sdk` 7.

## Commands

```bash
npm install          # install decentraland-ecs + decentraland-builder-scripts
npm run build        # compile src/game.ts -> bin/game.js via build-ecs
npm run watch        # same, in watch mode
npm start            # dcl start — local dev server (requires the `dcl` CLI: npm i -g decentraland)
```

There are no tests and no linter. The `Dockerfile` (node:10, `decentraland@next`) runs `npm start -- --ci` on port 8000 and reflects the era this project targets — expect modern Node versions to have trouble with the old toolchain.

## Architecture

- `scene.json` — Decentraland scene manifest: parcels, spawn policy, and the entry point `"main": "bin/game.js"`.
- `src/game.ts` — the only hand-editable scene source. It is Builder-generated code: a flat sequence of `Entity` + `Transform` + `GLTFShape` declarations placing each model, followed by smart-item wiring at the bottom (message bus, channel, `script1.spawn(...)` binding the billboard image URL). SDK globals (`Entity`, `engine`, `Transform`, `GLTFShape`, `Vector3`, `Quaternion`, `MessageBus`, UI classes) are ambient — there are no imports for them.
- `bin/game.js` — the `build-ecs` compilation output of `src/game.ts`. Never edit it directly; regenerate with `npm run build`.
- `models/` — GLB assets referenced by path from `game.ts`.
- **UUID directories** (`c4a799c1-...`, `cc309926-...`) — Builder "smart items", each a self-contained mini-project (own `package.json`, `src/item.ts`, `bin/item.js`, models/sounds):
  - `c4a799c1-9ef8-4787-914e-4f8c15357881` — SignPost/billboard that displays an image from a URL on textured planes.
  - `cc309926-283a-4e0f-b0a4-97659437f3bc` — Lamp (triple spotlight) with on/off GLB models, click sound, and toggle actions.
  Smart items implement the `IScript<Props>` interface (`init`/`spawn`) and are imported into `src/game.ts` by relative path. Asset paths inside them are prefixed with their own UUID directory name, so renaming these directories breaks them.

## Repo quirks

- `game.js` at the repo root is a stray identical copy of `bin/game.js`; the scene loads `bin/game.js` per `scene.json`.
- `HODLywood/` is a partial duplicate of the repo root (just `Dockerfile` + `bin/game.js`), left over from how files were uploaded. The real project is the repo root.
- `start` is not a script — it's a saved snippet of the git commands originally used to create this repo.
- The default branch is `master`, and history consists of GitHub web uploads; there is no `package-lock.json`, root `tsconfig.json`, or `.dclignore`.
