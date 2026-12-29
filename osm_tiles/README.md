# OpenStreetMap — tiles raster

Imagens do mapa padrão do OpenStreetMap, em quadros de 256 px.
**Gratuitas e sem chave**, mantidas por doações e com política de uso própria
(§4). Usadas em `ondeestou` (`OsmTiles.kt`) como fundo do mapa.

- **Política de uso (leia antes de integrar):** <https://operations.osmfoundation.org/policies/tiles/>
- Atribuição: <https://www.openstreetmap.org/copyright>
- Licença dos dados: ODbL

---

## 1. Visão geral

### URL

```
https://tile.openstreetmap.org/{z}/{x}/{y}.png
```

A política exige exatamente este endereço, em HTTPS. A resposta é um PNG.

---

## 2. Autenticação

**Nenhuma.** O `User-Agent` precisa ser próprio da aplicação. Páginas web devem
enviar um `Referer` correto; apps nativos não devem enviá-lo.

### 2.1 Configuração local

```bash
cp osm_tiles/.env.example osm_tiles/.env    # ajuste o User-Agent
set -a && . ./osm_tiles/.env && set +a
```

---

## 3. Endpoint: tile

### `GET /{z}/{x}/{y}.png`

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `z` | int | Zoom, 0–19 |
| `x` | int | Coluna, de oeste para leste: 0 a 2^z − 1 |
| `y` | int | Linha, de **norte para sul**: 0 a 2^z − 1 |

A projeção é Web Mercator (EPSG:3857). De coordenada para tile, com `lat` em
radianos na segunda fórmula:

```
x = floor((lon + 180) / 360 * 2^z)
y = floor((1 - ln(tan(lat) + 1/cos(lat)) / π) / 2 * 2^z)
```

**Exemplo** (região da Avenida Paulista, zoom 16)

```bash
curl -s -A "$OSM_TILES_USER_AGENT" -o tile.png "$OSM_TILES_BASE/16/24274/37183.png"
```

### Cabeçalhos úteis da resposta

| Cabeçalho       | Uso                                                           |
|-----------------|---------------------------------------------------------------|
| `cache-control` | Validade do tile; respeite `max-age`                          |
| `etag`          | Revalidação com `If-None-Match`                               |
| `access-control-allow-origin` | `*`: pode ser lido por páginas de outros domínios |

---

## 4. Limites de uso

Resumo da [política oficial](https://operations.osmfoundation.org/policies/tiles/),
que prevalece sobre este texto:

- **Proibido** baixar em massa, pré-carregar áreas ou oferecer "salvar mapa para
  uso offline". Só os tiles da área visível, com uma pequena antecipação.
- `User-Agent` padrão de biblioteca (curl, okhttp, python-requests…) é bloqueado,
  e não se deve imitar navegador nem outro app.
- Respeitar os cabeçalhos de cache; se não for possível lê-los, guardar cada
  tile por ao menos 7 dias. Não enviar `no-cache` por padrão.
- Atribuição "© OpenStreetMap" visível sobre o mapa, sem escondê-la atrás de um
  botão.
- Sem garantia de disponibilidade: deixe a URL dos tiles configurável.

---

## 5. Comportamento observado (verificado em campo)

Verificado em 28/12/2026 com chamadas reais:

| # | Observação |
|---|------------|
| 1 | `200`, `image/png`, 256 × 256 px, 8 bits com paleta; cerca de 20 KB em área urbana. |
| 2 | Zoom **20** e índices fora da faixa (`/2/9/9.png`) devolvem **`400`**, não `404`. Limite o zoom da fonte a 19 e deixe o cliente ampliar a imagem. |
| 3 | `If-None-Match` com o `etag` recebido devolve `304` sem corpo. |
| 4 | O `max-age` recebido foi de 17.002 s (cerca de 4,7 h), com `stale-while-revalidate` e `stale-if-error` de 7 dias. |
| 5 | O cabeçalho `expires` veio com uma data **já passada** (17/12), em desacordo com o `max-age`. Dê preferência ao `cache-control`. |

---

*Documento compilado a partir da política oficial e validado com chamadas
reais. Integração de referência: `map/OsmTiles.kt` em `ondeestou`.*
