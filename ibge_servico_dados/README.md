# IBGE — Serviço de Dados

APIs públicas do IBGE. Este documento cobre as três usadas em `ondeestou`:
**Localidades** (divisão territorial), **Malhas** (contornos e área) e
**Agregados** (tabelas do SIDRA, como população). **Gratuitas e sem chave.**

- Documentação: <https://servicodados.ibge.gov.br/api/docs>
- Tabelas do SIDRA: <https://sidra.ibge.gov.br>

Para distritos, bairros, favelas e setores censitários com contorno, veja
[IBGE Geosserviços](../ibge_geosservicos/README.md).

---

## 1. Visão geral

| API | Caminho | O que entrega |
|-----|---------|---------------|
| **Localidades** | `/v1/localidades` | Municípios, UFs, regiões e seus códigos |
| **Malhas** | `/v3/malhas`, `/v4/malhas` | Contornos (GeoJSON, TopoJSON, SVG) e metadados (área, centroide) |
| **Agregados** | `/v3/agregados` | Dados das tabelas do SIDRA |

### URL base

```
https://servicodados.ibge.gov.br/api
```

### Códigos do IBGE

| Nível | Dígitos | Exemplo |
|-------|---------|---------|
| Grande região | 1 | `3` (Sudeste) |
| UF | 2 | `35` (SP) |
| Região intermediária / mesorregião | 4 | `3501` / `3515` |
| Microrregião | 5 | `35061` |
| Região imediata | 6 | `350001` |
| Município | 7 | `3550308` (São Paulo) |

---

## 2. Autenticação

**Nenhuma.** As APIs enviam `Access-Control-Allow-Origin: *` e podem ser
chamadas direto do navegador.

### 2.1 Configuração local

```bash
cp ibge_servico_dados/.env.example ibge_servico_dados/.env
set -a && . ./ibge_servico_dados/.env && set +a
```

---

## 3. Localidades

| Endpoint | Uso |
|----------|-----|
| `GET /v1/localidades/estados/{UF}/municipios` | Municípios de uma UF; aceita a sigla (`SP`) |
| `GET /v1/localidades/municipios/{código}` | Um município |
| `GET /v1/localidades/regioes-metropolitanas` | Regiões metropolitanas do país, com seus municípios |

```bash
curl -s --compressed "$IBGE_API_BASE/v1/localidades/municipios/$IBGE_MUNICIPIO"
```

```json
{
  "id": 3550308,
  "nome": "São Paulo",
  "microrregiao": {
    "id": 35061, "nome": "São Paulo",
    "mesorregiao": {
      "id": 3515, "nome": "Metropolitana de São Paulo",
      "UF": { "id": 35, "sigla": "SP", "nome": "São Paulo",
              "regiao": { "id": 3, "sigla": "SE", "nome": "Sudeste" } }
    }
  },
  "regiao-imediata": {
    "id": 350001, "nome": "São Paulo",
    "regiao-intermediaria": { "id": 3501, "nome": "São Paulo", "UF": { "…": "…" } }
  }
}
```

Para achar o código pelo nome, baixe a lista da UF e compare localmente (§7,
item 1).

---

## 4. Malhas

### 4.1 `GET /{versão}/malhas/{nível}/{código}`

| Parâmetro   | Valores | Observação |
|-------------|---------|------------|
| `formato`   | `application/vnd.geo+json`, `application/json` (TopoJSON) | Sem ele, a resposta é **SVG** |
| `qualidade` | `minima`, `intermediaria`, `maxima` | Grau de simplificação do contorno |

O `+` de `geo+json` deve ir codificado como `%2B`.

| Nível | v3 | v4 |
|-------|----|----|
| `municipios`, `estados`, `regioes`, `regioes-imediatas`, `regioes-intermediarias` | sim¹ | sim |
| `mesorregioes`, `microrregioes` | sim | **não** (`404`) |

¹ Na v3 foram testados só `municipios` e `regioes`.

```bash
curl -s "$IBGE_API_BASE/v4/malhas/municipios/$IBGE_MUNICIPIO?formato=application/vnd.geo%2Bjson&qualidade=intermediaria"
```

A resposta é uma `FeatureCollection` com coordenadas em `[longitude, latitude]`.
Os contornos são simplificados: servem para desenhar, não para decidir de que
lado da divisa está um ponto.

### 4.2 `GET /v3/malhas/municipios/{código}/metadados`

```json
[{
  "id": "3550308",
  "nivel-geografico": "município",
  "centroide": { "longitude": -46.6481, "latitude": -23.6501 },
  "regiao-limitrofe": [
    { "longitude": -46.8262, "latitude": -23.3563 },
    { "longitude": -46.3651, "latitude": -24.0084 }
  ],
  "area": { "dimensao": "1521.202",
            "unidade": { "id": "km2", "nome": "Quilômetros quadrados" } }
}]
```

