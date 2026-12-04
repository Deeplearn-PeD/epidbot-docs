# Ferramentas de Priorização de Filas de Atendimento

Quatorze ferramentas que transformam uma lista de espera em uma agenda auditável e otimizada: validar os dados, medir o dano da espera, construir um índice de prioridade multicritério, alocar vagas sob restrições de equidade, agendar linhas de cuidado com múltiplas etapas, simular e comparar disciplinas de fila, fazer backtest contra o histórico, explorar os trade-offs da política e preparar o briefing para a secretaria.

**Plano:** Pro e superiores (feature `advanced_analysis`, categoria `queue_policy`). Toda ferramenta recebe caminhos de arquivos parquet e uma configuração `policy_json`, e retorna um resultado em JSON com status, KPIs, um manifesto de reprodutibilidade e artefatos para download.

**Privacidade desde a concepção (LGPD):** as ferramentas recusam identificadores diretos — nomes, datas de nascimento, endereços e CPF/CNS são rejeitados tanto pelo nome da coluna quanto pelo valor. Apenas identificadores pseudonimizados de encaminhamentos são aceitos.

**Caminho de recusa:** uma alocação que viole a tolerância de equidade *e* pior a situação de um grupo protegido em relação à ordem de chegada (first-come-first-served) é retornada como `refused`, com a auditoria anexada — ela não deve ser implantada. A resposta é rever o orçamento ou a política, nunca relaxar a tolerância.

## Fluxo de trabalho típico

```mermaid
flowchart LR
    A[validate_queue_data] --> B[estimate_waiting_hazard]
    B --> C[build_priority_index]
    C --> D[optimize_slot_allocation]
    D --> E[fairness_audit]
    E --> F[simulate_queue_policy / compare_policies]
    F --> G[backtest_policy]
    G --> H[build_policy_report]
    D -. pesos contestados .-> P[pareto_front]
```

1. `validate_queue_data` — a etapa obrigatória inicial; nada roda sobre dados inválidos
2. `estimate_waiting_hazard` — o dano da espera, por encaminhamento
3. `build_priority_index` — o escore MCDA, com análise de sensibilidade aos pesos
4. `optimize_slot_allocation` — a agenda otimizada (com `fairness_audit` anexada)
5. `simulate_queue_policy` / `compare_policies` — o que acontece sob cada disciplina
6. `backtest_policy` — avaliação offline contra o registro histórico antes da implantação
7. `build_policy_report` — o briefing reprodutível para a secretaria

Quando as partes interessadas discordam sobre os pesos, `pareto_front` mostra a superfície de trade-offs em vez de esconder uma escolha.

## Dados de entrada

Duas entradas, ambas em parquet:

- **Lista de encaminhamentos (line-list)** — uma linha por encaminhamento pendente: `referral_id` pseudonimizado, `requested_procedure_code`, `municipality_code`, `clinician_priority_class` (1–5), `max_clinically_safe_wait_days`, atributos de coorte (`age_band`, `sex`, `race_colour`, …), além dos opcionais `wait_so_far`, `severity_score`, `comorbidity_count`, `expected_health_gain`, `depends_on_referral_id` (precedência da linha de cuidado) e `harm_per_period` (risco projetado vindo de `estimate_waiting_hazard`).
- **Diretório da rede de serviços** — `facilities.parquet`, `eligibility.parquet`, `capacity.parquet` (vagas por estabelecimento/procedimento/período), o opcional `costs.parquet` (custos unitários SIGTAP) e `travel.parquet` (tempos de deslocamento município→estabelecimento).

Dados sintéticos no estilo SUS (gerados com semente determinística) para as três linhas de serviço (consultas, diagnósticos, tratamentos complexos) acompanham o kit, junto com notebooks executáveis (`docs/examples/queue_policy/` no repositório do EpiDBot).

---

## validate_queue_data

Valida a lista de encaminhamentos e a rede de serviços antes de qualquer priorização: contrato de dados (nomes/tipos de colunas), **triagem de privacidade**, qualidade (duplicatas, datas impossíveis, atributos de coorte ausentes), cobertura de capacidade e desvio das classes de prioridade em relação a um período de referência.

- Primeira etapa obrigatória — todas as outras ferramentas recusam dados inválidos.
- Reporta erros (bloqueantes), avisos (informativos) e o que foi imputado; o bloco de desvio da distribuição de classes é a salvaguarda contra o **enviesamento de prioridade** assim que a classe passa a direcionar o acesso.

```
Valide /data/public/queue/referrals.parquet contra a rede em /data/public/queue/network
```

## estimate_waiting_hazard

Estima o dano de esperar mais tempo com um modelo de sobrevivência de **riscos concorrentes** com causas específicas (Cox por evento, incidência cumulativa de Aalen–Johansen): para cada encaminhamento pendente, o dano esperado à saúde de um período adicional de espera e o de ultrapassar sua espera máxima segura.

- Treinado sobre um registro histórico de lista de espera (`waitlist.parquet`); reporta a concordância por causa.
- O `harm` alimenta o índice de prioridade e a função objetivo da alocação.

## build_priority_index

Constrói o escore de prioridade multicritério (MCDA): critérios, pesos (igual, ROC, swing, AHP com razão de consistência, amostragem de Dirichlet) e um método (soma ponderada, MAUT, TOPSIS, VIKOR, PROMETHEE).

- Todo escore vem com **análise de sensibilidade à reversão de ranking** (quão estável é o top-100 sob mudanças plausíveis de pesos) e **contribuições de Shapley** exatas por critério via `explain_priority_decision`.
- Os conjuntos de pesos são registrados com proveniência (autor, método, parâmetros) — toda execução de otimização referencia o id do seu conjunto de pesos.

