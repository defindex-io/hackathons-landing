# DeFindex hackathons landing

Static page at hackathons.defindex.io that teaches hackers to use DeFindex on Stellar testnet. Vercel deploys
`main`. There are no tests: `npm run build` type-checks and bundles, `npm run lint` runs ESLint.

What the page shows is copied by hand, and nothing checks it:

- **Addresses and dates** are in `src/data.ts`. The factory, vault and strategies come from
  `public/testnet.contracts.json` in stellar-contracts. The Blend pools and test tokens are not in that file:
  check those on chain. After a testnet reset, update them all, `VERIFIED_ON` and `NEXT_TESTNET_RESET`.
- **API and SDK snippets** (`src/App.tsx`, `src/components/Builder.tsx`) must use names that exist in the
  DeFindex API and `@defindex/sdk`. Always show `?network=testnet`: without it the API builds a mainnet
  transaction.
- **Rust snippets** must match `vault/src/interface.rs` in stellar-contracts. No check here compiles them, so
  run a changed one from a contract deployed on testnet.

Styling follows the DeFindex institutional brand: every colour is a `--dfx-*` variable on `:root` in
`src/styles.css`, so add no hex outside that block. No gradients, shadows or glass. The footer is the only dark
green band, and lime appears only there.

No em dashes in the page's copy.
