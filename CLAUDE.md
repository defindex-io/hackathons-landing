# DeFindex hackathons landing

Static page for hackathons.defindex.io: how hackers use DeFindex vaults and the Blend v2 / v2.1 strategies on Stellar testnet. Vite, React 19, TypeScript, no backend. `npm run build` type-checks and builds to `dist/`; `npm run lint` runs ESLint.

| Path | What |
|---|---|
| `src/data.ts` | Every address on the page (factory, tokens, pools, strategies) and external URLs. Source: stellar-contracts `public/testnet.contracts.json`, verified on chain on `VERIFIED_ON`. |
| `src/App.tsx` | All sections and their copy: quickstart, strategies, SDK snippets, cross-contract Rust snippets (`#contracts`), ideas, troubleshooting, sibling links. |
| `src/components/Builder.tsx` | Interactive `create-vault-deposit` request builder (fetch or `@defindex/sdk`). |
| `src/components/Copy.tsx` | Copy-to-clipboard address and code block. |
| `src/styles.css` | All styling. The DeFindex institutional brand tokens are declared once as `--dfx-*` variables on `:root`; every colour in the file is one of them. Headings in Familjen Grotesk, text in Inter (loaded in `index.html`), code in the system monospace stack. |
| `public/brand/` | Logos: `defindex-logo.svg` (dark green symbol, for light backgrounds), `defindex-symbol-lime.svg` (for the dark band), and the PaltaLabs and Soroswap logos in their white versions. |
| `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `og.png` | Icons (lime symbol on a dark green square) and the 1200 x 630 social image referenced from `index.html`. |

Rules: every API or SDK name shown must exist in defindex-api / `@defindex/sdk` 0.3.0. Every vault function in the Rust snippets must match stellar-contracts `vault/src/interface.rs`; they were run from a deployed contract on testnet on 2026-10-25, so re-run them after changing one. Always show `?network=testnet`; the API defaults to mainnet. No em dashes in copy. After a testnet reset, update `src/data.ts` from the new contracts JSON.

Styling rules: light page (`--dfx-bg`), white cards with a 1 px `--dfx-line` border and a 16 px radius, pill buttons, no gradients, shadows or glass. The footer (`.siblings`) is the page's only dark green band, and lime appears only there. Do not add hex values outside the `:root` token block.
