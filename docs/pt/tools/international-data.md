# Ferramentas de Dados Internacionais

Ferramentas para baixar dados epidemiológicos e de saúde de fontes internacionais.

## Visão Geral

O EpidBot suporta múltiplas fontes de dados internacionais além do DATASUS brasileiro:

| Fonte | Descrição | Chave API Necessária |
|-------|-----------|---------------------|
| **Mosqlimate** | Dados climáticos e epidemiológicos brasileiros | Sim |
| **OMS (WHO GHO)** | Observatório Global de Saúde da OMS | Não |
| **ECDC** | Centro Europeu de Prevenção e Controle de Doenças | Não |
| **Banco Mundial** | Indicadores globais de saúde e desenvolvimento | Não |

---

## Mosqlimate

O [Mosqlimate](https://mosqlimate.org) fornece dados epidemiológicos e climáticos brasileiros complementares, incluindo nowcasting do Infodengue e variáveis climáticas.

### Pré-requisitos

Configure sua chave API:
```bash
export MOSQLIMATE_API_KEY=sua-chave-api
```

Obtenha sua chave em: https://mosqlimate.org/profile/auth

### list_mosqlimate_sources

Lista todas as fontes de dados disponíveis no Mosqlimate.

```python
list_mosqlimate_sources(ctx: RunContext[None]) -> str
```

**Exemplo:**
```
Liste as fontes de dados disponíveis no Mosqlimate
```

**Fontes disponíveis:**

| Fonte | Descrição | Parâmetros Obrigatórios |
|-------|-----------|------------------------|
| `infodengue` | Dados epidemiológicos semanais | disease, start, end |
| `climate` | Dados climáticos diários | start, end |
| `climate_weekly` | Clima agregado semanalmente | start, end |
| `mosquito` | Dados de monitoramento ovitrampas | date_start, date_end |
| `episcanner` | Parâmetros epidêmicos | disease, uf |

### download_mosqlimate_infodengue

Baixa dados epidemiológicos do Infodengue (dengue, zika, chikungunya).

```python
download_mosqlimate_infodengue(
    ctx: RunContext[None],
    disease: str,        # "dengue", "zika", ou "chik"
    start: str,          # YYYY-MM-DD
    end: str,            # YYYY-MM-DD
    uf: Optional[str],   # Sigla do estado (ex: "RJ")
    geocode: Optional[int]  # Código IBGE do município
) -> str
```

**Exemplo:**
```
Baixe dados do Infodengue para dengue no RJ de 2023-01-01 a 2023-12-31
```

### download_mosqlimate_climate

Baixa dados climáticos diários do Copernicus ERA5.

```python
download_mosqlimate_climate(
    ctx: RunContext[None],
    start: str,
    end: str,
    uf: Optional[str],
    geocode: Optional[int]
) -> str
```

**Exemplo:**
```
Baixe dados climáticos para o estado de São Paulo de 2023-01-01 a 2023-12-31
```

### download_mosqlimate_episcanner

Baixa parâmetros epidêmicos do EpiScanner (R0, beta, gamma, etc).

```python
download_mosqlimate_episcanner(
    ctx: RunContext[None],
    disease: str,  # "dengue", "zika", "chik"
    uf: str,       # Sigla do estado
    year: Optional[int]
) -> str
```

### download_mosqlimate_vegetation

Baixa dados de índices de vegetação (NDVI/EVI) para um estado, município ou período (Pro — `data_sources_all`).

### Registro de previsões

O Mosqlimate também mantém um **registro de modelos de previsão e suas previsões**. Estas ferramentas (Pro — `data_sources_all`) permitem navegar pelos modelos registrados, publicar suas próprias previsões e avaliá-las contra dados observados:

| Ferramenta | Descrição |
|------------|-----------|
| `list_mosqlimate_models` | Lista modelos registrados (filtros: doença, categoria, nível ADM, resolução temporal, ano IMDC) |
| `list_mosqlimate_predictions` | Lista registros de previsões (filtros: modelo, doença, nível ADM, período) |
| `upload_mosqlimate_prediction` | Publica um registro de previsão (repositório, doença, commit, arquivo, nível ADM) |
| `update_mosqlimate_prediction_status` | Publica ou despublica uma previsão |
| `delete_mosqlimate_prediction` | Remove um registro de previsão |
| `score_mosqlimate_predictions` | Avalia previsões contra dados observados |

**Fluxo típico:**
```
1. "Liste os modelos Mosqlimate para dengue"       → list_mosqlimate_models
2. "Baixe as previsões do modelo X"                → list_mosqlimate_predictions
3. Treine seu próprio modelo no sandbox            → execute_python_code
4. "Publique minha previsão no Mosqlimate"         → upload_mosqlimate_prediction
5. "Avalie contra os dados observados"             → score_mosqlimate_predictions
```

### Previsão em sessão

Três ferramentas (Pro — `data_sources_all`) treinam modelos de previsão sobre os dados baixados e salvam o resultado para plotagem ou análise adicional:

| Ferramenta | Descrição |
|------------|-----------|
| `mosqlimate_lstm_forecast` | Treina uma rede neural LSTM e projeta o futuro (recomendado para séries semanais de casos) |
| `mosqlimate_arima_forecast` | Treina um modelo ARIMA de referência e projeta valores futuros |
| `mosqlimate_ensemble_forecast` | Combina previsões de vários modelos em um ensemble (mistura log ou linear) |

```
Treine uma LSTM com os casos de dengue do Rio de Janeiro e preveja 8 semanas à frente
```

Cada ferramenta de previsão retorna um `DownloadResult` — o parquet da previsão fica no diretório de dados e pode ser plotado com as [ferramentas de visualização](viz-tools.md).

---

## OMS (WHO Global Health Observatory)

Acesso a milhares de indicadores de saúde da Organização Mundial da Saúde.

### list_who_health_indicators

Lista indicadores disponíveis da OMS.

```python
list_who_health_indicators(
    ctx: RunContext[None],
    limit: int = 50
) -> str
```

### search_who_health_indicators

Busca indicadores por palavra-chave.

```python
search_who_health_indicators(
    ctx: RunContext[None],
    query: str,
    limit: int = 20
) -> str
```

**Exemplo:**
```
Busque indicadores da OMS para tuberculose
```

### download_who_health_data

Baixa dados de indicadores da OMS.

```python
download_who_health_data(
    ctx: RunContext[None],
    indicator_code: str,
    countries_json: Optional[str]  # '["BRA", "USA", "IND"]'
) -> str
```

### Disease Outbreak News (surtos)

Além dos indicadores, o EpidBot consulta os **Disease Outbreak News (DONs)** da OMS — os boletins epidemiológicos oficiais publicados para eventos agudos de saúde pública. As três ferramentas são abertas a todos os planos.

| Ferramenta | Descrição |
|------------|-----------|
| `list_who_disease_outbreaks` | Lista os boletins de surtos mais recentes da OMS |
| `search_who_outbreaks` | Busca boletins por palavra-chave (doença, país) |
| `get_who_outbreak_details` | Texto completo de um boletim, a partir da URL |

```
Quais surtos a OMS reportou recentemente?
```
```
Busque boletins da OMS sobre cólera
```

`get_who_outbreak_details` retorna o conteúdo estruturado do boletim — detalhes do evento, contagem de casos, avaliação de risco e recomendações da OMS.

---

## ECDC (Centro Europeu de CDC)

Acesso a dados europeus de vigilância de doenças infecciosas.

### list_ecdc_datasets_tool

Lista datasets ECDC disponíveis.

```python
list_ecdc_datasets_tool(ctx: RunContext[None]) -> str
```

### download_ecdc_data

Baixa dados de vigilância do ECDC.

```python
download_ecdc_data(
    ctx: RunContext[None],
    dataset_name: str,
    countries_json: Optional[str],  # '["DE", "FR", "IT"]'
    year: Optional[int]
) -> str
```

---

## Banco Mundial

Acesso a indicadores globais de saúde, população e desenvolvimento.

### search_wb_indicators_tool

Busca indicadores do Banco Mundial.

```python
search_wb_indicators_tool(
    ctx: RunContext[None],
    query: str,
    limit: int = 20
) -> str
```

### download_wb_indicator_data

Baixa dados de indicadores do Banco Mundial.

```python
download_wb_indicator_data(
    ctx: RunContext[None],
    indicator_code: str,
    countries_json: Optional[str],
    start_year: Optional[int],
    end_year: Optional[int]
) -> str
```

---

## UN Data

O [UN System Data Commons](https://unstats.un.org/unsd/datacommons/) expõe indicadores estatísticos de ODS e temas correlatos para países e geografias supranacionais (continentes, regiões da ONU, agrupamentos como "Small Island Developing States"). As oito ferramentas `undata_*` são Pro (`data_sources_all`); não há dados subnacionais nesta instância.

O fluxo típico é **buscar → inspecionar metadados → recuperar observações** — `undata_variable_metadata` qualifica os candidatos (definições, cobertura, facetas) antes de qualquer recuperação, evitando resultados vazios.

### Busca e descoberta

| Ferramenta | Descrição |
|------------|-----------|
| `undata_search_indicators` | Busca indicadores por conceito (demografia, saúde, economia, meio ambiente, ODS) |
| `undata_search_child_indicators` | Busca indicadores com dados para os países de uma região/agrupamento |
| `undata_variable_metadata` | Inspeciona candidatos: definições, fontes, cobertura temporal, facetas (unidade/período), cobertura por local |
| `undata_series_family` | Lista os slices irmãos (quebras por idade/sexo/urbanização) da família de séries de um indicador |
| `undata_place_groupings` | Quais agrupamentos contêm um local e quais países um agrupamento contém |

### Recuperação

| Ferramenta | Descrição |
|------------|-----------|
| `undata_observations` | Série temporal de uma variável em um local (`date="latest"` ou intervalo) |
| `undata_child_observations` | Uma variável em todos os países de uma região/agrupamento da ONU — a base para comparações entre países |
| `undata_multi_entity_observations` | Dados de relacionamento multi-entidade (doador/recipient) — reserva: nesta instância os dados de relacionamento são publicados como variáveis de local único |

```
Busque indicadores da ONU sobre densidade de força de trabalho em saúde
```
```
Compare a densidade de médicos entre os países da América do Sul
```
```
Quais agrupamentos contêm o Brasil?
```

Identificadores de locais e variáveis são **DCIDs** do Data Commons (ex.: `country/BRA`); as ferramentas de busca e metadados os retornam e as de recuperação os aceitam diretamente.

---

## Dados de Vigilância Prontos para Uso (epidatasets)

Trinta e duas ferramentas sobre a biblioteca [epidatasets](https://github.com/fccoelho/epidemiological-datasets): extratos de vigilância curados que baixam direto para parquet — sem chave de API, gravação atômica, catalogados como qualquer outro dataset. A SRAG brasileira está aberta a **todos os planos**; as demais fontes exigem **Pro** (`data_sources_all`).

| Fonte (ferramentas) | Cobertura | Plano |
|---|---|---|
| `list_srag_resources`, `resolve_srag_municipality`, `download_srag_data`, `download_srag_weekly_counts` | Brasil — SRAG/Sivep-Gripe (síndrome respiratória aguda grave), dados por linha e agregados semanais | todos |
| `list_opendengue_countries`, `download_opendengue_country_data`, `download_opendengue_global_data`, `download_opendengue_timeseries` | OpenDengue — contagens de casos de dengue para mais de 40 países | Pro |
| `list_swiss_bag_topics`, `list_swiss_bag_sets`, `list_swiss_bag_cantons`, `download_swiss_bag_data` | Suíça — Painel de Doenças Infecciosas do BAG (26 cantões) | Pro |
| `list_japan_idwr_diseases`, `download_japan_idwr_week`, `download_japan_idwr_disease_series` | Japão — IDWR, doenças de notificação semanal | Pro |
| `list_hk_chp_datasets`, `download_hk_chp_data` | Hong Kong — datasets de vigilância do CHP | Pro |
| `search_china_cdc_articles`, `download_china_cdc_report`, `list_china_cdc_sentinel_reports`, `download_china_cdc_sentinel_surveillance`, `download_china_cdc_sentinel_ili`, `download_china_cdc_notifiable_diseases` | China — artigos do CDC Weekly, vigilância sentinela respiratória, ILI, doenças de notificação compulsória | Pro |
| `list_singapore_moh_diseases`, `download_singapore_moh_cases`, `get_singapore_moh_summary`, `download_singapore_dengue_clusters`, `get_singapore_dengue_cluster_summary`, `download_singapore_dengue_weekly_cases`, `download_singapore_breeding_habitats` | Singapura — boletim semanal do MOH e clusters de dengue do NEA | Pro |
| `list_malaysia_moh_datasets`, `download_malaysia_moh_data` | Malásia — dados abertos do MOH (COVID-19, imunização, …) | Pro |

Toda ferramenta `download_*` grava um parquet validado atomicamente no diretório de dados e o registra no catálogo, de modo que as ferramentas usuais de consulta/plotagem/análise funcionam sobre ele imediatamente. Fontes cuja API oficial sabidamente falha nunca são silenciosamente substituídas por dados amostrais sintéticos.

```
Compare a dinâmica da dengue no Brasil, em Singapura e na Malásia em 2024
```
→ `download_srag_weekly_counts` (Brasil), `download_singapore_dengue_weekly_cases`, `download_malaysia_moh_data` e, depois, um gráfico comparativo.

---

## Armazenamento de Dados

Todos os dados baixados são armazenados em formato parquet:

| Fonte | Caminho de Armazenamento |
|--------|--------------|
| Mosqlimate | `~/pysus/mosqlimate/` |
| OMS | `~/pysus/who/` |
| ECDC | `~/pysus/ecdc/` |
| Banco Mundial | `~/pysus/worldbank/` |

Use `list_available_datasets` para ver todos os arquivos baixados.
