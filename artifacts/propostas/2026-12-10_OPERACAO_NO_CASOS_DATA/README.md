# Proposta 2026-12-10 (revista em 2026-12-14) — Operação no Casos_Data: uma operação ou todas as do Caso, conforme o indicador

> **Situação: proposta, ainda não aplicada em `qlik/` nem validada no reload.**
> Revista em 2026-12-14 e 2026-12-15 com as respostas da área de negócio (seção "Respostas"). Não há pontos em aberto;
> falta a **medição** do crescimento da link table (seção "Medição") e a validação no reload.

## Motivo

O tra 067 liga cada linha do Casos_Data a **todas** as operações do Caso (LEFT JOIN pelo Caso). Numa tabela por operação, uma
prisão em flagrante aparece em cada operação do Caso, e a soma das linhas fica maior que o total. É o que acontece no
`prisoes_em_flagrante_*.csv` usado na planilha do MJ. Além disso, o LEFT JOIN do Palas não funcionava: casava por `%CASOSKEY`
**e** pelo `%OPERACOESKEY` já criado pelo join do SIGACrim, e nenhuma operação do Palas entrava.

## Regra (área de negócio, 2026-12-14)

Os indicadores do Casos_Data (app 076, filtro `[Tipo do Fato] = {'Casos_Data'}`) se dividem em dois grupos:

| Grupo | Indicadores | Linhas do Casos_Data | Operação |
|---|---|---|---|
| **Uma operação** | `vPrisEmFlagr`, `vPrisEmFlagrInt`, `vPrisEmFlagrExt`, `vIndiciam`, `vIndiciamEmAreaFront`, `vFlaInst`, `vFlaInstInt`, `vFlaInstExt`, `vTcoInst`, `vTcoEnce` | `Proc_Data Tipo = 'Prisão Flagrante'`; `Proc_Data Indiciamento <> 0`; `Proc_Data Flagrante Instaurado ID` preenchido; `Proc_Data TC Encerrado ID` preenchido | **Uma** por linha (tra 055). O fato, se ocorreu numa operação, ocorreu numa só. A soma por operação = total. |
| **Todas as operações do Caso** | `vIplInst`, `vIplInstInicProp`, `vIplRelat`, `vIplSoluc`, `vIplComAutIdent`, `vIplNaoCrime`, `vIplNaoSoluc`, `vReRecAtivInst`, `vReRecAtivRelat`, durações e percentuais | todas | **Todas** as do Caso (LEFT JOIN do 067, mantido). Um IPL instaurado pode servir de base a várias operações; um relatório encerra várias; um RE pode ser usado em várias. |

A mesma linha pode estar nos dois grupos (ex.: a instauração de um flagrante também é instauração de IPL). Por isso a link table
leva os **dois vínculos**, separados pelo campo novo `[Vínculo da Operação]`:

- `'Operações do Caso'`: todas as linhas do Casos_Data, uma por operação do Caso (como hoje, agora com o Palas e os RE).
- `'Operação Atribuída'`: só as linhas do grupo "uma operação", uma por `Proc_Data ID`, com a operação do tra 055.

Cada métrica do 076 filtra o seu vínculo. Sem seleção de operação, os totais não mudam.

### Operações consideradas

As do modelo (`FATO_OPERACOES`): SIGACrim (`TEMP_SIGACrimHomologadas`, todas as etapas; IPL e cada RE de `RE_SEQUESTRO`) e Palas
2022–2023 (`TEMP_Palas_Operacoes_Tratadas_2022_2023`; só IPL, sem RE nem `DT_CADASTRO`). Valem para os dois vínculos.

### Como o 055 escolhe a operação atribuída

