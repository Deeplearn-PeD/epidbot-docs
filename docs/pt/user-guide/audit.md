# Trilha de auditoria e verificação

Cada resposta do EpidBot carrega a trilha por trás dela: a pergunta, os
dados usados (fixados por hash de conteúdo), cada chamada de ferramenta com
seus argumentos e saída exatos, quando rodou e quem revisou. A maioria dos
produtos de IA esconde esse caminho; em saúde pública, uma resposta que
você não pode abrir é uma resposta em que não pode confiar.

Este capítulo mostra como **ler** a trilha, **verificar** que nada foi
modificado, **reexecutar** uma análise para ver se a resposta continua
válida, **exportar** tudo como um repositório Git, **revisar** — dentro do
EpidBot ou offline com nada além do Git — e **importar** uma auditoria
produzida em outro lugar.

## Abrindo a trilha

Abra qualquer sessão de conversa e clique em **Auditoria** na barra acima
da conversa. O painel de auditoria abre sobre o chat; ele é somente
leitura, então navegar por ele nunca altera a sessão.

No topo você vê:

- o **indicador de captura** — `Trilha completa` (todos os turnos
  gravados), `Trilha parcial` (algumas respostas são anteriores à trilha)
  ou `Sem trilha` (sessão antiga; só as contagens de uso de ferramentas são
  mostradas);
- uma linha de resumo — turnos, chamadas de ferramenta, conjuntos de
  dados, mensagens;
- o **hash raiz** — a impressão digital de tudo que foi gravado. Clique
  para copiar. Cada exportação, revisão e reexecução é vinculada a esse
  hash: se um único byte gravado mudar, o hash muda junto.

!!! tip
    O idioma do painel segue o idioma do seu EpidBot. Resumos e achados são
    exibidos em português, inglês, espanhol, chinês ou árabe; a evidência em
    si é sempre mostrada como foi gravada.

## O painel de avaliação

Abaixo do cabeçalho, cinco categorias resumem a saúde da trilha:

| Categoria | O que avalia |
|---|---|
| **Trilha** | Toda resposta está coberta por um turno gravado? |
| **Integridade** | Os hashes gravados ainda conferem com o conteúdo armazenado? |
| **Dados** | Algum conjunto de dados usado mudou ou desapareceu desde então? |
| **Reprodutibilidade** | O código gravado pode ser reexecutado e produz a mesma saída? |
| **Revisão** | A sessão foi revisada? A revisão está atualizada? |

Cada linha mostra um status (ok / atenção / problema) com uma explicação
em uma linha.

## Achados

Em **Achados**, o painel lista tudo que um auditor deve examinar antes de
confiar na resposta — cada item com um título e os detalhes:

- *Os dados mudaram desde o uso* / *Os dados não existem mais* — os dados
  por trás de uma resposta mudaram depois (a resposta pode continuar
  correta; a trilha nomeia o conjunto de dados e os turnos afetados);
- *A reexecução produziu saída diferente* — o código gravado foi
  reexecutado e não reproduz mais a resposta;
- *Chamadas de ferramenta que falharam*, *Resultados que o modelo nunca
  viu* — o que verificar duas vezes na resposta;
- *Conteúdo armazenado modificado*, *Cadeia de registros quebrada* —
  problemas de integridade (nunca devem aparecer; se aparecerem, trate a
  sessão como suspeita);
- *Não revisado*, *Revisão anterior a turnos mais novos*, *Revisado pelo
  autor* — o estado do aval humano.

## Evidência dos turnos

Expanda qualquer turno em **Turnos** para ver tudo por trás daquela
resposta:

- **Pergunta** e **Resposta** como gravadas;
- **Números na resposta** — cada número citado na resposta e se ele foi
  encontrado nas saídas de ferramenta daquele turno. Um número marcado
  *não encontrado em nenhuma saída (calculado pelo modelo?)* merece uma
  segunda olhada;
- **Chamadas de ferramenta** — expanda uma para ver os argumentos exatos e
  a saída que o modelo viu (e a saída completa, quando guardada);
- **Dados usados** — cada conjunto de dados com seu hash de conteúdo (md5)
  e se está inalterado, mudou ou sumiu desde o turno;
- **Modelo e ambiente** — qual modelo respondeu, versão do aplicativo,
  commit, hashes do prompt e do registro de ferramentas, imagem do sandbox.

## Verificando que nada foi modificado

A trilha é uma cadeia de hashes: cada turno lacra o anterior. O painel
confronta o conteúdo armazenado com seus hashes a cada carregamento; marque
**Re-hash do conteúdo** no cabeçalho para recalcular também o hash de cada
saída de ferramenta armazenada (mais lento, mas prova que nada foi
modificado depois do turno). Uma linha verde de **Integridade** significa
que todos os hashes conferiram.

## Reexecutando uma análise (replay)

