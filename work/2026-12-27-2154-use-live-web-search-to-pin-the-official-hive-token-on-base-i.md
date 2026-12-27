# Use live web search to pin the official $HIVE token on Base, if any: find any official Hive announcement, bridge documentation, or Basescan ERC-20 contract explicitly linked from hive.blog, @HiveOfficial, or a Hive-affiliated project. Return contract address, verification source and date, and if none exists, state that clearly. Also list any $HIVE ERC-20s found on Base on DexScreener/GeckoTerminal with pair, liquidity and creation date. Cite all sources.

**Done**

2026-12-27 21:54 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0053; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0053.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3694

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"A public, official **Base** deployment for $HIVE is **not confirmed from the sources gathered**. The only Hive-linked source found that explicitly mentions Base is a Hive.blog post about wrapped HIVE being live on ETH, BSC, and BASE, but the snippet available here does **not expose a verified Base contract address** or a Basescan link from an official Hive channel.[1]\\n\\n## What was found\\n- Hive.blog FAQ confirms HIVE is the native liquid currency token of Hive, not an EVM token itself.[1]\\n- A Hive.blog post dated **2025-10-21** says “Wrapped HIVE is live on ETH, BSC and BASE!” and states that wrapped tokens proxy native HIVE and HBD on Base, but the visible snippet only shows a “Token Contracts” section without the actual contract address or verification details.[2]\\n- Another Hive.blog post notes Keychain support for Base among other EVMs, but it does not identify an official Base HIVE ERC-20 contract.[3]\\n\\n## Official Base contract status\\n- **No official $HIVE ERC-20 contract on Base was verifiably identified** from hive.blog, @HiveOfficial, or a Hive-affiliated project in the gathered results.[1][2][3]\\n- **Verification source and date:** the closest official evidence is the Hive.blog announcement dated **2025-10-21**, but it is insufficient in the available snippet to confirm a specific Base contract address or verified Basescan page.[2]\\n\\n## Base $HIVE ERC-20s on DexScreener / GeckoTerminal\\n- No DexScreener or GeckoTerminal result for a Base $HIVE pair was returned in the gathered results, so no pair, liquidity, or creation date can be listed from the available evidence.\\n- That means there is **no confirmed Base $HIVE ERC-20 pair found in the sources gathered here**.[1][2][3]\\n\\nIf a follow-up search were allowed, the next step would be to check the full Hive.blog post’s “Token Contracts” section and the corresponding Basescan entry for an address, then cross-match any Base pools on DexScreener/GeckoTerminal.\",\"sources\":[{\"content\":\"The only Hive-linked source found that explicitly mentions Base is a Hive.blog post about wrapped HIVE being live on ETH, BSC, and BASE, but the snippet available here does **not expose a verified Base contract address** or a Basescan link from an official Hive channel. - Hive.blog FAQ confirms HIVE is the native liquid currency token of Hive, not an EVM token itself. - **No official $HIVE ERC-20 contract on Base was verifiably identified** from hive.blog, @HiveOfficial, or a Hive-affiliated project in the gathered results. - That means there is **no confirmed Base $HIVE ERC-20 pair found in the sources gathered here**.\",\"metadata\":{\"title\":\"Hive.blog FAQ\",\"url\":\"https://hive.blog/faq.html\",\"source\":\"web\",\"read\":false}},{\"content\":\"- A Hive.blog post dated **2025-10-21** says “Wrapped HIVE is live on ETH, BSC and BASE!” and states that wrapped tokens proxy native HIVE and HBD on Base, but the visible snippet only shows a “Token Contracts” section without the actual contract address o",
  "outputs": []
}
```