## explain_priority_decision

Explica a decisão de prioridade de um encaminhamento: contribuições exatas de Shapley por critério, o contrafactual de capacidade ("quando este encaminhamento seria atendido com N vagas extras?") e as versões da política e do conjunto de pesos por trás da decisão. Feita para o ponto de atendimento e para recursos administrativos (apelos).

## optimize_slot_allocation

Otimiza a alocação de encaminhamentos a vagas (estabelecimento, período) — um MILP indexado no tempo resolvido pelo HiGHS (modelo exato por encaminhamento, modelo agrupado/agregado para filas grandes, heurística de contingência) minimizando um objetivo ponderado: tempo de espera, espera ponderada pela urgência, dano da espera, deslocamento, custo e fluxo de atendimentos (throughput).

- As restrições de equidade (razão entre a espera máxima e a mínima entre grupos protegidos) são impostas **dentro do modelo**, com restrições lazy e um reparo por trocas neutro em capacidade; o resultado traz uma `fairness_audit` automática e o **caminho de recusa**.
- Há suporte a teto de orçamento (custos SIGTAP) e a cadeias de dependência (precedência com lead times).
- Reporta KPIs por classe de prioridade (espera média/p90, cumprimento de metas), o gap de otimalidade e um manifesto de reprodutibilidade.

## fairness_audit

Audita qualquer alocação quanto à equidade entre grupos protegidos: razão de espera máx–mín, Gini, razão de cumprimento de metas (disparate impact), tabelas por grupo e cruzadas, com as tolerâncias configuradas. Roda automaticamente dentro de `optimize_slot_allocation`; também pode ser usada de forma independente sobre qualquer alocação.

## robust_allocation

Alocação robusta/estocástica sob incerteza de demanda e de faltas (no-show): programação estocástica de dois estágios e uma variante robusta mín–máx, reportando o **preço da robustez** — quanto de espera esperada a proteção custa.

## capacity_requirement

O problema inverso: as vagas mínimas por estabelecimento/procedimento/período que cumprem as metas de tempo de espera por classe a um dado nível de serviço (estimativa por filas em regime permanente + confirmação da drenagem do backlog). Use-a para transformar "precisamos atender os pacientes mais rápido" em um número de vagas por semana.

## optimize_pathway

Agenda linhas de cuidado com múltiplas etapas (exame de imagem → emissão do resultado → consulta → procedimento) com precedência e lead times: MILP exato, horizonte rolante ou a heurística de prioridade multiestágio. **Zero violações de precedência por construção** — o resultado do exame está sempre disponível antes da consulta que depende dele — verificado em 10 000 instâncias aleatorizadas. Etapas opcionais são descartadas definitivamente; uma etapa com substitutas é uma escolha, nunca um descarte.

## simulate_queue_policy

Simula a fila sob uma disciplina nomeada (`fcfs`, `static_class`, `accumulating`, `mcda`, `optimised`, `hybrid`) com chegadas estocásticas (estimadas a partir do snapshot, com um multiplicador de choque de demanda), faltas (no-show), cancelamentos, deslocamento por emergências e interrupções de capacidade.

- Reporta **esperas controláveis pela política** por classe, cumprimento de metas, utilização, horas extras, trajetória do backlog e inanição (starvation) — e lê o regime de carga (ρ incluindo o backlog) antes de recomendar uma disciplina.
- Sob sobrecarga sustentada, prioridades fortemente acumulativas inflacionam a espera de *todas* as classes; as disciplinas estática/híbrida protegem a classe mais alta.

## compare_policies

Compara as seis disciplinas frente a frente sobre demanda idêntica e semeada (replicações): uma única tabela de esperas média/mediana/p90 e cumprimento por classe, utilização, gap entre classes, proporção de meses com inanição e backlog — mais **checagens de aceitação**: o otimizado supera o FCFS para as duas classes mais altas, e a política dinâmica não entra em inanição em ≥ 95 % dos meses.

## backtest_policy

Avaliação offline contra o registro histórico da lista de espera **antes** da implantação: replay da política registrada, estimativas doubly-robust/IPW com intervalos de confiança por bootstrap quando o registro traz as propensões de designação; caso contrário, um contrafactual documentado baseado em simulação. Nunca uma estimativa pontual sem intervalo.

## pareto_front

Explora os pesos dos objetivos da política com NSGA-II e retorna o conjunto não dominado sobre quatro objetivos (espera média, custo total, gap de equidade, dano esperado), o hipervolume e os candidatos a joelho — objetivos do joelho confirmados com o resolvedor exato na fila completa. Escolha um ponto por **preferência explícita** (filtros e ordenação via `preference_json`); os pesos escolhidos realimentam o `optimize_slot_allocation`.

## build_policy_report

O briefing reprodutível para uma secretaria de saúde, em uma única execução: estado atual e regime, a comparação das seis disciplinas, uma disciplina recomendada a partir dos dados, os ganhos esperados da alocação otimizada vs FCFS, a auditoria de equidade, o envelope de sensibilidade e os riscos de implementação — em markdown com figuras.

## Pré-requisitos de governança

O [checklist de prontidão para implementação](https://github.com/Deeplearn-PeD/EpiDBot/blob/main/docs/queue-policy-readiness-checklist.md) no repositório do EpiDBot lista os pré-requisitos organizacionais (pesos aprovados em comitê com proveniência, monitoramento de enviesamento de prioridade, via de recurso/apelo, piloto em modo sombra, revisão mensal de equidade) que o software não consegue verificar. Toda execução registra as impressões digitais (fingerprints) das entradas, a versão da política, o id do conjunto de pesos, a semente e o status do resolvedor, de modo que cada decisão seja reprodutível a partir de (entradas, configuração, semente).
