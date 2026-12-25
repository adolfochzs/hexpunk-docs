# Toxicology Oracle — Live Base Mainnet Benchmark & Coverage

> **Endpoint:** `https://www.hexpunk.xyz/api/toxicology/biopsy` (`x402 v2`, `$0.02 USDC`) · Free Triage: `/api/toxicology/triage` · MCP: `https://www.hexpunk.xyz/mcp`  
> **Agent Identity:** ERC-8004 `#1129393` ([8004scan](https://8004scan.io/agents/base/1129393)) · [OpenSea x402 Bazaar](https://opensea.io/tools/x402-bazaar/base/297327878414120392)

---

## 1. Architecture Guarantees

| Property | Implementation |
|---|---|
| **Prompt-Injection Immunity** | **100% Zero-LLM** deterministic engine. Verdicts (`ALLOW` / `CAP_SIZE` / `BLOCK` & `HEALTHY` / `INFLAMED` / `NECROTIC` / `TERMINAL`) are computed purely from on-chain RPC storage slots, DEX quotes, and structured security telemetry. Token names/symbols are never passed to an LLM. |
| **Base B20 Hardfork Coverage** | Native **Beryl + Cobalt + Denim** inspection: ERC-7201 storage (`adminCount`, pause bitmask, `supplyCap`), all 6 `IB20.policyId` scopes, live `IPolicyRegistry.isAuthorized` (`0x8453…0002`), `seizeWithMemo` confiscatability, and `ERC-8056` `uiMultiplier` / pending splits. |
| **ERC-20 & Proxy Coverage** | `owner()`, EIP-1967 implementation/admin/beacon slots, paused checks, bytecode selectors, plus parallel **GoPlus + Honeypot.is** buy/sell tax and honeypot simulation (`1.6s` timeout). |
| **DEX Venue Coverage** | **Aerodrome Classic**, **Aerodrome Slipstream CL** (all tickSpacings: `1, 10, 50, 100, 200, 2000`), **Uniswap V2**, **Uniswap V3**, and **Uniswap V4** (`StateView` `0xA3c0…67A71`). |
| **Latency (Triage)** | `~580 ms` cold / `~120 ms` cached (`15s` TTL, singleton `PublicClient`, `2.5s` RPC timeout). |
| **Pre-Flight Cost Safety** | Invalid hex, EOAs, and uninitialized B20 slots fail with HTTP `400`/`404` (`"charged": false`) **before** the x402 payment wall. |

---

## 2. Live Mainnet Verification Results (Base Chain ID 8453)

| Specimen | Standard | Venues Verified | Why It Matters | Triage / Biopsy Outcome |
|---|---|---|---|---|
| **`$HEXPUNK`** (`0xb200…7db8`) | Base B20 (Precompile) | Aerodrome Classic (1 pool) | Day 90 sealed: `adminCount == 0`, `seizeEnabled == false`, `supplyCap == 3M` | `PULSE_DETECTED_NEEDS_BIOPSY` → `HEALTHY` (size-gated via `maxSafeTradeUsd`) |
| **`SNDKc`** (SanDisk Tokenized Equity) | Base B20 (Precompile) | **10 pools** incl. Aerodrome Slipstream (`~$1.13M` TVL) | Standard ERC-20 scanners (e.g. GoPlus) fail on B20 precompile `0xef` stubs; our engine reads native Cobalt/Denim policy slots + Slipstream `tickSpacing: 10` | `PULSE_DETECTED_NEEDS_BIOPSY` → Full B20 policy & exit-depth audit |
| **`BUNKER`** (`MOLT BUNKER`) | ERC-20 | **7 pools** incl. **Uniswap V4** (`StateView`) | Trending Base launches increasingly seed on Uniswap V4; V2/V3-only scanners report 0 pools | `PULSE_DETECTED_NEEDS_BIOPSY` → V4 pool verified on-chain |
| **Blue-Chip ERC-20 Suite** (`USDC`, `WETH`, `AERO`, `cbBTC`, `BRETT`, `VIRTUAL`) | ERC-20 / Proxy | Aerodrome Classic/Slipstream, Uniswap V3/V4 | False-positive regression test across major Base assets | **0 false `BLOCK`/`TERMINAL` verdicts** on liquid blue-chip tokens |
| **EOAs & Invalid Contracts** | Non-token | N/A | Pre-flight safety test | Rejected with `400`/`404` (`charged: false`) — `$0.00` spent |

---

## 3. Reproduce Live in 1 Command

```bash
# Free triage on $HEXPUNK (B20)
curl -s "https://www.hexpunk.xyz/api/toxicology/triage?token=0xb20000000000000000000024A9Cd928Ff6277db8" | jq

# Shareable public specimen report + dynamic OG card
open "https://www.hexpunk.xyz/pathologist?token=0xb20000000000000000000024A9Cd928Ff6277db8"
```

> *Disclaimer: All outputs are deterministic, informational on-chain risk and exit-liquidity estimates only. Not financial, investment, or legal advice.*
