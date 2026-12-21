# @count-bot/api-types

Shared package for the CountBot ecosystem, used by `../countbot-api`, `../countbot` (Discord client), and `../countbot-website-sveltekit`. Despite the name, it holds **runtime game logic** as well as types. Changing `utils/` changes game rules for both the API and the bot.

The ecosystem overview and cross-repo rules live in `../countbot/CLAUDE.md`. Key rules repeated here:
- **Never read, edit, or print `.npmrc` (it contains a token) or any secret.**
- **Ask before** version bumps, publishing, dependency updates, and refactors.

## Layout

- `payloads/`: API object shapes (`APIChannel`, `APIUser`, `APIItem`, `CountResult`, ...) and enums (`CountingMode`, `CountInputForm`, `ItemType`, `ItemRarity`, ...).
- `rest/`: request/response types for REST endpoints (Channel, ChannelGoal, Guild).
- `utils/`: shared logic.
  - `counting.ts`: count parsing and validation, input-form bitmask, mode stepping, primes.
  - `user.ts`: max inventory and item cooldown by premium status.
  - `reward.ts`, `LanguageCode.ts`.
- `v1.ts`: re-exports everything. Consumers mostly import from `@count-bot/api-types/v1`. Subpath exports: `/v1`, `/payloads`, `/rest`, `/utils`.

## Commands

```bash
npm run build    # tsc: emits .js/.d.ts NEXT TO the sources (gitignored)
npm run clean    # remove emitted files
npm test         # vitest (utils/counting.test.ts)
npm run lint
npm run format
```

## Releasing (only when Jaren asks)

1. Make the change. Add or update vitest tests for anything in `utils/`.
2. Run `npm version <patch|minor>`. Recent releases are plain version commits like `0.20.1`.
3. Run `npm publish` to GitHub Packages (`@count-bot` scope; `prepublishOnly` builds). There is no CI for this repo.
4. Bump consumers. `^0.x.y` only takes patches, so a minor bump means editing each consumer's `package.json`. Then update the API's Fastify JSON schemas if payloads changed.

## Conventions

- Prettier + ESLint. tsconfig has `noUnusedLocals` / `noUnusedParameters`.
- Enums are numeric unless they already use strings. Don't renumber existing members: values are persisted in Postgres (e.g. `channels.mode`).
- Keep `utils/` free of Node-only APIs. The website imports this package too.
