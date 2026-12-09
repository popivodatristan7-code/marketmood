# MarketMood

Slovenska stran s tečaji, razpoloženjem trga in novicami za Bitcoin, Ethereum, Solano, XRP, PEPE, zlato (€/g) in delnico NVIDIA.

- `index.html` – stran. Kripto tečaji, podatki o trgu in indeks strahu in pohlepa se naložijo v živo (CoinGecko, alternative.me).
- `data.json` – vse, kar se spreminja: novice, objave, NVIDIA, napovednik dogodka in rezervni tečaji. Posodablja se trikrat na dan (pred 08:00, 15:00 in 20:00).
- Netlify ob vsaki spremembi v tej veji samodejno objavi stran.

## Oblika data.json

| Polje | Pomen |
|---|---|
| `updated` | čas posodobitve (ISO, Europe/Ljubljana) |
| `snapshot` | besedilo, kdaj so bili zajeti rezervni tečaji |
| `assets[]` | `id` (bitcoin, ethereum, solana, nvidia, ripple, pepe, pax-gold), `p` cena (€; NVIDIA v $; zlato v € na gram), `d` % 24 ur (NVIDIA: današnji dan), `w` % 7 dni |
| `market` | `cap` in `vol` v $, `chg` % 24 ur, `dom` delež BTC v %, `note` vir in čas |
| `fearGreed[]` | zadnjih 30 vrednosti indeksa, najstarejša prva |
| `event` | `label`, `title`, `text` – en pomemben dogodek dneva |
| `nvidia` | `title`, `note`, `history` [[datum, zaključni tečaj $], …] ~1 mesec, `range` [52-tedenski min, max], `cap`, `why` [odstavki], `sources` [{name, url}] |
| `newsDate` | npr. »Današnje novice, 10. decembra, z viri.« |
| `news[]` | `k` [id-ji sredstev], `cat`, `h` naslov, `x` povzetek, `src`, `url` (https) |
| `posts[]` | `t` čas (08:00/15:00/20:00), `k`, `h`, `o` [optimisti], `p` [pesimisti], `m` »Kaj to pomeni za vlagatelje« |

Stran ne daje priporočil za nakup ali prodajo.
