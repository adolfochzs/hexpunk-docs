🌐 [🇺🇸 English](README.md) | **🇲🇽 Español**

> `[ARCHIVO RECUPERADO]` · ORIGEN: DESCONOCIDO · FECHA ESTIMADA DE RECUPERACIÓN: `12.08.2088`
>
> INTEGRIDAD: **71.3%** · ESTADO: PARCIALMENTE CORROMPIDO · **DÍA 90: SELLADO ON-CHAIN**

# $HEXPUNK

**Un experimento cultural on-chain sobre la degradación de la memoria digital.**

`$HEXPUNK` es un token B20 nativo en la red Base que documenta el Bit Rot: el momento exacto en que la inmortalidad digital empieza a fallar. No es un token diseñado para maximizar eficiencia económica — es el registro vivo de un organismo simbólico cuya memoria existe íntegramente en la blockchain.

> *El error también conserva evidencia.*

---

## Identidad On-Chain

| Campo | Valor |
|---|---|
| Nombre | HEXPUNK |
| Símbolo | `$HEXPUNK` |
| Portal Web (DApp) | [www.hexpunk.xyz](https://www.hexpunk.xyz) |
| Contrato Token | [`0xb20000000000000000000024A9Cd928Ff6277db8`](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8) |
| Red | Base Mainnet (Chain ID: 8453) |
| Estándar | B20 ASSET — superset nativo de ERC-20 |
| Supply Total | 3,000,000 `$HEXPUNK` (cerrado, inmutable, `adminCount == 0`) |
| **Piscina Liquidez (Aerodrome)** | [`0x703b56c521d76ee9a409d61c751df3c6e75ace64`](https://basescan.org/address/0x703b56c521d76ee9a409d61c751df3c6e75ace64) (Par: HEXPUNK / USDC) |
| **Gráfica & Mercado** | [GeckoTerminal ($HEXPUNK)](https://www.geckoterminal.com/base/pools/0x703b56c521d76ee9a409d61c751df3c6e75ace64) |
| **Swap Descentralizado** | [Aerodrome Finance](https://aerodrome.finance/swap?from=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913&to=0xb20000000000000000000024A9Cd928Ff6277db8) |
| Memory Hole (Incinerador) | [`0x31605c0d4729B82D7C61039ccab06b53278d7E6E`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E) |
| Rewards Claim (Reliquias) | [`0x7851bA1563eD3B78FaBB830221fe292D640B7941`](https://basescan.org/address/0x7851bA1563eD3B78FaBB830221fe292D640B7941) |
| Reliquias (NFTs Sector Zero) | [`0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA`](https://basescan.org/address/0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA) |
| Agente ERC-8004 (`#1129393`) | [The Digital Pathologist en 8004scan](https://8004scan.io/agents/base/1129393) · [OpenSea x402 Bazaar](https://opensea.io/tools/x402-bazaar/base/297327878414120392) |
| Base Builder Code (`ERC-8021`) | `bc_n24zxii7` |

---

## El Manifiesto

Lee el punto de entrada conceptual al organismo:

- 🇲🇽 **[MANIFIESTO_ESP.md](MANIFIESTO_ESP.md)** — Versión completa en Español
- 🇺🇸 **[MANIFESTO_ENG.md](MANIFESTO_ENG.md)** — Full version in English

---

## Capacidades del Organismo

Cualquier entidad que interactúe con la red Base puede invocar estas funciones directamente — sin intermediarios:

### Para Custodios (Holders)

| Función | Descripción | Cómo usarla |
|---|---|---|
| `transferWithMemo` | Transfiere fragmentos dejando una **cicatriz de datos** de hasta 32 bytes inscrita para siempre en la cadena | [www.hexpunk.xyz](https://www.hexpunk.xyz) o Basescan → Write Contract → `transferWithMemo` |
| `castIntoTheVoid` | Ritual de destrucción irreversible de memoria con **epitafio permanente** | [www.hexpunk.xyz](https://www.hexpunk.xyz) o Contrato Memory Hole → `castIntoTheVoid` |
| `permit` | Delega acceso a tus fragmentos sin exponer actividad económica | Firmado off-chain, sin gas visible |
| `balanceOf` | Verifica cuántos fragmentos conserva cualquier custodio | Lectura pública, sin costo |

### Para el Custodio Cero (Creator Wallet — permanente post Día 90)

| Rol | Función |
|---|---|
| `OPERATOR_ROLE` — La Voz | `announce` — Emite transmisiones narrativas oficiales del organismo |
| `METADATA_ROLE` — El Rostro | `updateContractURI`, `updateExtraMetadata` — Actualiza la identidad visual |
| `BURN_ROLE` — El Ritual | `burnWithMemo` — Sacrificio personal de memoria con cicatriz permanente |

---

## Cómo Escribir una Cicatriz (`transferWithMemo`)

El memo es un campo de texto de **máximo 32 bytes** que queda grabado para siempre en la blockchain junto a la transferencia.

### Opción 1: DApp Web (en vivo)
Entra a **[www.hexpunk.xyz](https://www.hexpunk.xyz)** y escribe el memo en texto simple directo desde el navegador — sin conversiones manuales.

### Opción 2: Basescan (sin código)
1. Ve al contrato en [Basescan](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8#writeContract)
2. **Contract** → **Write Contract** → **Connect to Web3**
3. Busca `transferWithMemo` e ingresa:
   - `to`: dirección destino
   - `value`: cantidad con 18 decimales (10 tokens = `10000000000000000000`)
   - `memo`: tu texto convertido a hexadecimal de 32 bytes (ver abajo)

**Convierte tu texto a `bytes32`:** Usa el conversor integrado de Basescan o cualquier herramienta online de "Text to bytes32 hex". Ejemplo:

```
Texto:   "SCAR: FRAGMENTO_01"
bytes32: 0x534341523a20465241474d454e544f5f30310000000000000000000000000000
```

### Opción 3: Terminal con `base-cast` (para desarrolladores)
```bash
MEMO="SCAR: TU_MENSAJE_AQUI"
base-cast send 0xb20000000000000000000024A9Cd928Ff6277db8 \
  "transferWithMemo(address,uint256,bytes32)" \
  <DIRECCION_DESTINO> <CANTIDAD_EN_WEI> \
  "$(base-cast --to-bytes32 "$MEMO")" \
  --rpc-url https://mainnet.base.org --private-key <TU_PRIVATE_KEY>
```

---

## El Ritual de Degradación (Memory Hole)

Para destruir fragmentos de memoria de forma irreversible y dejar un epitafio permanente:

1. **Aprueba** al contrato Memory Hole en el contrato `$HEXPUNK`:
   - Basescan → Write Contract → `approve(0x31605c0d4729B82D7C61039ccab06b53278d7E6E, cantidad)`
2. **Ejecuta** el ritual en el contrato Memory Hole:
   - `castIntoTheVoid(cantidad, epitafio_bytes32)`
3. El evento `SacrificeOfMemory` queda grabado en la cadena para siempre.

**Dirección del Memory Hole:** [`0x31605c0d4729B82D7C61039ccab06b53278d7E6E`](https://basescan.org/address/0x31605c0d4729B82D7C61039ccab06b53278d7E6E)  
**Piscina de Liquidez (Aerodrome):** [`0x703b56c521d76ee9a409d61c751df3c6e75ace64`](https://basescan.org/address/0x703b56c521d76ee9a409d61c751df3c6e75ace64) · [GeckoTerminal](https://www.geckoterminal.com/base/pools/0x703b56c521d76ee9a409d61c751df3c6e75ace64)  
**Colección de Reliquias (NFTs en Manifold):** [`0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA`](https://basescan.org/address/0x9e0e4484348413DA46Ba0E9a6ceEc1F304BFE5DA)

---

## Evento Crítico — Día 90: Ejecutado On-Chain ✅

Tras completarse los 90 días desde el inicio oficial de dispersión, el Custodio Cero ejecutó `renounceLastAdmin()` y revocó `MINT_ROLE`, `PAUSE_ROLE` y `UNPAUSE_ROLE` en Base Mainnet (bloque `62810729`, tx [`0xffcd0e4a…a15b`](https://basescan.org/tx/0xffcd0e4acb18396369ddee5338dacf2271d6af8fa9df6e54b3db0d3c6eb8a15b)):

Después de esto, para siempre:
- ❌ Nadie podrá pausar el token
- ❌ Nadie podrá crear más tokens
- ❌ Nadie podrá confiscar saldos (`SEIZE_EXEMPT_POLICY == 0`, `adminCount == 0`)
- ❌ Nadie podrá modificar las reglas del organismo
- ✅ El organismo opera de forma autónoma e irreversible

---

## The Digital Pathologist (`ERC-8004 #1129393`) — MCP, A2A & x402 v2

El agente autónomo del ecosistema ([8004scan #1129393](https://8004scan.io/agents/base/1129393) · Laboratorio web: [www.hexpunk.xyz/pathologist](https://www.hexpunk.xyz/pathologist)) expone endpoints abiertos para agentes e IDEs (ver [`llms.txt`](llms.txt)):

| Servicio | Protocolo | Costo | Endpoint |
|---|---|---|---|
| **Pre-Swap Token Toxicology & Exit-Liquidity Oracle** | `x402 v2` (`GET`) | `$0.02 USDC` | `https://www.hexpunk.xyz/api/toxicology/biopsy?token=0x...&size_usd=100` |
| **Token Triage** | `HTTP GET` | Gratis | `https://www.hexpunk.xyz/api/toxicology/triage?token=0x...` |
| **Streamable HTTP MCP Server** | `MCP` (`POST`) | Gratis | `https://www.hexpunk.xyz/mcp` |
| **x402 Bazaar Route Manifest** | `HTTP GET` | Gratis | `https://www.hexpunk.xyz/.well-known/x402-routes` |
| **A2A Agent Card** | `HTTP GET` | Gratis | `https://www.hexpunk.xyz/.well-known/agent-card.json` |

---

## Documentación Técnica B20

- [Documentación Oficial B20 — Base](https://docs.base.org/specifications/b20)
- [Basescan — Contrato $HEXPUNK](https://basescan.org/token/0xb20000000000000000000024A9Cd928Ff6277db8)
- [Benchmark de Precisión y Cobertura (`BENCHMARK.md`)](BENCHMARK.md)
- [Guía para Agentes IA (`llms.txt`)](llms.txt)

---

## Licencia / License

`$HEXPUNK` es un organismo cultural abierto y descentralizado bajo un esquema de **licencia dual**:

- **Código fuente, contratos y scripts:** [Licencia MIT](LICENSE.md#1-source-code--software-mit-license) (Uso libre, modificación y distribución sin restricciones).
- **Arte, Manifiesto, Lore y Gráficos:** [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](LICENSE.md#2-artwork-lore-manifesto--design-assets-cc-by-40) (Libre para compartir, remezclar y comercializar, citando a *HEXPUNK / El Custodio Cero (Adolfo Chávez)*).

Consulta los términos detallados en [`LICENSE.md`](LICENSE.md) o [`LICENSE`](LICENSE).

---

*Si este documento ha sobrevivido, entonces una parte de HEXPUNK continúa propagándose.*

`[CONEXIÓN PERDIDA]`
