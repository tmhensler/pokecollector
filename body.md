## What and why

Refs #544.

UK collectors see Cardmarket prices in euros and TCGplayer prices in dollars, but not what a card sells for in the UK. This adds an optional price box in pounds from WhatTrack to the Prices tab of an opened card. We make WhatTrack, and we built this change with Claude Code.

- **Off by default, per user.** A user adds their own free key under **Settings → UK Prices**. The key is tested before it is saved, and no endpoint returns it. Without a key, nothing is sent to us.
- **What is sent.** When that user opens a card: the set code, number, language, and if needed name of that card, with their key. No collection data.
- **Display only.** The prices are not written to `cards` or the price history and do not touch valuations, totals, or alerts. There is no database migration.
- **Label.** Each price says "UK sales" or "Estimate". The box links to our site, which our free plan asks for.
- **Matching.** A price appears only when set, number, and name point to exactly one card. Otherwise the box stays away. Special prints under the same number, such as stamped cards, are left out.
- **Free plan.** It allows 100 requests a day, and its prices are 24 hours old. Answers are kept in memory for 12 hours per user and card, and a reached limit pauses requests until it resets.
- **Languages.** English and Japanese are covered well, Korean and Chinese partly. Other card languages show no box.

If you would rather have it smaller, built another way, or not at all, tell us.

## Release notes

- Add optional UK prices in pounds from WhatTrack to the Prices tab of a card. They are off until you add your own free API key under Settings → UK Prices.
- Mark each UK price as based on UK sales or as an estimate. Collection values stay the same.

## Validation

- [x] Relevant automated checks pass
- [ ] Release notes were checked against the final diff, including later commits, and the current review stamp was added (left to you)
- [x] Documentation was updated when behavior changed

- `npm test` and `npm run build` in `frontend`: pass.
- `python -m unittest discover -s tests` in `backend`: the 14 new tests pass. On our machine (Python 3.12) four tests fail, and the same four fail on `main` without this change: three in `test_auth_oidc_policy.StartupAuthValidationTests` and one in `test_public_wishlists_decks`.
- `node scripts/check-version.mjs --base origin/main --check-tags`: passes with 1.68.0.
- By hand, matching: the English, Japanese, Korean, and Chinese TCGdex sets run through our search and compared with a card list we had checked before. No card got a different match.
- By hand, in the app: saving a wrong key, saving a right one, and opening cards, at desktop and phone width. This ran on SQLite against a local copy of our search.
- By hand: a few lookups against a test copy of our API, including a wrong key and a reached limit.
- Not run: the Playwright visual tests, and the app on PostgreSQL.

## Card UI (when applicable)

- [x] I checked `docs/CARD_SYSTEM.md` and followed the established card visual language where it fits
- [x] I included desktop/mobile screenshots or explained why they are not relevant
- [ ] If this introduces a genuinely new visual idea, I explained why the existing patterns do not fit (no new idea: the box follows the TCGPlayer box beside it)

The euro prices in the screenshots are sample values, and the card images are missing because the test had no internet.

![Card, desktop](https://raw.githubusercontent.com/tmhensler/pokecollector/pr-screenshots/card-Lugia-desktop.png)
![Card, phone](https://raw.githubusercontent.com/tmhensler/pokecollector/pr-screenshots/card-Bulbasaur-mobile.png)
![Settings, desktop](https://raw.githubusercontent.com/tmhensler/pokecollector/pr-screenshots/settings-on-desktop.png)
![Settings, phone](https://raw.githubusercontent.com/tmhensler/pokecollector/pr-screenshots/settings-on-mobile.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01LPYFEye6VBufX6EbbtFtJq