`area.dimensao` é uma **string** com ponto decimal.

---

## 5. Agregados (SIDRA)

### `GET /v3/agregados/{tabela}/periodos/{período}/variaveis/{variável}`

| Parâmetro       | Exemplo | Descrição |
|-----------------|---------|-----------|
| `{período}`     | `2022`, `-1` | Ano, ou `-1` para o último disponível |
| `localidades`   | `N6[3550308]` | Nível e códigos; `[all]` traz todos; `\|` separa níveis |
| `classificacao` | `1[6795]` | Classificação e categoria |

Codifique `[`, `]` e `|` como `%5B`, `%5D` e `%7C`. Níveis podem ser aninhados:
`N10[N6[3106200]]` são os distritos do município 3106200.

### Tabelas usadas em `ondeestou`

| Tabela | Variável | Níveis | Conteúdo |
|--------|----------|--------|----------|
| `6579` | `9324` | `N6` | População residente estimada, anual |
| `9923` | `93` (`classificacao=1[6795]`) | `N6`, `N10` distrito, `N11` subdistrito, `N102` bairro | População no Censo 2022 |
| `9719` | `576` | `N125` terra indígena por UF | Moradores de terras indígenas, Censo 2022 |
| `9723` | `6559` | `N1145` território quilombola | Moradores de territórios quilombolas, Censo 2022 |

```bash
curl -s "$IBGE_API_BASE/v3/agregados/6579/periodos/-1/variaveis/9324?localidades=N6%5B$IBGE_MUNICIPIO%5D"
```

```json
[{
  "id": "9324",
  "variavel": "População residente estimada",
  "unidade": "Pessoas",
  "resultados": [{
    "classificacoes": [],
    "series": [{
      "localidade": { "id": "3550308",
                      "nivel": { "id": "N6", "nome": "Município" },
                      "nome": "São Paulo (SP)" },
      "serie": { "2026": "11911337" }
    }]
  }]
}]
```

Os valores de `serie` são **strings**. O SIDRA usa `-` para zero e `X` ou `...`
para dado omitido ou indisponível; converta com cuidado.

Metadados: `GET /v3/agregados/{tabela}/metadados` (variáveis, níveis e
classificações) e `GET /v3/agregados/{tabela}/periodos` (períodos e data de
modificação).

---

## 6. Limites de uso

Não encontramos limite de requisições documentado. A página de documentação das
Malhas recusou a leitura automatizada (`403`), então o que está aqui sobre ela
vem das chamadas reais e da integração de referência.

Validade de cache informada pelas respostas:

| API | `cache-control` |
|-----|-----------------|
| Localidades | `max-age=2592000` (30 dias) |
| Malhas | `max-age=604800` (7 dias) |
| Agregados | até 23:59:59 UTC do dia, na chamada observada |

Peça compressão: a lista de municípios de SP cai de 284 KB para 14 KB.

---

## 7. Comportamento observado (verificado em campo)

Verificado em 28/12/2026 com chamadas reais:

| # | Observação |
|---|------------|
| 1 | `/v1/localidades/municipios?nome=Ourinhos` **ignora `nome`** e devolve os 5.571 municípios (2,4 MB). |
| 2 | Código ou UF inexistente em Localidades devolve `200` com `[]`, não `404`. Quando o município existe, a mesma rota devolve um **objeto**, não uma lista. |
| 3 | Código inexistente em Malhas ou Agregados devolve **`500`** (`Internal server error`). Um `500` pode ser erro do cliente; não insista indefinidamente. |
| 4 | Valor inválido de `qualidade` devolve `400`, com mensagem clara em português. |
| 5 | `mesorregioes` e `microrregioes` só existem na v3 de Malhas; na v4, `404` com corpo vazio. |
| 6 | `formato=application/json` devolve **TopoJSON**, que não tem `features`. Para GeoJSON, use `application/vnd.geo+json`. |
| 7 | Boa Esperança do Norte (MT) vem com `microrregiao: null`. Obtenha a UF por `regiao-imediata` nesse caso. |
| 8 | O `id` é número em Localidades (municípios) e string em Malhas, Agregados e regiões metropolitanas. |
| 9 | As 90 regiões metropolitanas somam 1.468 entradas de município, com repetições: há municípios em mais de uma região ou listados mais de uma vez na mesma. |
| 10 | Na tabela `9719`, a terra indígena aparece uma vez por UF: some as linhas para obter o total. São 602 linhas e 689.532 pessoas. A `9723` tem 495 linhas e 203.574 pessoas. |
| 11 | A estimativa e o Censo não são comparáveis diretamente: São Paulo tem 11.911.337 (estimativa de 2026) e 11.451.999 (Censo 2022). Informe sempre a fonte e o ano. |

---

*Documento validado com chamadas reais. Integração de referência: pacote
`ibge/` em `ondeestou`.*