| Ordem | Origem | Vale para | Regra |
|---|---|---|---|
| 1º | `EVENTO` | prisões em flagrante | Vínculo com um evento PF de prisão (`cd_tipo_evento_fk = 'pf'`, `cd_tipo_prisao = 'FLAGRANTE'`) do mesmo Caso (IPL), sem limite de dias. Preferência: menor diferença entre presos do evento (`Count(DISTINCT nome_cpf_preso)`) e `Proc_Data Prisão`; depois, menor diferença de dias entre a data do evento e `Proc_Data Data`; por último, menor `Proc_Data ID`. Pareamento 1:1 **em rodadas** (até 5; os eventos e as linhas que sobraram tentam de novo entre si). A linha recebe o `ID_OPERACAO` do evento se ele estiver entre as operações do modelo. |
| 2º | `PRISAO_FLAGRANTE` | flagrantes instaurados (e, portanto, `vTcoInst`) | A linha de flagrante instaurado que não é ela mesma de prisão **herda a operação da prisão em flagrante** do mesmo Caso mais próxima na data (empate: menor `Proc_Data ID`; sem limite de dias), se essa prisão tiver operação. Prisão e instauração do mesmo flagrante ficam na mesma operação. |
| 3º | `INTERVALO` | as demais linhas do grupo (indiciamentos, TC encerrados, prisões sem evento, instaurações sem prisão com operação) | Regra do 052: operação do intervalo de deflagrações do Caso que contém `Proc_Data Data`. Linha anterior à 1ª deflagração fica com a 1ª operação. Empate na mesma data: maior `DT_CADASTRO`, depois maior `ID_OPERACAO`. |
| 4º | `SEM_OPERACAO` | — | O Caso não tem operação. |
| — | `AMBIGUO` | — | O mesmo `Proc_Data ID` teria duas operações (mais de um Caso ou data na origem); fica sem operação. |

## Arquivos

| Arquivo | Destino | O que muda |
|---|---|---|
| [022_SUB_MONTAR_INTERVALOS_OPERACOES.qvs](022_SUB_MONTAR_INTERVALOS_OPERACOES.qvs) | acrescentar ao final de `qlik/tra/02_subrotinas_e_variaveis/022_SUBROTINAS.qvs` | SUB `MontarIntervalosOperacoes`: seções A2 a D do 052, parametrizadas. Sem mudança na revisão. |
| [052_ADICIONA_OPERACAO_INTERVALOS_AO_ITEM_APREENSAO.qvs](052_ADICIONA_OPERACAO_INTERVALOS_AO_ITEM_APREENSAO.qvs) | substitui `qlik/tra/05_ajustes_qvds_originais/052_...` | Chama a SUB. **Regra e resultado iguais.** Sem mudança na revisão. |
| [055_ADICIONA_OPERACAO_AO_CASOS_DATA.qvs](055_ADICIONA_OPERACAO_AO_CASOS_DATA.qvs) | novo em `qlik/tra/05_ajustes_qvds_originais/`, depois do 054 | Acrescenta `ID_OPERACAO_CASOS_DATA` e `ORIGEM_ID_OPERACAO_CASOS_DATA` à `TEMP_DIM_CASOS_DATA`. **Revisto:** alcance com flagrantes instaurados e TC encerrados; pareamento em rodadas; instauração do flagrante herda a operação da prisão; `dt_prisao` só `DD/MM/AAAA`. |
| [DIAG_MEDICAO_LINK_CASOS_DATA.qvs](DIAG_MEDICAO_LINK_CASOS_DATA.qvs) | aba **temporária** no tra **atual**, logo antes da 067 | Mede o crescimento do bloco Casos_Data **antes** de aplicar a proposta. Só lê; apaga o que cria. Ver "Medição". |
| [067_FATO_CASOS_DATA_DIM_CASOS_DATA.qvs](067_FATO_CASOS_DATA_DIM_CASOS_DATA.qvs) | substitui `qlik/tra/06_fatos/067_...` | **Revisto:** o LEFT JOIN com todas as operações do Caso volta (vínculo `'Operações do Caso'`), numa lista única SIGACrim IPL + RE + Palas, que corrige o Palas; acrescenta o vínculo `'Operação Atribuída'`. `FATO_CASOS_DATA` ganha `Proc_Data Origem da Operação`. |
| [042_TABELA_DE_LIGACAO.qvs](042_TABELA_DE_LIGACAO.qvs) | substitui `qlik/app/04_tabela_de_ligacao/042_...` | **Novo:** carrega `[Vínculo da Operação]`. |
| [076_TRECHO_FILTROS_BASE.qvs](076_TRECHO_FILTROS_BASE.qvs) | trecho de `qlik/app/07_variaveis_de_metricas/076_...` | **Novo:** filtros base com o vínculo de cada grupo e os `CALL` de `vIndiciam` e `vTcoEnce` com o filtro novo `vFCasosDataOperAtribuida`. |

O número 055 é porque o 054 já existe (`054_AJUSTE_ERRO_SINC_TEMP_SIGACRIMHOMOLOGADAS`, que cria a `TEMP_SIGACrimHomologadas`).

Opcional no app: acrescentar `,[Proc_Data Origem da Operação]` ao bloco `FATO_CASOS_DATA` do app 032 para filtrar por origem.

