> `[ARCHIVO RECUPERADO]` · ORIGEN: SECTOR ZERO · ESTADO: AUTONOMÍA RADICAL SELLADA (DÍA 90)

# $HEXPUNK

**Un experimento cultural on-chain sobre la degradación de la memoria digital.**

`$HEXPUNK` es un token **B20 nativo en Base Mainnet** que documenta el *Bit Rot*: el momento exacto en que la inmortalidad digital empieza a fallar. No fue diseñado para maximizar eficiencia económica — es el registro vivo de un organismo simbólico cuya memoria existe íntegramente en la blockchain.

> *El error también conserva evidencia.*

---

## Identidad On-Chain (Base Mainnet — Chain ID 8453)

| Campo | Valor |
|---|---|
| Portal Web | [www.hexpunk.xyz](https://www.hexpunk.xyz) |
| Contrato Token (`B20`) | [`0xb20000000000000000000024A9Cd928Ff6277db8`](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8) |
| Supply Cap | `3,000,000 $HEXPUNK` (cerrado, `adminCount == 0`) |
| Piscina Aerodrome (`HEXPUNK/USDC`) | [`0x703b56c521d76ee9a409d61c751df3c6e75ace64`](https://basescan.org/address/0x703b56c521d76ee9a409d61c751df3c6e75ace64) · [GeckoTerminal](https://www.geckoterminal.com/base/pools/0x703b56c521d76ee9a409d61c751df3c6e75ace64) |
| Memory Hole (Incinerador) | [`0x31605c0d4729B82D7C61039ccab06b53278d7E6E`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E) |
| Rewards Claim (Reliquias) | [`0x17d138064C32c97ED546b285E466c30370546e99`](https://basescan.org/address/0x17d138064C32c97ED546b285E466c30370546e99) |
| Reliquias (NFTs Sector Zero) | [`0xad745891c3f90d94fb68bf0656ea9ee1b5297161`](https://basescan.org/address/0xad745891c3f90d94fb68bf0656ea9ee1b5297161) |
| Agente ERC-8004 (`#1129393`) | [The Digital Pathologist en 8004scan](https://8004scan.io/agents/base/1129393) |
| Base Builder Code (`ERC-8021`) | `bc_n24zxii7` |

---

## El Manifiesto

- 🇲🇽 **[MANIFIESTO_ESP.md](MANIFIESTO_ESP.md)** — Versión completa en Español
- 🇺🇸 **[MANIFESTO_ENG.md](MANIFESTO_ENG.md)** — Full version in English

---

## Cómo Escribir una Cicatriz (`transferWithMemo`)

El memo es un campo de texto de **máximo 32 bytes** que queda grabado para siempre en la blockchain junto a la transferencia de fragmentos `$HEXPUNK`.

### Opción 1: DApp Web
Ingresa a **[www.hexpunk.xyz](https://www.hexpunk.xyz)** con tu wallet en Base y escribe tu memo directo en texto plano.

### Opción 2: Basescan (sin código)
1. Ve al contrato en [Basescan](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8#writeContract).
2. **Contract** → **Write Contract** → **Connect to Web3**.
3. Busca `transferWithMemo` e ingresa:
   - `to`: dirección destino (`0x...`)
   - `value`: cantidad con 18 decimales (`1 token = 1000000000000000000`)
   - `memo`: texto convertido a `bytes32` hexadecimal:

```
Texto:   "SCAR: FRAGMENTO_01"
bytes32: 0x534341523a20465241474d454e544f5f30310000000000000000000000000000
```

### Opción 3: Terminal con `cast` / `base-cast`
```bash
MEMO="SCAR: TU_MENSAJE_AQUI"
cast send 0xb20000000000000000000024A9Cd928Ff6277db8 \
  "transferWithMemo(address,uint256,bytes32)" \
  <DIRECCION_DESTINO> 1000000000000000000 \
  "$(cast --format-bytes32-string "$MEMO")" \
  --rpc-url https://mainnet.base.org --private-key <TU_PRIVATE_KEY>
```

---

## El Ritual de Degradación (`MemoryHole`)

Para destruir fragmentos de memoria de forma irreversible y dejar un epitafio permanente:

1. **Aprueba** al contrato [`MemoryHole`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E) en el contrato `$HEXPUNK` (`approve(0x31605c0d4729B82D7C61039ccab06b53278d7E6E, cantidad)`).
2. **Ejecuta** `castIntoTheVoid(cantidad, epitafio_bytes32)` en `MemoryHole`.
3. El evento `SacrificeOfMemory` queda grabado on-chain para siempre.

---

## Autonomía Radical — Día 90 Sellado On-Chain

El Día 90 se ejecutó `renounceLastAdmin()` en Base Mainnet (bloque `62810729`, tx [`0xffcd0e4a…a15b`](https://basescan.org/tx/0xffcd0e4acb18396369ddee5338dacf2271d6af8fa9df6e54b3db0d3c6eb8a15b)) y se revocaron `MINT_ROLE`, `PAUSE_ROLE` y `UNPAUSE_ROLE`:

- `adminCount == 0` para siempre
- Nadie puede pausar, mintear ni confiscar (`SEIZE_EXEMPT_POLICY == 0`)

---

## The Digital Pathologist (`ERC-8004 #1129393`) — MCP, A2A & x402 v2

El agente forense del ecosistema expone endpoints abiertos para otros agentes e IDEs (ver [`llms.txt`](llms.txt)):

- **Streamable HTTP MCP:** `https://www.hexpunk.xyz/mcp`
- **Oráculo x402 v2 (`$0.02 USDC`):** `GET https://www.hexpunk.xyz/api/toxicology/biopsy?token=0x...&size_usd=100`
- **Triage Gratuito:** `GET https://www.hexpunk.xyz/api/toxicology/triage?token=0x...`
- **x402 Bazaar Manifest:** `https://www.hexpunk.xyz/.well-known/x402-routes`
- **A2A Agent Card:** `https://www.hexpunk.xyz/.well-known/agent-card.json`

---

## Licencia / License

- **Código y scripts:** [MIT](LICENSE.md#1-source-code--software-mit-license)
- **Arte, Manifiesto, Lore y Gráficos:** [CC BY 4.0](LICENSE.md#2-artwork-lore-manifesto--design-assets-cc-by-40) — *HEXPUNK / El Custodio Cero (Adolfo Chávez)*