Dentro de um turno que executou Python ou SQL, a seção **Replay** tem o
botão **Reexecutar agora**. O EpidBot reexecuta o código gravado, na ordem
gravada, no sandbox dele — em um workspace privativo, então os arquivos da
sua sessão nunca são tocados — e compara cada saída com a que o modelo viu
na época. Só o que *não pode* coincidir é normalizado (tempos de execução,
caminhos do workspace, nomes de figuras geradas); todo o resto precisa ser
idêntico.

Cada reexecução resulta em um destes estados:

| Resultado | Significado |
|---|---|
| **idêntica** | A saída coincide após a normalização — evidência de que a resposta continua válida |
| **diferente** | A saída difere; a comparação linha a linha é mostrada |
| **falhou** | A reexecução gerou um erro |
| **recusada** | As regras de segurança atuais não permitem o código gravado |
| **ignorada** | A chamada não gravou nada executável, ou o tempo da reexecução acabou |

A reexecução também informa o estado de cada conjunto de dados usado:

| Estado dos dados | Significado |
|---|---|
| **dados atuais** | O hash do arquivo ainda confere com o registro gravado |
| **versão fixada** | Os dados mudaram; a reexecução leu a cópia que uma exportação guardou |
| **dados mudaram desde então** | Sem cópia guardada; o código rodou sobre os dados de hoje — uma diferença pode vir dos dados, e os achados dizem isso |
| **dados não existem mais** | O mesmo, mas o arquivo sumiu |

As reexecuções ficam gravadas como parte da trilha: quem rodou, quando e o
que saiu — viajam junto com as exportações e alimentam a nota de
Reprodutibilidade.

!!! note
    Reexecutar consome computação, então exige **acesso de escrita** à
    sessão (veja [Sessões](sessions.md)), uma reexecução por
    usuário por vez, e somente no sandbox do servidor.

## Revisando no aplicativo

No rodapé do painel, a seção **Revisão** registra o aval humano:

1. Escolha um veredito — **Aprovado**, **Alterações solicitadas** ou
   **Rejeitado**.
2. Escreva o que foi verificado no campo de nota.
3. Clique em **Dar aval**.

O aval é registrado contra o estado exato da sessão (contagem de turnos e
hash raiz). Se novos turnos forem adicionados depois, o painel marca a
revisão com *turnos mais novos desde esta revisão* — a aprovação não se
estende silenciosamente por trabalho que ninguém revisou. Uma revisão feita
pelo próprio autor da sessão é marcada como *revisado pelo autor*.

!!! note
    A revisão no aplicativo exige **acesso de escrita** à sessão e o
    recurso **human review** (plano Team ou superior).

## Exportando como repositório Git

A seção **Exportar como repositório Git** monta um repositório
autocontido com as perguntas, as respostas, cada chamada de ferramenta, o
código executado, os conjuntos de dados por hash de conteúdo, os artefatos
e o registro de revisão — **um commit por turno**, de autoria de quem
perguntou, com a data em que o turno aconteceu. O `git log` lê como a
cronologia da análise.

Opções:

| Opção | Escolhas |
|---|---|
| **Formato** | Git bundle (um arquivo, mantém o histórico) ou Zip (só a árvore) |
| **Histórico** | Um commit por turno, ou um único commit de retrato |
| **Usuários** | Nomes reais, ou pseudônimos (`User-A`, …) |
| Caixas de seleção | Incluir os conjuntos de dados usados · Incluir saídas completas · Incluir figuras e arquivos · Incluir o prompt de sistema · Mascarar credenciais |

Exportações muito grandes descartam primeiro os dados, depois os maiores
artefatos — cada remoção aparece como um aviso no cartão da exportação.
Quando a montagem termina, **Baixar** entrega o arquivo (um `.bundle` é
clonado com `git clone x.bundle`; o zip abre em qualquer lugar).

Uma exportação pseudônima tem um hash raiz diferente do do servidor — o
servidor guarda o original junto, então os dois continuam vinculáveis.

## Verificando uma exportação offline

O repositório vem com um verificador. Nada disso exige o EpidBot:

```bash
git clone sessao-42-auditoria.bundle auditoria-42
cd auditoria-42
python3 verify.py
```

O `verify.py` recalcula o hash de cada arquivo contra o `MANIFEST.json` e
recomputa o hash raiz do manifesto. Compare esse hash com o que o EpidBot
mostra para a exportação — se conferirem, o repositório é exatamente o que
o servidor gravou, byte a byte.

Dentro dele você encontra `transcript/` (um registro humano e um completo
por turno), `evidence/tools/` (argumentos e saídas), `code/runs/` (o Python
e o SQL que rodaram), `data/` (conjuntos de dados por hash, os dados em si
quando incluídos), `artifacts/`, `environment/` (versão do aplicativo,
commit, hash do prompt), `review/`, `replay/`, `README.md`,
`MANIFEST.json` e `ro-crate-metadata.json` (um descritor RO-Crate 1.2 para
ferramentas de arquivo).

## Publicando em um arquivo Git

