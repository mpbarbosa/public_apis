# Overpass API — consultas ao OpenStreetMap

API de leitura do OpenStreetMap: devolve os objetos (farmácias, hospitais,
pontos de ônibus…) que atendem a um filtro de tags e de área. **Gratuita e sem
chave**, servida por instâncias independentes. Usada em `ondeestou`
(`OverpassNearbyService.kt`) para listar lugares próximos.

- Documentação e lista de instâncias: <https://wiki.openstreetmap.org/wiki/Overpass_API>
- Linguagem de consulta: <https://wiki.openstreetmap.org/wiki/Overpass_API/Overpass_QL>
- Editor interativo: <https://overpass-turbo.eu>
- Licença dos dados: ODbL (atribuição obrigatória)

---

## 1. Visão geral

A consulta é escrita em **Overpass QL** e enviada no parâmetro `data`. O mesmo
texto funciona em qualquer instância; o que muda é a cobertura, a carga e a
política de uso.

---

## 2. Autenticação e instâncias

**Nenhuma autenticação.** Identifique a aplicação no `User-Agent`.

| Instância | URL | Cobertura | Política (wiki do OSM) |
|-----------|-----|-----------|------------------------|
| **Private.coffee** | `https://overpass.private.coffee/api/interpreter` | Mundo | Sem limite de taxa; avisar antes em projetos de grande escala |
| **dresel.systems** | `https://ovp.dresel.systems/api-sa/interpreter` | **Só América do Sul** | Até 4 consultas simultâneas por IP; pede `User-Agent` ou `Referer` que identifique o app |
| overpass-api.de (FOSSGIS) | `https://overpass-api.de/api/interpreter` | Mundo | Para a comunidade OSM; uso em apps que só consomem dados é **fortemente desencorajado** |

`ondeestou` usa as duas primeiras, nessa ordem. A terceira não foi testada aqui.

### 2.1 Configuração local

```bash
cp overpass/.env.example overpass/.env
set -a && . ./overpass/.env && set +a
```

---

## 3. Endpoint: consulta

### `GET /api/interpreter?data=<consulta>`

`<consulta>` é Overpass QL codificada para URL.

**Exemplo:** farmácias a até 500 m do MASP

```bash
curl -s -G -A "$OVERPASS_USER_AGENT" "$OVERPASS_URL" --data-urlencode \
'data=[out:json][timeout:15];(node["amenity"="pharmacy"](around:500,-23.5614,-46.6559);way["amenity"="pharmacy"](around:500,-23.5614,-46.6559););out center;'
```

| Trecho | Significado |
|--------|-------------|
| `[out:json]` | Resposta em JSON (o padrão é XML) |
| `[timeout:15]` | Tempo máximo no servidor, em segundos |
| `node[…]` / `way[…]` | Pontos / linhas e polígonos com a tag |
| `(around:500,lat,lon)` | Raio em metros, **latitude primeiro** |
| `( … ; … ; )` | União dos conjuntos |
| `out center` | Inclui um ponto central em cada `way` |

```json
{
  "version": 0.6,
  "generator": "Overpass API 0.7.62.11 87bfad18",
  "osm3s": { "timestamp_osm_base": "2026-12-28T23:11:35Z", "copyright": "…" },
  "elements": [
    {
      "type": "node", "id": 4139871552,
      "lat": -23.5603700, "lon": -46.6573078,
      "tags": {
        "amenity": "pharmacy", "name": "Drogaria São Paulo",
        "addr:street": "Avenida Paulista", "addr:housenumber": "1766"
      }
    },
    {
      "type": "way", "id": 1171639710,
      "center": { "lat": -23.5620131, "lon": -46.6525207 },
      "nodes": [10886806451, "…"],
      "tags": { "amenity": "pharmacy", "name": "Drogasil", "opening_hours": "07:00-23:00" }
    }
  ]
}
```

*(resposta abreviada: 5 elementos, com mais tags)*

### Campos de resposta

| Campo                      | Tipo   | Descrição                                             |
|----------------------------|--------|-------------------------------------------------------|
| `osm3s.timestamp_osm_base` | string | Até quando os dados do OSM estão refletidos           |
| `elements[].type`          | string | `node`, `way` ou `relation`                           |
| `elements[].id`            | int    | Id no OSM (único só dentro do tipo)                   |
| `elements[].lat` / `lon`   | double | Só em `node`                                          |
| `elements[].center`        | object | `{lat, lon}`, em `way`, com `out center`              |
| `elements[].tags`          | object | Tags do OSM; nenhuma é garantida, nem `name`          |

---

## 4. Endpoint: estado da instância

### `GET /api/status`

Texto puro com o limite de taxa e as consultas em andamento. `Rate limit: 0`
significa sem limite (Private.coffee); a dresel.systems informou
`Rate limit: 4` e `4 slots available now`.

---

## 5. Limites de uso

- Siga a política de **cada** instância (§2); não há uma política comum.
- Faça uma consulta por vez e guarde os resultados. `ondeestou` reaproveita por
  60 s o resultado da mesma posição, categoria e raio.
- Tenha uma instância de reserva: a falha por excesso de carga ocorreu já no
  primeiro teste (§6, item 1).
- Troque de instância em falhas de rede, `429`, `403` e `5xx`. **Não** troque em
  `400`: a consulta está errada e falhará em todas.

---

## 6. Comportamento observado (verificado em campo)

Verificado em 28/12/2026 com chamadas reais:

| # | Observação |
|---|------------|
| 1 | A Private.coffee respondeu **`504`** a 5 de 7 chamadas feitas em poucos minutos ("server is probably too busy"), com `Retry-After: 10`. Quando atendeu, a consulta do exemplo levou 6,2 s. A dresel.systems respondeu a todas, em 2 a 3 s nessa mesma consulta. |
| 2 | Os erros vêm em **HTML**, mesmo com `[out:json]`. Verifique o status e o tipo do conteúdo antes de interpretar. |
| 3 | Consulta com erro de sintaxe: `400`, com a linha e a causa dentro do HTML. Com a instância sobrecarregada, a mesma consulta inválida recebeu `504`. |
| 4 | A dresel.systems, consultada em **Tóquio**, devolveu `200` com `elements: []`. Fora da América do Sul, lista vazia não significa "não há nada por perto". |
| 5 | Os dados da dresel.systems estavam cerca de 26 h atrasados (`timestamp_osm_base` do dia anterior); os da Private.coffee, cerca de 1 min. |
| 6 | As duas instâncias devolveram o mesmo número de resultados para a consulta do exemplo: 3 `node` e 2 `way`. |
| 7 | `way` não traz `lat`/`lon` na raiz: a coordenada está em `center`. |

---

*Documento compilado a partir da wiki do OpenStreetMap e validado com chamadas
reais. Integração de referência: `nearby/OverpassNearbyService.kt` em
`ondeestou`.*
