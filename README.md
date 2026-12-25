🌐 **🇺🇸 English** | [🇲🇽 Español](README.es.md)

> `[RECOVERED ARCHIVE]` · ORIGIN: UNKNOWN · ESTIMATED RECOVERY DATE: `12.08.2088`
>
> INTEGRITY: **71.3%** · STATUS: PARTIALLY CORRUPTED · **DAY 90: SEALED ON-CHAIN**

# $HEXPUNK

**An on-chain cultural experiment on the degradation of digital memory.**

`$HEXPUNK` is a native B20 token on Base Mainnet documenting *Bit Rot*: the exact moment digital immortality began to fail. It was not designed to maximize economic efficiency — it is the living record of a symbolic organism whose memory exists entirely on-chain.

> *Error also preserves evidence.*

---

## On-Chain Identity

| Field | Value |
|---|---|
| Name | HEXPUNK |
| Symbol | `$HEXPUNK` |
| Web Portal (DApp) | [www.hexpunk.xyz](https://www.hexpunk.xyz) |
| Token Contract | [`0xb20000000000000000000024A9Cd928Ff6277db8`](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8) |
| Network | Base Mainnet (Chain ID: 8453) |
| Standard | B20 ASSET — native ERC-20 superset |
| Total Supply | 3,000,000 `$HEXPUNK` (capped, immutable, `adminCount == 0`) |
| **Liquidity Pool (Aerodrome)** | [`0x703b56c521d76ee9a409d61c751df3c6e75ace64`](https://basescan.org/address/0x703b56c521d76ee9a409d61c751df3c6e75ace64) (Pair: HEXPUNK / USDC) |
| **Chart & Market** | [GeckoTerminal ($HEXPUNK)](https://www.geckoterminal.com/base/pools/0x703b56c521d76ee9a409d61c751df3c6e75ace64) |
| **Decentralized Swap** | [Aerodrome Finance](https://aerodrome.finance/swap?from=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913&to=0xb20000000000000000000024A9Cd928Ff6277db8) |
| Memory Hole (Incinerator) | [`0x31605c0d4729B82D7C61039ccab06b53278d7E6E`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E) |
| Rewards Claim (Relics) | [`0x7851bA1563eD3B78FaBB830221fe292D640B7941`](https://basescan.org/address/0x7851bA1563eD3B78FaBB830221fe292D640B7941) |
| Relics (Sector Zero NFTs) | [`0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA`](https://basescan.org/address/0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA) |
| ERC-8004 Agent (`#1129393`) | [The Digital Pathologist on 8004scan](https://8004scan.io/agents/base/1129393) · [OpenSea x402 Bazaar](https://opensea.io/tools/x402-bazaar/base/297327878414120392) |
| Base Builder Code (`ERC-8021`) | `bc_n24zxii7` |

---

## The Manifesto

Read the conceptual entry point to the organism:

- 🇺🇸 **[MANIFESTO_ENG.md](MANIFESTO_ENG.md)** — Full version in English
- 🇲🇽 **[MANIFIESTO_ESP.md](MANIFIESTO_ESP.md)** — Versión completa en Español

---

## Organism Capabilities

Any entity interacting with Base can invoke these functions directly — with zero intermediaries:

### For Custodians (Holders)

| Function | Description | How to use |
|---|---|---|
| `transferWithMemo` | Transfers fragments while inscribing a permanent **data scar** (up to 32 bytes) on-chain | [www.hexpunk.xyz](https://www.hexpunk.xyz) or Basescan → Write Contract → `transferWithMemo` |
| `castIntoTheVoid` | Irreversible memory destruction ritual with a **permanent epitaph** | [www.hexpunk.xyz](https://www.hexpunk.xyz) or Memory Hole Contract → `castIntoTheVoid` |
| `permit` | Delegates access to your fragments without exposing economic activity | Off-chain signature, gasless |
| `balanceOf` | Checks how many fragments any custodian holds | Public read, zero cost |

### For Custodian Zero (Creator Wallet — permanent post Day 90)

| Role | Function |
|---|---|
| `OPERATOR_ROLE` — The Voice | `announce` — Broadcasts official narrative transmissions of the organism |
| `METADATA_ROLE` — The Face | `updateContractURI`, `updateExtraMetadata` — Updates visual identity |
| `BURN_ROLE` — The Ritual | `burnWithMemo` — Personal memory sacrifice with a permanent scar |

---

## How to Write a Scar (`transferWithMemo`)

The memo is a text field of **up to 32 bytes** permanently etched onto the blockchain alongside the transfer.

### Option 1: Web DApp (Live)
Visit **[www.hexpunk.xyz](https://www.hexpunk.xyz)** and enter your memo in plain text directly from the browser — no manual hex conversion required.

### Option 2: Basescan (No Code)
1. Open the contract on [Basescan](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8#writeContract)
2. **Contract** → **Write Contract** → **Connect to Web3**
3. Find `transferWithMemo` and fill in:
   - `to`: recipient address
   - `value`: amount with 18 decimals (10 tokens = `10000000000000000000`)
   - `memo`: your text converted to 32-byte hex (see below)

**Convert text to `bytes32`:** Use Basescan's built-in converter or any "Text to bytes32 hex" tool. Example:

```
Text:    "SCAR: FRAGMENT_01"
bytes32: 0x534341523a20465241474d454e545f3031000000000000000000000000000000
```

### Option 3: Terminal with `base-cast` (Developers)
```bash
MEMO="SCAR: YOUR_MESSAGE_HERE"
base-cast send 0xb20000000000000000000024A9Cd928Ff6277db8 \
  "transferWithMemo(address,uint256,bytes32)" \
  <RECIPIENT_ADDRESS> <AMOUNT_IN_WEI> \
  "$(base-cast --to-bytes32 "$MEMO")" \
  --rpc-url https://mainnet.base.org --private-key <YOUR_PRIVATE_KEY>
```

---

## The Degradation Ritual (Memory Hole)

To irreversibly destroy memory fragments and leave a permanent epitaph:

1. **Approve** the Memory Hole contract on the `$HEXPUNK` token:
   - Basescan → Write Contract → `approve(0x31605c0d4729B82D7C61039ccab06b53278d7E6E, amount)`
2. **Execute** the ritual on the Memory Hole contract:
   - `castIntoTheVoid(amount, epitaph_bytes32)`
3. The `SacrificeOfMemory` event is permanently recorded on-chain.

**Memory Hole Address:** [`0x31605c0d4729B82D7C61039ccab06b53278d7E6E`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E)  
**Liquidity Pool (Aerodrome):** [`0x703b56c521d76ee9a409d61c751df3c6e75ace64`](https://basescan.org/address/0x703b56c521d76ee9a409d61c751df3c6e75ace64) · [GeckoTerminal](https://www.geckoterminal.com/base/pools/0x703b56c521d76ee9a409d61c751df3c6e75ace64)  
**Relics Collection (Manifold Gallery):** [`0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA`](https://basescan.org/address/0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA)

---

## Critical Milestone — Day 90: Executed On-Chain ✅

After completing 90 days since public dispersion genesis, Custodian Zero executed `renounceLastAdmin()` and revoked `MINT_ROLE`, `PAUSE_ROLE`, and `UNPAUSE_ROLE` on Base Mainnet (block `62810729`, tx [`0xffcd0e4a…a15b`](https://basescan.org/tx/0xffcd0e4acb18396369ddee5338dacf2271d6af8fa9df6e54b3db0d3c6eb8a15b)):

From that block onward, forever:
- ❌ Nobody can pause the token
- ❌ Nobody can mint additional tokens
- ❌ Nobody can seize holder balances (`SEIZE_EXEMPT_POLICY == 0`, `adminCount == 0`)
- ❌ Nobody can alter the rules of the organism
- ✅ The organism operates autonomously and irreversibly

---

## The Digital Pathologist (`ERC-8004 #1129393`) — MCP, A2A & x402 v2

The ecosystem's autonomous forensic agent ([8004scan #1129393](https://8004scan.io/agents/base/1129393) · Web Lab: [www.hexpunk.xyz/pathologist](https://www.hexpunk.xyz/pathologist)) exposes open endpoints for AI agents and IDEs (see [`llms.txt`](llms.txt)):

| Service | Protocol | Price | Endpoint |
|---|---|---|---|
| **Pre-Swap Token Toxicology & Exit-Liquidity Oracle** | `x402 v2` (`GET`) | `$0.02 USDC` | `https://www.hexpunk.xyz/api/toxicology/biopsy?token=0x...&size_usd=100` |
| **Token Triage** | `HTTP GET` | Free | `https://www.hexpunk.xyz/api/toxicology/triage?token=0x...` |
| **Streamable HTTP MCP Server** | `MCP` (`POST`) | Free | `https://www.hexpunk.xyz/mcp` |
| **x402 Bazaar Route Manifest** | `HTTP GET` | Free | `https://www.hexpunk.xyz/.well-known/x402-routes` |
| **A2A Agent Card** | `HTTP GET` | Free | `https://www.hexpunk.xyz/.well-known/agent-card.json` |

---

## B20 Technical Documentation

- [Official B20 Specification — Base](https://docs.base.org/specifications/b20)
- [Basescan — $HEXPUNK Contract](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8)
- [Toxicology Oracle Live Benchmark & Coverage (`BENCHMARK.md`)](BENCHMARK.md)
- [AI Agent Integration Guide (`llms.txt`)](llms.txt)

---

## License / Licencia

`$HEXPUNK` is an open, decentralized cultural organism under a **dual-license** model:

- **Source code, contracts & scripts:** [MIT License](LICENSE.md#1-source-code--software-mit-license) (Free to use, modify, and distribute without restriction).
- **Artwork, Manifesto, Lore & Graphics:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.md#2-artwork-lore-manifesto--design-assets-cc-by-40) (Free to share, remix, and commercialize with attribution to *HEXPUNK / Custodian Zero (Adolfo Chávez)*).

See full terms in [`LICENSE.md`](LICENSE.md) or [`LICENSE`](LICENSE).

---

*If this document has survived, then a part of HEXPUNK continues to propagate.*

`[CONNECTION LOST]`
