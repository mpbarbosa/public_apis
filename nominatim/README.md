# Nominatim — geocodificação reversa do OpenStreetMap

Converte coordenadas em endereço a partir dos dados do OpenStreetMap.
**Gratuita e sem chave**, com uma política de uso rígida (§5). Usada em
`ondeestou` (`NominatimReverseGeocoder.kt`) para obter o endereço da posição.

- Site oficial: <https://nominatim.org>
- Documentação do `/reverse`: <https://nominatim.org/release-docs/latest/api/Reverse/>
- **Política de uso (leia antes de integrar):** <https://operations.osmfoundation.org/policies/nominatim/>
- Licença dos dados: ODbL 1.0 (atribuição obrigatória)

---

## 1. Visão geral

Este documento cobre a geocodificação **reversa** (coordenada → endereço) na
instância pública da OpenStreetMap Foundation. A busca por texto (`/search`)
existe, mas não foi levantada aqui.

### URL base

```
https://nominatim.openstreetmap.org
```

Somente `GET`. O formato padrão do `/reverse` é **XML**; peça JSON com
`format=json`.

---

## 2. Autenticação

**Nenhuma.** É obrigatório, porém, identificar a aplicação por um `User-Agent`
próprio ou um `Referer` válido. O `User-Agent` padrão da biblioteca HTTP não
serve.

### 2.1 Configuração local

```bash
cp nominatim/.env.example nominatim/.env    # ajuste o User-Agent
set -a && . ./nominatim/.env && set +a
```

---

## 3. Endpoint: geocodificação reversa

### `GET /reverse`

| Parâmetro         | Tipo   | Obrigatório | Descrição                                                     |
|-------------------|--------|-------------|---------------------------------------------------------------|
| `lat` / `lon`     | float  | sim         | Coordenada WGS 84, em graus decimais                          |
| `format`          | string | não         | `xml` (padrão), `json`, `jsonv2`, `geojson` ou `geocodejson`  |
| `zoom`            | int    | não         | Nível de detalhe, 0–18 (padrão 18); ver tabela abaixo         |
| `addressdetails`  | 0/1    | não         | Endereço decomposto em `address` (padrão 1)                   |
| `namedetails`     | 0/1    | não         | Todos os nomes do lugar, por idioma (padrão 0)                |
| `extratags`       | 0/1    | não         | Tags extras do OSM (padrão 0)                                 |
| `layer`           | string | não         | `address`, `poi`, `railway`, `natural`, `manmade` (padrão `address,poi`) |
| `accept-language` | string | não         | Idioma dos nomes; tem o mesmo efeito do cabeçalho `Accept-Language` |

| `zoom` | Detalhe | `zoom` | Detalhe |
|--------|---------|--------|---------|
| 3  | País                | 14 | Vizinhança (*neighbourhood*) |
| 5  | Estado              | 15 | Qualquer povoado |
| 8  | Condado (*county*)  | 16 | Ruas principais |
| 10 | Cidade              | 17 | Ruas principais e menores |
| 12 | Vila / distrito     | 18 | Edificação |
| 13 | Povoado / bairro    |    | |

**Exemplo** (MASP, Avenida Paulista)

```bash
curl -s -A "$NOMINATIM_USER_AGENT" -H "Accept-Language: pt-BR" \
  "$NOMINATIM_BASE/reverse?format=json&lat=-23.5614&lon=-46.6559&zoom=18&addressdetails=1"
```

```json
{
  "place_id": 8880295,
  "licence": "Data © OpenStreetMap contributors, ODbL 1.0. http://osm.org/copyright",
  "osm_type": "way",
  "osm_id": 1370081491,
  "lat": "-23.5614984",
  "lon": "-46.6559642",
  "class": "tourism",
  "type": "museum",
  "place_rank": 30,
  "importance": 0.49824399872943365,
  "addresstype": "tourism",
  "name": "Museu de Arte de São Paulo",
  "display_name": "Museu de Arte de São Paulo, 1578, Avenida Paulista, Morro dos Ingleses, Bela Vista, São Paulo, Região Sudeste, 01310-200, Brasil",
  "address": {
    "tourism": "Museu de Arte de São Paulo",
    "house_number": "1578",
    "road": "Avenida Paulista",
    "suburb": "Morro dos Ingleses",
    "city": "São Paulo",
    "state": "São Paulo",
    "ISO3166-2-lvl4": "BR-SP",
    "region": "Região Sudeste",
    "postcode": "01310-200",
    "country": "Brasil",
    "country_code": "br"
  },
  "boundingbox": ["-23.5618180", "-23.5611789", "-46.6563185", "-46.6556098"]
}
```