Uma auditoria que vive só no servidor pode ser arquivada: com uma
exportação em bundle concluída, o cartão da exportação mostra **Publicar
em** — escolha um dos repositórios remotos configurados pelo administrador
e clique em **Enviar**. O envio leva exatamente os bytes registrados para
um branch dedicado àquela exportação (`audit/session-…`), e cada tentativa
fica registrada na exportação.

Você sempre pode publicar no **seu próprio** servidor Git — clique em *Ou
envie para o seu próprio servidor Git* para receber os comandos prontos:

```bash
git clone epidbot-audit-session-42-1a2b3c4d.bundle auditoria
cd auditoria
git remote add origin <URL_DO_SEU_REPOSITORIO>
git push -u origin main --tags
```

Os remotos são configurados por um administrador (veja a [seção de
configuração](#configuracao-do-administrador)); o EpidBot nunca contata uma
URL informada por usuário.

## Revisando sem uma conta EpidBot

Um colega sem conta pode revisar direto no repositório exportado:

1. Clone o bundle e abra `review/reviews.jsonl` — o `review/REVIEW.md`
   explica o formato.
2. Acrescente uma linha JSON com o seu veredito:

   ```json
   {"verdict": "approved", "note": "Conferi o SQL contra o layout do SINAN", "reviewer": "Bia"}
   ```

   Vereditos aceitos são `approved`, `changes_requested` e `rejected`. O
   registro é **apenas incremental** — nunca edite ou remova linhas
   existentes.
3. Faça o commit (uma assinatura criptográfica é honrada, se você usar
   uma: `git commit -S`) e devolva seus commits como um bundle Git:

   ```bash
   git bundle create revisao.bundle audit/<id-da-exportacao>..main
   ```

4. Quem tem a conta EpidBot abre o painel de auditoria da sessão, clica em
   **Importar commits de revisão…** e envia o bundle.

O EpidBot só aceita commits que estendem uma exportação conhecida daquela
sessão, não tocam em nada além do registro de revisão e apenas acrescentam.
Um commit com assinatura inválida é recusado; cada revisão importada
guarda o hash do commit, o autor e o veredito da assinatura ao lado do
nome de revisor que a linha declara — então a linha do tempo mostra
exatamente quem assinou, em que condição e se a assinatura verificou.

## Importando uma auditoria de outro lugar

Recebeu uma auditoria de outro time ou de outra instância do EpidBot? Abra
**Repositórios de auditoria** no menu lateral e clique em **Importar
repositório** — um Git bundle ou o export em zip. O EpidBot verifica a
árvore inteira com a mesma regra que o `verify.py` que vem dentro aplica.

- **Verificado:** todos os arquivos conferem com seus hashes — o painel
  abre somente leitura, como a trilha de qualquer sessão.
- **Não verifica:** o repositório é *aceito e rotulado* — o painel diz
  quais arquivos foram modificados, quais faltam e quais não constam no
  manifesto. Estabelecer que um repositório foi adulterado é um
  resultado legítimo, e o EpidBot o declara claramente em vez de recusar o
  arquivo.

Nada em um repositório importado é executado ou tratado como código
confiável; as importações são privadas de quem importou (um administrador
pode abri-las, e isso é registrado), e cada usuário mantém uma quantidade
limitada — exclua as antigas na mesma página.

## Quem pode fazer o quê

| Ação | Dono | Compartilhado (escrita) | Compartilhado (leitura) | Admin |
|---|---|---|---|---|
| Ver a trilha | ✓ | ✓ | ✓ | ✓ (registrado) |
| Dar aval no aplicativo | ✓ | ✓ | — | ✓ |
| Reexecutar um turno | ✓ | ✓ | — | ✓ |
| Exportar | ✓ | ✓ | ✓ | ✓ |
| Publicar em um remoto | ✓ | ✓ | — | ✓ |
| Importar commits de revisão | ✓ | ✓ | — | ✓ |

A revisão no aplicativo, a importação de revisões e as demais ações de
revisão exigem também o recurso **human review** (plano Team ou superior).
Um admin abrindo a auditoria de outra pessoa é sempre registrado.

## Configuração do administrador

Os remotos de arquivo são configurados no `config.yaml`, sob `audit`:

```yaml
audit:
  archive_remotes:
    - name: archive
      url: https://git.example.org/health-audits/epidbot.git
      token_env: GIT_ARCHIVE_TOKEN   # o token vive no ambiente, nunca no arquivo
      auth: basic                    # ou: bearer
      # token_user: x-access-token   # usuário do basic auth (convenção GitHub/GitLab)
      # admin_only: true             # restringe este remoto a administradores
  import_max_bytes: 268435456        # maior upload de auditoria aceito (256 MiB)
  imports_max_per_user: 50           # quantas auditorias um usuário mantém
```

A credencial é lida de `token_env` no momento do envio e entregue ao Git
por variáveis de ambiente — nunca é armazenada, registrada em log ou
colocada em uma URL, e um token colado direto no YAML é descartado no
carregamento. Remotos sem `admin_only` ficam disponíveis para todo usuário
com acesso de escrita à sessão arquivada.