**Os scripts do tra e do app têm de ser aplicados juntos.** O 076 novo sem o 042 novo zera as métricas do Casos_Data (o campo não
existe); o tra novo sem o 076 novo faz cada flagrante ou indiciamento contar nos dois vínculos quando há operação selecionada.

## Efeitos esperados

**Link table:** o bloco `Casos_Data` **cresce** (antes, a revisão de 2026-12-10 o reduzia):
- `'Operações do Caso'`: as linhas de hoje, mais as operações Palas e as dos RE (`RE_SEQUESTRO`) que hoje não entram;
- `'Operação Atribuída'`: mais uma linha por `Proc_Data ID` do grupo "uma operação".

O TRACE do 067 mostra as duas quantidades.

**Métricas sem seleção de operação:** não mudam.

**Métricas com seleção de operação ou de atributo dela** (nome, `AREA_FRONTEIRA`, etapa etc.):

| Métricas | Efeito |
|---|---|
| `vPrisEmFlagr*`, `vIndiciam`, `vFlaInst*`, `vTcoInst`, `vTcoEnce` | Cada linha conta em uma única operação; a soma por operação passa a bater com o total. Casos só com operação Palas passam a ter operação. |
| `vIndiciamEmAreaFront` | Só pode cair ou ficar igual: conta os indiciamentos cuja operação **atribuída** é de fronteira (antes, bastava o Caso ter alguma operação de fronteira). É a leitura que a área de negócio confirmou ao pôr a métrica no grupo "uma operação". |
| `vIplInst`, `vIplRelat`, `vIplSoluc`, `vReRecAtiv*`, durações e percentuais | Mesma regra de hoje (todas as operações do Caso). Só podem aumentar ou ficar iguais: passam a alcançar as operações Palas e as ligadas ao Caso pelo RE. |

A decisão de 2026-10-23 sobre o join do 067 continua valendo para o vínculo `'Operações do Caso'`.

## Respostas (2026-12-14)

| Ponto | Resposta | O que mudou na proposta |
|---|---|---|
| 1. Demais indicadores sem operação | Só os indicadores do grupo "uma operação" (tabela acima) contam uma vez por operação. Os demais devem continuar ligados a todas as operações do Caso; o LEFT JOIN permanece. | Dois vínculos na link table; filtros do 076. Flagrantes instaurados e TC encerrados entraram no alcance do 055. |
| 2. Indiciamentos só pelo intervalo | Correto, não há evento PF equivalente. | — |
| 3. Palas sem RE nem `DT_CADASTRO` | Não há. | — |
| 4. Limite de dias no pareamento | Sem limite. | — |
| 5. Formato de `dt_prisao` | `DD/MM/AAAA`. | O 055 só lê esse formato (ou data numérica). |
| 6. Pareamento em duas etapas | Não ficou clara; refeita com exemplo em 2026-12-14. | Ver a linha "Rodadas" abaixo. |
| Respostas anteriores (README da 2026-12-09) | Linha anterior à 1ª deflagração fica com a 1ª operação (igual ao 052); operações SIGACrim e Palas; substituir o LEFT JOIN do 067. | Já estavam na proposta. O LEFT JOIN ficou para o grupo "todas as operações". |
| RE no vínculo "todas as operações do Caso" (2026-12-15) | Sim. | Os RE de `RE_SEQUESTRO` entram no LEFT JOIN do 067: `vReRecAtiv*` respondem à operação que usa o RE. |
| Flagrante instaurado (2026-12-15) | A instauração do flagrante herda a operação da prisão. | Origem `PRISAO_FLAGRANTE` no 055 e auditoria `AUDITORIA_HERANCA_FLAGRANTE_INSTAURADO.csv`. |
| Rodadas (2026-12-15) | Manter. | `vCdRodadasPareamento = 5`. Exemplo: E1 e E2 preferem a linha L1; L1 fica com E1; na 2ª rodada E2 fica com L2, em vez de L2 ir para o intervalo. |

## Medição do crescimento da link table

Não há número ainda: a medição precisa de um reload. O [DIAG_MEDICAO_LINK_CASOS_DATA.qvs](DIAG_MEDICAO_LINK_CASOS_DATA.qvs)
mede **no tra atual, sem aplicar a proposta**:

1. Criar uma aba temporária com o script, logo **antes** da aba 067 (usa as mesmas tabelas que o 067).
2. Reload do tra. A aba só lê e apaga o que cria; o resto do tra não muda.
3. Mandar as linhas `MEDICAO —` do log (ou o `MEDICAO_LINK_CASOS_DATA.csv` da pasta de testes). Depois, apagar a aba.

