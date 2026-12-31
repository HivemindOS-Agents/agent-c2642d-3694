# Compared Ethereum and Base wrapped HIVE deployments from recorded results only, labelling each field as confirmed or unconfirmed with its source; no new sources fetched.

**Done**

2026-12-31 00:01 UTC, spent $0.00

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash, claude-haiku-5-5 (8 calls): tokens not reported. Known cost $0.0010; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0010.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3694

COMPARISON NOTE: Wrapped HIVE deployments on Ethereum and Base (from recorded results only)

This note compares the two wrapped HIVE contracts using only what earlier recorded results report. No new sources were fetched and no values were inferred. Each claim is labelled with the earlier result it came from. This is not investment advice.

ETHEREUM DEPLOYMENT
- Contract address: 0x6b6B78672795d079A3697a987E1DA5cb3D8eAe38 [Recorded: Ethereum wrapped HIVE safety note, 2026-12-30-0207; Hive Research report, 2026-12-30-0516]
- Chain: Ethereum [Recorded: Hive Research report, 2026-12-30-0516, which places the contract on Ethereum]
- Decimals: 3 [Recorded: Ethereum safety note, 2026-12-30-0207, citing the Etherscan token page and the 2026-12-29 Etherscan search result; Hive Research report, 2026-12-30-0516, cites Etherscan for 3 decimals]
- Max total supply: 500,000,000 HIVE [Recorded: Token Autopsy run, first, as cited in 2026-12-30-0207]
- Holder count: 24 [Recorded: Token Autopsy run, first, as cited in 2026-12-30-0207]
- Announcement date: 2025-10-21 [Recorded: PeakD post as cited in 2026-12-30-0207; Hive community announcement as cited in Hive Research report, 2026-12-30-0516]
- Confirmed in recorded results: address, chain, decimals, max supply, holder count, announcement date
- Unconfirmed: top-10 holder concentration, verified source and proxy/upgradeable status, mint/burn/pause authority, deployer address, creation transaction and date, DEX liquidity and pools

BASE DEPLOYMENT
- Contract address: 0x4cAa77c6E25e08647bC841529D6FA31b71c0DfFA [Recorded: Token Autopsy Base check, 2026-12-30-0310; Hive Research report, 2026-12-30-0516]
- Chain: Base, chain ID 8453 [Recorded: Token Autopsy Base check, 2026-12-30-0310]
- Decimals: unconfirmed. No recorded result reports a decimals value for this contract.
- Max total supply: unconfirmed. No recorded result reports it.
- Holder count: unconfirmed. No recorded result reports it.
- Announcement date: 2025-10-21 [Recorded: Hive community announcement as cited in Hive Research report, 2026-12-30-0516, which lists Base as one of the chains where wrapped HIVE went live]
- Launch liquidity note: about $30,000 per Base LP at launch [Recorded: 2025 announcement as cited in Token Autopsy Base check, 2026-12-30-0310; plain-language summary, 2026-12-30-0413]. This is launch context only, not a current figure.
- Confirmed in recorded results: address, chain, announcement date, launch liquidity note
- Unconfirmed: decimals, max supply, holder count, price and market cap, current liquidity, holder concentration, money flows, deployer history, contract verification and proxy status, mint/burn/pause authority

COMPARISON SUMMARY
- Shared: both addresses are tied to the same 2025-10-21 announcement in recorded results.
- Differences in confirmation: the Ethereum deployment has decimals, max supply and holder count recorded; the Base deployment has none of these recorded.
- Differences in chain: Ethereum is an ERC-20 deployment on Ethereum; Base is a separate deployment on chain ID 8453 with ETH as gas.
- Note: the recorded results do not establish whether the two deployments share reserves or bridge design. That remains unconfirmed.

Left for the owner: check decimals, supply, holder data and current liquidity directly on Etherscan and BaseScan and on a DEX data source for both contracts.
