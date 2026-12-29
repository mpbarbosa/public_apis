# IBGE — Geosserviços (GeoServer: WFS e WMS)

Camadas geográficas do IBGE nos padrões OGC. É a fonte dos níveis que a API de
Malhas não tem: distritos, subdistritos, bairros, favelas, setores censitários,
terras indígenas e territórios quilombolas do Censo 2022. **Gratuita e sem
chave.** Usada em `ondeestou` (`IbgeCensusAreaClient.kt`,
`IbgeTerritoryClient.kt` e `IbgeImage.kt`).

- Servidor: <https://geoservicos.ibge.gov.br/geoserver>
- Padrões: [WFS](https://www.ogc.org/standard/wfs/) e [WMS](https://www.ogc.org/standard/wms/)

Para municípios, UFs e população, veja
[IBGE Serviço de Dados](../ibge_servico_dados/README.md).

---

## 1. Visão geral

| Serviço | Caminho | O que entrega |
|---------|---------|---------------|
| **WFS 2.0.0** | `/ows?service=WFS` | Geometria e atributos (GeoJSON) |
| **WMS 1.1.1** | `/CGMAT/wms?service=WMS` | Imagem da camada já desenhada (PNG) |

### Camadas usadas em `ondeestou`

Prefixo `CGMAT:`. Total de feições contado em 28/12/2026:

| Camada | Conteúdo | Código | Nome | Feições |
|--------|----------|--------|------|---------|
| `qg_2022_630_distrito_agreg` | Distritos | `cd_dist` (9 dígitos) | `nm_dist` | 10.698 |
| `qg_2022_640_subdistrito_agreg` | Subdistritos | `cd_subdist` (11) | `nm_subdist` | 643 |
| `qg_2022_650_bairro_agreg` | Bairros | `cd_bairro` (10) | `nm_bairro` | 17.575 |
| `qg_2022_670_fcu_agreg` | Favelas e comunidades urbanas | `cd_fcu` (11) | `nm_fcu` | 12.348 |
| `qg_2022_600_setcensitario__v02` | Setores censitários | `cd_setor` (15) | — | 468.097 |
| `qg_2022_610_terraindigena__v02` | Terras indígenas | `cd_ti` | `nm_ti` | 573 |
| `qg_2022_620_territorioquilombola__v02` | Territórios quilombolas | `cd_tq` | `nm_tq` | 495 |

As cinco primeiras têm `cd_mun` para filtrar pelo município. Os subdistritos têm
também `cd_dist`, e os setores, `cd_dist` e `cd_subdist`. As duas últimas **não têm código de município**: filtre por retângulo
(§3.3). A situação fica em `fase` (terras indígenas) e `status` (quilombolas).

As camadas com final `v00prelim` são versões preliminares.

---

## 2. Autenticação

**Nenhuma.** O documento de capacidades declara `Fees` e `AccessConstraints`
como `NONE`.

### 2.1 Configuração local

```bash
cp ibge_geosservicos/.env.example ibge_geosservicos/.env
set -a && . ./ibge_geosservicos/.env && set +a
```

---

## 3. WFS — geometria e atributos

### 3.1 `GetFeature` por código

| Parâmetro      | Exemplo | Descrição |
|----------------|---------|-----------|
| `typeNames`    | `CGMAT:qg_2022_630_distrito_agreg` | Camada |
| `outputFormat` | `application/json` | GeoJSON |
| `srsName`      | `EPSG:4326` | Sistema da resposta; sem ele, SIRGAS 2000 (EPSG:4674) |
| `propertyName` | `cd_dist,nm_dist,geom` | Só estes campos; sem `geom`, a geometria vem `null` |
| `CQL_FILTER`   | `cd_mun='3534708'` | Filtro; codifique `=` e `'` |
| `count`        | `10` | Máximo de feições |

```bash
curl -s --compressed "$IBGE_GEOSERVER_BASE/ows?service=WFS&version=2.0.0&request=GetFeature\
&typeNames=CGMAT:qg_2022_630_distrito_agreg&outputFormat=application/json&srsName=EPSG:4326\
&propertyName=cd_dist,nm_dist,geom&CQL_FILTER=cd_mun%3D%27$IBGE_GEO_MUNICIPIO%27"
```

```json
{
  "type": "FeatureCollection",
  "features": [{
    "type": "Feature",
    "id": "qg_2022_630_distrito_agreg.fid-…",
    "geometry": { "type": "Polygon", "coordinates": [[[-49.8383012, -23.06860631], "…"]] },
    "properties": { "cd_dist": "353470805", "nm_dist": "Ourinhos" },
    "bbox": [-49.9725251, -23.07325511, -49.7626598, -22.83822191]
  }],
  "totalFeatures": 1, "numberMatched": 1, "numberReturned": 1,
  "timeStamp": "2026-12-28T23:12:26.467Z",
  "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:EPSG::4326" } }
}
```

### 3.2 Contar antes de baixar

`resultType=hits` devolve só a contagem, no atributo `numberMatched` de um
**XML**. Use antes de pedir setores: São Paulo tem 27.301.

```bash
curl -s "$IBGE_GEOSERVER_BASE/ows?service=WFS&version=2.0.0&request=GetFeature\
&typeNames=CGMAT:qg_2022_600_setcensitario__v02&resultType=hits&CQL_FILTER=cd_mun%3D%273550308%27"
```

### 3.3 Por retângulo ou ponto

```bash
# Territórios quilombolas em um retângulo do Vale do Ribeira: sul,oeste,norte,leste
curl -s "$IBGE_GEOSERVER_BASE/ows?service=WFS&version=2.0.0&request=GetFeature\
&typeNames=CGMAT:qg_2022_620_territorioquilombola__v02&outputFormat=application/json\
&propertyName=cd_tq,nm_tq,status&bbox=-24.900,-48.700,-24.200,-48.000,urn:ogc:def:crs:EPSG::4674"

# Distrito que contém um ponto: latitude antes da longitude
curl -s "$IBGE_GEOSERVER_BASE/ows?service=WFS&version=2.0.0&request=GetFeature\
&typeNames=CGMAT:qg_2022_630_distrito_agreg&outputFormat=application/json\
&propertyName=cd_dist,nm_dist&CQL_FILTER=INTERSECTS(geom,POINT(-23.5614%20-46.6559))"
```

A ordem dos eixos é a maior armadilha deste serviço; veja §6, itens 1 e 2.

> **Privacidade:** consultar por ponto envia a posição ao IBGE. `ondeestou` não
> faz isso: pede as áreas pelo código do município e testa o ponto no aparelho.

### 3.4 Descobrir camadas e campos

- `request=GetCapabilities` lista as camadas.
- `request=DescribeFeatureType&typeNames=<camada>&outputFormat=application/json`
  lista os campos.

---

## 4. WMS — imagem pronta

### `GET /CGMAT/wms`

```bash
curl -s -o setores.png "$IBGE_GEOSERVER_BASE/CGMAT/wms?service=WMS&version=1.1.1&request=GetMap\
&layers=CGMAT:qg_2022_600_setcensitario__v02&styles=&format=image/png&transparent=true\
&srs=EPSG:3857&width=256&height=256&bbox=-5194000,-2701000,-5193000,-2700000"
```

O `bbox` está em metros (Web Mercator): oeste, sul, leste, norte. Em bibliotecas
como MapLibre, use `bbox={bbox-epsg-3857}` para montar uma fonte raster.

---

## 5. Limites de uso

Não encontramos limite de requisições documentado. Recomendações:

- As geometrias **não são simplificadas**. Segundo as medições registradas em
  `ondeestou`, os distritos de São Paulo somam 1,7 MB e os setores do Rio de
  Janeiro, 19 MB. Filtre, escolha campos com `propertyName` e peça compressão.
- As respostas vêm com `cache-control: private` e sem validade: guarde você
  mesmo. São dados do Censo 2022.
- No WMS, limite o zoom mínimo dos setores; a imagem de teste levou 3,6 s.

---

## 6. Comportamento observado (verificado em campo)

Verificado em 28/12/2026 com chamadas reais:

| # | Observação |
|---|------------|
| 1 | Na **entrada**, `POINT` do `CQL_FILTER` e `bbox` com `urn:ogc:def:crs:EPSG::4674` usam **latitude, longitude**. Na ordem inversa, a resposta é `200` com lista vazia, sem erro. |
| 2 | Na **saída**, o GeoJSON traz `coordinates` em longitude, latitude. O campo `bbox`, porém, veio em **latitude, longitude** quando a geometria foi omitida sem `srsName`. |
| 3 | Sem `srsName`, a resposta vem em EPSG:4674. |
| 4 | Município sem a divisão pedida (Ourinhos não tem subdistritos) devolve `200` com `features: []`. |
| 5 | WFS com camada inexistente: `400` com `ExceptionReport` em XML, mesmo pedindo JSON. |
| 6 | WMS com camada inexistente: **`200`** com um XML de erro. Confira se o `content-type` é `image/png`. |
| 7 | Os textos de erro vêm como `(details omitted)`: só `exceptionCode`/`code` e `locator` ajudam a diagnosticar. |
| 8 | O `id` da feição muda a cada consulta; use o código do IBGE como chave. |

---

*Documento validado com chamadas reais. Integração de referência: pacotes
`ibge/` e `map/` em `ondeestou`.*