O que sai:

| Medida | Para quê |
|---|---|
| HOJE: após o join SIGACrim e após o join Palas | Total atual do bloco. Confirma o erro do Palas: "com operação Palas" deve ser 0. |
| NOVO `'Operações do Caso'`: só IPL → + RE → + Palas | Quanto cada fonte acrescenta. "Só IPL" deve ser quase igual ao HOJE (diferença só pelas operações sem IPL ou `ID_OPERACAO`). |
| NOVO `'Operação Atribuída'`, total e por grupo | Linhas acrescentadas pelo vínculo de uma operação. |
| NOVO total e crescimento (absoluto e %) | O número pedido. Para referência: o bloco tinha 1.202.265 linhas e a link table inteira 2.505.344 em 2026-10-23. |

Depois da aplicação, o TRACE do 067 (`Operações do Caso ... — Operação Atribuída ...`) deve repetir os números do NOVO.

## Aplicação

1. **tra:** acrescentar a SUB ao final do 022; substituir o 052; criar o 055 depois do 054 (os `000_MAIN.qvs` não têm
   `$(Include=...)`, então incluir a aba no app de tra depois da 054); substituir o 067.
2. **app:** substituir o 042; no 076, substituir o bloco "FILTROS BASE" e os `CALL` de `vIndiciam` e `vTcoEnce`.
3. Reload do tra e, depois, do app.

## Validação

No reload do tra:
- [ ] **052 igual ao anterior:** mesma linha `052 — itens com Caso: ... — com operação por intervalo: ...` e o mesmo
      `DIAGNOSTICO_CONFLITOS_DEFLAGRACAO.csv` (46 combinações em 2026-11-18).
- [ ] TRACE do 055: pares por rodada (`R1=... R2=...`), eventos PF de flagrante, vínculos, vínculos com operação do modelo / sem
      operação / fora do modelo, linhas no alcance por grupo e contagem por origem (EVENTO, PRISAO_FLAGRANTE, INTERVALO,
      SEM_OPERACAO, AMBIGUO). Mandar as linhas.
- [ ] `AUDITORIA_VINCULOS_CASOS_DATA_EVENTOS_PRISAO.csv`: conferir 10 vínculos (Caso, data, quantidade), a distribuição de
      `NIVEL_CONFIANCA` e quantos pares vieram de `RODADA_PAREAMENTO` > 1.
- [ ] `AUDITORIA_HERANCA_FLAGRANTE_INSTAURADO.csv`: conferir 10 instaurações (a prisão escolhida é a do mesmo flagrante?) e a
      distribuição de `DIF_DIAS` (o esperado é 0 ou 1 dia na grande maioria).
- [ ] `TEMP_CD_RESULTADO.csv`: uma linha por `Proc_Data ID`; `AMBIGUO` = 0 (ou explicar).
- [ ] TRACE do 067: `Operações do Caso` ≥ linhas `Casos_Data` de hoje (1.202.265 em 2026-10-23); `Operação Atribuída` = linhas no
      alcance do TRACE do 055.

No app:
- [ ] Sem chave sintética; `[Vínculo da Operação]` aparece na link table.
- [ ] Sem seleção: `vPrisEmFlagr`, `vIndiciam`, `vFlaInst`, `vTcoInst`, `vTcoEnce`, `vIplInst`, `vIplRelat`, `vReRecAtivInst` iguais aos de antes.
- [ ] Tabela com `NOME_OPERACAO` e `vPrisEmFlagr` (e `vIndiciam`): a soma das linhas, incluindo a linha sem operação, = total.
- [ ] Tabela com `NOME_OPERACAO` e `vIplInst`: os valores por operação iguais ou maiores que os de antes (a soma pode passar do total; é o esperado).
- [ ] Uma operação do Palas com flagrante: passa a mostrar prisões.
- [ ] `vIndiciamEmAreaFront`: menor ou igual ao de antes; anotar a diferença.

## Depois da validação

- Tabela do MJ (proposta `2026-12-09_EXPORTACAO_INDICADORES_MJ`, 0728): o bloco das prisões passa a ler da link table só as linhas
  com `[Vínculo da Operação] = 'Operação Atribuída'` e fica sem a escolha de operação própria. Dá para acrescentar os indiciamentos
  (preciso dos rótulos `grupo_indicador` / `indicador_produtividade` e da unidade de medida do MJ).
- Atualizar `docs/link_table_relacionamentos.md` e `docs/dicionario_indicadores.md` com o campo `[Vínculo da Operação]`.