### Campos de resposta

| Campo                 | Tipo   | Descrição                                                    |
|-----------------------|--------|--------------------------------------------------------------|
| `osm_type` / `osm_id` | string / int | Objeto do OSM encontrado (`node`, `way` ou `relation`) |
| `lat` / `lon`         | string | Coordenada **do objeto encontrado**, não a solicitada        |
| `class` / `type`      | string | Tag principal do objeto                                      |
| `addresstype`         | string | Chave de `address` que corresponde ao objeto                 |
| `display_name`        | string | Endereço completo em uma linha                               |
| `address`             | object | Endereço decomposto; as chaves **variam com o lugar**        |
| `address.ISO3166-2-lvl4` | string | Código ISO da UF (`BR-SP`), mais seguro que `state` para obter a sigla |
| `namedetails`         | object | Nomes por idioma (`name`, `name:pt`, `name:ja`…), com `namedetails=1` |
| `boundingbox`         | array  | `[sul, norte, oeste, leste]`, em strings                     |

---

## 4. Endpoint: estado do serviço

### `GET /status?format=json`

```json
{
  "status": 0,
  "message": "OK",
  "data_updated": "2026-12-28T22:58:21+00:00",
  "software_version": "5.3.0",
  "database_version": "5.3.99-5"
}
```

---

## 5. Limites de uso

Resumo da [política oficial](https://operations.osmfoundation.org/policies/nominatim/),
que prevalece sobre este texto:

- **No máximo 1 requisição por segundo por aplicação**, somando todos os
  usuários dela. `ondeestou` usa um único cliente, com 1,1 s entre chamadas.
- Guardar resultados em cache; repetir a mesma consulta pode levar a bloqueio.
- Geocodificação em lote: uma só thread, em uma só máquina. Scripts que rodam
  por mais de um dia, ou em intervalos regulares, ficam em 4 requisições por
  minuto.
- **Proibido:** autocompletar, consultas sistemáticas (grade de coordenadas,
  listas de CEPs), raspar as páginas de detalhe e revender resultados.
- Consultas periódicas feitas por apps são desencorajadas; a política sugere um
  proxy com cache.
- Atribuição ao OpenStreetMap visível.

Para volumes maiores: instância própria ou um provedor comercial.

---

## 6. Comportamento observado (verificado em campo)

Verificado em 28/12/2026 com chamadas reais:

| # | Observação |
|---|------------|
| 1 | Ponto sem endereço (oceano) devolve **`200`** com `{"error":"Unable to geocode"}`. O status HTTP não basta para detectar a falha. |
| 2 | Parâmetro não numérico devolve `400`, e aí `error` é um **objeto** (`{"code":400,"message":"…"}`), não uma string como no item 1. |
| 3 | Latitude fora da faixa (`lat=-100`) não é rejeitada: `200` com "Unable to geocode". |
| 4 | Sem `format`, a resposta é XML (`text/xml`). |
| 5 | Sem `Accept-Language`, os nomes vêm no idioma local: um ponto em Tóquio volta em japonês. |
| 6 | `lat`, `lon` e `boundingbox` são **strings**. |
| 7 | Na Avenida Paulista, `suburb` veio "Morro dos Ingleses", enquanto `display_name` também cita "Bela Vista", que não aparece em `address`. Não presuma que `suburb` é o bairro ou distrito oficial. |
| 8 | `region` traz a grande região ("Região Sudeste"), não a região metropolitana. |
| 9 | O mesmo pedido voltou com `place_id` diferente em outra chamada (8880295 e 8969701), para o mesmo objeto. Para identificar o lugar, guarde `osm_type` + `osm_id`, nunca `place_id`. |

---

*Documento compilado a partir da documentação e da política de uso oficiais e
validado com chamadas reais. Integração de referência:
`address/NominatimReverseGeocoder.kt` em `ondeestou`.*
