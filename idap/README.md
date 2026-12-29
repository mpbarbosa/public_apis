# Idap — alertas da Defesa Civil Nacional

Feed público dos alertas emitidos pelas Defesas Civis do Brasil, com a área
afetada em polígonos. **Gratuito e sem chave**, em Atom com
[CAP 1.2](https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html).
Usado em `ondeestou` (`IdapAlertsClient.kt`).

- Feed: <https://idapfile.mdr.gov.br/idap/api/rss/cap>
- Responsável: Secretaria Nacional de Proteção e Defesa Civil
- Documentação oficial e termos de uso: **não encontrados**

---

## 1. Visão geral

Um único endereço entrega **todos** os alertas recentes do país. Não há consulta
por município, posição ou data: o cliente baixa tudo e filtra.

> O feed não substitui os canais oficiais de alerta (SMS 40199 e Defesa Civil
> Alerta) nem os telefones 199 e 193.

---

## 2. Autenticação

**Nenhuma.**

### 2.1 Configuração local

```bash
cp idap/.env.example idap/.env
set -a && . ./idap/.env && set +a
```

---

## 3. Endpoint: feed de alertas

### `GET /idap/api/rss/cap`

```bash
curl -s -o alertas.tmp "$IDAP_FEED_URL"
```

Cada `entry` do Atom traz um `<alert>` CAP em `content`:

```xml
<feed xmlns="http://www.w3.org/2005/Atom" xmlns:dc="http://purl.org/dc/elements/1.1/">
  <title>Rss Idap</title>
  <updated>2026-12-28T23:09:17Z</updated>
  <entry>
    <title>ONDA DE CALOR</title>
    <id>206275/2026</id>
    <updated>2026-12-28T12:30:22Z</updated>
    <content type="text/xml">
      <alert xmlns="urn:oasis:names:tc:emergency:cap:1.2">
        <identifier>206275/2026</identifier>
        <sender>CENAD-SEDEC</sender>
        <sent>2026-12-28T09:30:22-03:00</sent>
        <status>Actual</status>
        <msgType>Alert</msgType>
        <scope>Public</scope>
        <info>
          <event>ONDA DE CALOR</event>
          <urgency>Expected</urgency>
          <severity>Severe</severity>
          <certainty>Possible</certainty>
          <onset>2026-12-28T09:30:22-03:00</onset>
          <expires>2026-12-28T23:55:00-03:00</expires>
          <senderName>Defesa Civil de Niterói (RJ)</senderName>
          <headline>…</headline>
          <description>…</description>
          <instruction>…</instruction>
          <area>
            <areaDesc>Niterói/RJ</areaDesc>
            <polygon>-22.985,-43.083 -22.986,-43.086 … -22.985,-43.083</polygon>
            <geocode><valueName>IBGE</valueName><value>3303302</value></geocode>
          </area>
        </info>
      </alert>
    </content>
  </entry>
</feed>
```

*(abreviado)*

### Campos do alerta

| Campo CAP | Descrição |
|-----------|-----------|
| `identifier` | `número/ano`, único no feed; use para não repetir alertas |
| `sent`, `info/onset`, `info/expires` | Emissão, início e fim, com fuso (`-03:00`) |
| `status` / `msgType` | `Actual` / `Alert` em todos os alertas vistos |
| `info/event` | Tipo de evento, em maiúsculas (`CHUVAS INTENSAS`, `INUNDAÇÕES`…) |
| `info/severity` | `Minor`, `Moderate`, `Severe`, `Extreme` |
| `info/urgency` | `Immediate`, `Expected`, `Future` |
| `info/certainty` | `Observed`, `Likely`, `Possible` |
| `info/senderName` | Defesa Civil que emitiu |
| `info/headline` | Título; **pode faltar** |
| `info/description` / `info/instruction` | Texto do alerta / o que fazer |
| `info/area/polygon` | Um ou mais polígonos: `lat,lon` separados por espaço |
| `info/area/geocode` | Código IBGE de 7 dígitos do município; **pode faltar** |

---

## 4. Como filtrar

1. Descarte os alertas com `expires` no passado.
2. Descarte `status` diferente de `Actual`.
3. Teste a posição contra os polígonos. Não dependa do `geocode`: a maioria dos
   alertas da amostra não o tinha.
4. Esteja pronto para `msgType` `Update` e `Cancel`, previstos no CAP, embora não
   tenham aparecido nas amostras.

O CAP usa `latitude,longitude`; o GeoJSON usa a ordem inversa.

---

## 5. Limites de uso

- Não há limite documentado. A resposta vem de um cache de **5 minutos**
  (`X-Feed-Cache: NGINX - 5 minutes`): consultar com mais frequência não traz
  nada novo.
- O arquivo tem vários MB e é entregue sem compressão. `ondeestou` baixa no
  máximo a cada 30 minutos e lê o XML em fluxo, sem carregá-lo inteiro na memória.
- Para muitos clientes, prefira um coletor que baixe o feed uma vez e publique
  um JSON pequeno.
- O feed cobre cerca de 12 horas. Para histórico, é preciso coletar e guardar.

---

## 6. Comportamento observado (verificado em campo)

Verificado em 28/12/2026, às 20:12 (Brasília), com uma chamada real. Os itens
marcados com ¹ vêm das medições de 19 e 22/12/2026 registradas em `ondeestou`
(`docs/alertas-defesa-civil.md`) e não foram repetidos.

| # | Observação |
|---|------------|
| 1 | O tamanho varia muito com o tempo no país: 7,5 MB com 63 alertas em 28/12, contra 29,5 MB com 226 alertas em 19/12¹. |
| 2 | A resposta não vem comprimida, mesmo com `Accept-Encoding: gzip`. |
| 3 | Não há `ETag` nem `Last-Modified`, e `If-Modified-Since` é ignorado¹: não dá para perguntar se mudou sem baixar tudo. |
| 4 | Não há `Access-Control-Allow-Origin`: uma página web de outro domínio não consegue ler o feed. |
| 5 | O `Content-Type` é `application/rss+xml`, mas o conteúdo é **Atom**. |
| 6 | **38 dos 63** alertas já tinham vencido e continuavam no feed. |
| 7 | 41 dos 63 não tinham `geocode`; todos tinham polígono. |
| 8 | 3 dos 63 não tinham `headline`. |
| 9 | Os polígonos podem ser enormes: um deles tinha 66.453 vértices (mediana de 40), e um alerta tinha 122 polígonos. Todos eram fechados. |
| 10 | O alerta mais antigo era das 09:30 e o mais recente, das 20:06. |

---

*Documento levantado com chamadas reais; o feed não tem documentação oficial
conhecida. Integração de referência: pacote `alerts/` em `ondeestou`.*
