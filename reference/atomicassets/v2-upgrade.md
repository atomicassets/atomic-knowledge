---
scope: What changed in the AtomicAssets V2 upgrade, why it is additive and in place, the indexer and chain compatibility surface it creates, and where it is live
depends-on: []
key-modules: ["atomicassets-contract (v2.0.0): src/atomicassets.cpp, include/atomicassets.hpp"]
---

# AtomicAssets V2 upgrade

What changed in the `atomicassets` contract's V2 upgrade, and the indexer/chain compatibility surface that follows from how the upgrade was shipped.

## V2 is an additive in-place upgrade

AtomicAssets V2 is a non-breaking, additive, in-place upgrade of the V1 contract. Every existing table and action keeps its layout (new capabilities live in new tables and actions), so a `setcode`/`setabi` preserves all on-chain state and requires no on-chain migration. The indexer/chain compatibility matrix follows from that: a V2 indexer against a V1 chain is safe (the new code paths stay dormant), a V1 indexer against a V2 chain is degraded but not fatal (it keeps indexing ownership, mints, transfers, and offers while ignoring the new actions and tables; verified empirically by running a stock legacy 1.3.x filler (from the era the project was still named eosio-contract-api) against a live V2 testnet chain with zero errors), and full V2 functionality requires the V2 indexer with its database migration applied. There is no flag day: operators can upgrade indexers on their own schedule. The V2 indexer has no exotic database requirement: PostgreSQL 14+ is recommended and existing PostgreSQL 13 installations work.

## Deployment status

WAX mainnet runs V2. A live `get_abi` read against `atomicassets` on `wax.greymass.com` (`POST /v1/chain/get_abi {"account_name":"atomicassets"}`) returns the 47-action V2 ABI, and a `get_table_rows` read of `tokenconfigs` on the same account reports `version: "2.0.0"`. The twelve V2-only actions (`createauswap`, `acceptauswap`, `rejectauswap`, `createtempl2`, `settempldata`, `logsetdatatl`, `deltemplate`, `redtemplmax`, `setschematyp`, `setrampayer`, `setlastpayer`, `logrampayer`) and tables (`authorswaps`, `schematypes`, `templates2`) are present there, and `backasset` is the aborting stub V2 ships.

Re-check `tokenconfigs.version` (or `get_abi`) on any target chain before relying on V2-only behavior. `version` is only as accurate as the operator's last `setversion` call, so treat `get_abi`'s actual action/table list as the authoritative check when the two could disagree.

Source: live chain reads on `wax.greymass.com`, `POST /v1/chain/get_abi {"account_name":"atomicassets"}` and `get_table_rows` of `atomicassets` `tokenconfigs`; `src/atomicassets.cpp:1082-1090` (`backasset` abort)

All three deployments are the GA release byte for byte: `get_code_hash` for `atomicassets` returns `962a93e1adde9779d3afb84983cee076c3d2b50b0473c99fb0fe02573a7b7242` on WAX mainnet, wax-testnet, and jungle4, equal to the `atomicassets.wasm` line of the `v2.0.0` Release's `SHA256SUMS`, so the tag this corpus pins and the code the chains execute are identical. `atomicmarket` returns `5016d9560574cce18f511de41d4ba1e81c4d30526c4452f0f70c3e59d64e7ed3` on the same three chains, equal to the `atomicmarket.wasm` line of its own `v2.0.0` Release.

Source: live chain reads, `POST /v1/chain/get_code_hash` for `atomicassets` and for `atomicmarket` on `wax.greymass.com`, `waxtestnet.greymass.com`, and `jungle4.api.eosnation.io`; the `SHA256SUMS` assets of the `atomicassets-contract` and `atomicmarket-contract` `v2.0.0` Releases

AtomicMarket follows the same additive pattern, and its V2 royalty tables are live on all three chains. A `get_table_rows` read of the `royaltyconf` table (`code=atomicmarket`, `scope=atomicmarket`) succeeds on WAX mainnet and wax-testnet, where it is populated (`battleminers` on mainnet and `royaltycol11` on testnet carry a config), and on jungle4, where the table exists but is unseeded. On a chain that still runs V1 the same read fails with `contract_table_query_exception` (code 3060003). The full V2 royalty split is therefore live-chain-verified, not merely source-verified: a real wax-testnet sale settles founders, template, and attribute payouts that sum exactly to the collection fee (see [AtomicMarket fees and royalties](../atomicmarket/fees-and-royalties.md)).

`config.version` reads `"2.0.0"` on all three chains. It is only as accurate as the operator's last `setversion` call, so use table presence as the authoritative check: a `royaltyconf` read that returns rows (even zero) means the V2 code is deployed, while one that errors with `contract_table_query_exception` means V1, exactly as `get_abi`'s action/table list is the authoritative check for `atomicassets` above.

Source: live `get_table_rows` reads of `atomicmarket` `config` and `royaltyconf` on WAX mainnet (`wax.greymass.com`, table present and populated), jungle4 (`jungle4.api.eosnation.io`, table present and empty), and wax-testnet (table present and populated); V2 royalty settlement confirmed on wax-testnet
