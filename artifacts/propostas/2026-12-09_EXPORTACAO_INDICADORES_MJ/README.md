# Proposta: tabela `INDICADORES_MJ` gerada no tra, exportada em QVD/CSV e mostrada no app (2026-12-09)

> **Situação: proposta, ainda não aplicada em `qlik/` nem validada no reload.**
>
> **2026-12-16: retomada.** A proposta 2026-12-10 (operação no Casos_Data) foi **abandonada**: os números não bateram e o prazo do
> relatório é hoje. O 0728 continua escolhendo sozinho uma operação por prisão em flagrante (diferença 4) e não depende do tra
> 055/067 da 2026-12-10. Para eliminar duplicidades, a SUB `MJDeduplica` força uma linha por operação, por evento de prisão e por
> apreensão, na link table e nos fatos antes de cada JOIN. No reload, as linhas `INDICADORES_MJ: DUPLICIDADE ...` mostram quantas
> linhas repetidas saíram de cada tabela. Se algum número for maior que 0, a duplicidade estava ali.
>
> **2026-12-17: questionamentos do MJ** (data da Operação Miragem, linhas "repetidas", "Polícia Judiciária – Outros").
> - **Colunas novas `IPL_ANONIMIZADO` e `ID_ITEM_ANONIMIZADO`**, no fim da tabela. Com elas, o MJ vê que linhas iguais são itens
>   diferentes. Veja "Anonimização" abaixo.
> - **Operações do Caso = IPL + cada RE de `RE_SEQUESTRO`** (SIGACrim), como no 052. Prisões em flagrante: a quantidade continua sendo
>   `[Proc_Data Prisão]` do `FATO_CASOS_DATA`; muda só a escolha da operação, entre as operações do Caso pelo IPL **ou pelo RE**
>   (antes, só as que o 067 ligava pelo IPL).
> - **Drogas: uma linha por item** (antes, soma por operação, Caso, data e material). As somas não mudam.
> - **Diagnóstico interno `DIAG_MJ_LINHAS_SEM_OPERACAO.csv`** (pasta `vCaminhoTransformadosV3`, do NGE; **não enviar ao MJ**: tem o Caso e o
>   item em claro). Uma linha por prisão ou apreensão sem operação (descapitalização só pelo `Total_Descapitalização`). Colunas
>   `[Caso tem operação]` (`IPL`, `RE`, `IPL e RE` ou `Não`) e `[Operações do Caso]` (ID, vínculo e data de deflagração).
>   - `Não`: atividade fora de operação. É o que se responde ao MJ.
>   - Os outros valores indicam linha que poderia ter operação: conferir o cadastro, ou a data (prisão/apreensão com operação no Caso fica sem
>     operação no 0728 só se a operação não tiver data de deflagração).
>
> **2026-12-14 (superado em 2026-12-16):** as respostas da seção "Mudança de lógica" (fim deste arquivo) e as regras da área de negócio foram levadas para a
> proposta [2026-12-10_OPERACAO_NO_CASOS_DATA](../2026-12-10_OPERACAO_NO_CASOS_DATA/README.md). Lá, prisões em flagrante e
> indiciamentos recebem uma operação no tra (vínculo `'Operação Atribuída'` na link table). Depois que ela for validada, o bloco 3
> do 0728 (prisões em flagrante) passa a ler só esse vínculo e perde a escolha de operação própria (diferença 4 e pergunta 2 abaixo).
> As perguntas em aberto 1, 3, 4 e 5 continuam sem resposta.

## Motivo

O Ministério da Justiça recebe uma única tabela com vários indicadores empilhados (uma linha por indicador), classificados pela
taxonomia do MJ (`grupo_indicador` / `indicador_produtividade`), para montar o painel em Power BI. Hoje essa tabela
(`planilha_BCCO_Izel_bonitao_08-12-2026 v2.csv`) sai de outro app Qlik (`qlik/planilha resultados operacionais para MJ EM NÚMEROS.qvs`,
recebido de um colega). Esse app lê o `SIGACrim.qvd`, a `DIM_CASOS.qvd` e quatro CSVs exportados à mão de páginas deste painel:
descapitalização, drogas, armas e munições e prisões em flagrante.

Proposta:
1. gerar a tabela no **tra**, a partir dos QVDs T3_ já gravados, e gravá-la em **QVD e CSV**, sem exportação manual;
2. carregar a mesma tabela no **app** e mostrá-la numa tabela simples.

## Arquivos

| Arquivo da proposta | Destino em `qlik/` | O que faz |
|---|---|---|
| `0728_EXPORTACAO_INDICADORES_MJ.qvs` | `tra/07_dimensoes/` (nova aba **depois** do 0727, antes do section access) | Monta e grava a tabela |
| `0321_INDICADORES_MJ.qvs` | `app/03_fatos/` (nova aba **depois** do 032, antes do 033) | Carrega a tabela isolada (campos `MJ ...`) |
| `077_VARIAVEIS_DE_METRICAS_INDICADORES_MJ.qvs` | `app/07_variaveis_de_metricas/` (depois do 076) | `vMJQtd` e `vMJLinhas` |

Por que no fim de `07_dimensoes`: o script precisa que todos os fatos, a link table (gravada no 0722) e as dimensões já estejam
gravados. O 0727 é o último script que grava. O nome não é de dimensão; se preferir uma pasta própria (`tra/08_exportacoes/`), seria preciso
renumerar `08_section_access` e `09_final...` no `padroes_qvs.md`. Ver a pergunta 4.

Arquivos gravados pelo tra:

| Arquivo | Uso |
|---|---|
| `lib://CORP_DICOR_NGE/BI_NGE_ESTATISTICAS/T3_INDICADORES_MJ.qvd` | Lido pelo app (0321), como os outros T3_ |
| `lib://CORP_DICOR_COP/INDICADORES_MJ.qvd` | Exportação |
| `lib://CORP_DICOR_COP/INDICADORES_MJ.csv` | Exportação para o MJ (delimitador `;`, vírgula decimal, como a v2) |

## Colunas (mesmos nomes e ordem da planilha v2)

`ID_OPERACAO; NOME_OPERACAO; Unidade do Caso; UF do Caso; grupo_indicador; indicador_produtividade; Município do Crime; UF do Crime;
ano; mes; Data; QTD; UN_MEDIDA; FICCO; GISE; Ambiental Amazônia Legal; ABUSO_INFANTO_JUVENIL; Área de Atribuição; ID_linha;
GestãoBens Item Arma Marca; GestãoBens Item Arma Modelo; GestãoBens Item Arma Calibre; GestãoBens Item Arma Série; GestãoBens Item Arma País;
IPL_ANONIMIZADO; ID_ITEM_ANONIMIZADO`

As duas últimas colunas são novas (2026-12-17) e ficam no fim para não deslocar as colunas que o Power BI do MJ já lê.

## Anonimização (2026-12-17)

| Coluna | Origem | Valor |
|---|---|---|
| `IPL_ANONIMIZADO` | Caso `AAAA.NNNNNNN` (IPL ou RE) da `DIM_CASOS` do tra, um por Caso, sem os NC | `C` + 16 letras/números |
| `ID_ITEM_ANONIMIZADO` | `GestãoBens Item ID` (`DIM_APREENSOES`) | `I` + 16 letras/números; `-` em operações, prisões e apreensões SIGACrim 2024 (não têm item ePol) |

- O código é um `Hash256` do valor junto com um **sal secreto**. O mesmo Caso ou item recebe sempre o mesmo código, de uma carga para
  outra, e o MJ pode comparar versões. Sem o sal, não dá para voltar ao número: o formato do Caso tem poucas combinações, e um hash sem sal
  seria quebrado testando todas.
- **Antes do primeiro reload:** criar o arquivo `MJ_SAL_ANONIMIZACAO.txt` na pasta de `vCaminhoTransformadosV3`, com **uma linha de 16 ou mais
  letras e números** (sem espaço nem símbolo; ex.: 32 caracteres aleatórios).
  - Só o NGE pode ter acesso a esse arquivo.
  - **Nunca** colocar no repositório nem na pasta do COP.
  - Sem o arquivo, ou com sal inválido, o reload **para com erro** de propósito, para nunca gravar um código sem sal.
  - Trocar o sal muda todos os códigos: só trocar se ele vazar, e avisar o MJ.

## Regras

**Período:** de 01/01/2024 até o último dia do mês anterior ao da carga. É o mesmo recorte dos quatro CSVs e da v2, que não têm 2022, 2023
nem dezembro de 2026. Parâmetros: `vMJAnoInicial` e `vMJDataCorte`.

| Bloco | Origem (QVDs T3_) | Data | Linhas |
|---|---|---|---|
| Operações | link (`Fonte = 'Operações SIGACrim'`) + `FATO_OPERACOES` + `DIM_OPERACOES` | deflagração | Só `ETAPAOPERACAO = 'Homologada'` e homologação antes do dia 6 do mês da carga (regra do app do colega; operação sem data de homologação fica de fora). Quatro indicadores: `Operações deflagradas` (1, `un`), `Prisões Preventivas Cumpridas`, `Prisões Temporárias Cumpridas` (`Mandados`, grupo `Prisões`), `MBAs Cumpridos` (`Mandados`, grupo `Buscas`). |
| Prisões em flagrante | link (`Tipo do Fato = 'Casos_Data'`) + `FATO_CASOS_DATA` | `Proc_Data Data` | `Proc_Data Tipo = 'Prisão Flagrante'`, quantidade `[Proc_Data Prisão]` (a mesma do `vPrisEmFlagr`, app 076). **Uma linha por evento**, com uma única operação (ver diferença 4). |
| Descapitalização | link (`Tipo do Fato = 'Apreensões'`) + `FATO_APREENSOES` | apreensão | Por apreensão: `Total_Descapitalização` e os seis LVL1 com os rótulos do colega, em `R$`. Entram ePol e SIGACrim 2024; o Palas é de 2022–2023 e fica fora do período. |
| Drogas | link + `FATO_APREENSOES` + `DIM_TNBIA` | apreensão | Categoria `Drogas`; indicador = `GestãoBens Item Material`; quantidade e unidade **ajustadas** (kg/l/un); soma por operação, Caso, data, unidade, material e unidade de medida, como na página de drogas. |
| Armas e munições | link + `FATO_APREENSOES` + `DIM_TNBIA` + `DIM_APREENSOES` | apreensão | Categoria `Armas, explosivos, munições e materiais relacionados`; grupo = `Material Classe`; indicador = `Material`; uma linha por item, com marca, modelo, calibre, série e país (`-` quando vazio). |

Regras comuns (iguais às do app do colega):
- `NOME_OPERACAO`: sem operação = `Polícia Judiciária - Outros` (com `ID_OPERACAO` vazio, como na v2). Nome no formato de IPL (`*202?.*`) ou
  `-` vira `Operação ID <ID>`.
- `FICCO` = unidade com `FICCO`; `GISE` = unidade começando com `GISE`; `Ambiental Amazônia Legal` = UF da Amazônia Legal **e** área ambiental;
  `ABUSO_INFANTO_JUVENIL` = área de abuso sexual infantojuvenil.
- `Município do Crime` e `UF do Crime` vêm da `DIM_CASOS` pelo Caso.
- `ID_linha` é sequencial e único na tabela inteira.

## Diferenças em relação à planilha v2 / app do colega

1. **Unidade, UF e área do caso** vêm da link table (`Unidade Sigla do Caso`, `Unidade UF do Caso`, `Área de Atribuição do Caso`), com
   a correção FICCO/GISE e área nula = `Tráfico de drogas`, a mesma regra das páginas do app. O colega usava a `Proc. Unidade Exercício` bruta
   da `DIM_CASOS` na coluna e outra fonte nos sinalizadores. Agora a coluna `Unidade do Caso` e as colunas `FICCO`/`GISE` sempre batem.
   Operação cujo Caso não está na `DIM_CASOS` usa a unidade, a UF e a área da operação.
2. **Sem linhas zeradas.** A v2 tem sete linhas de descapitalização por apreensão (a maioria `0,00`) e linhas de mandados com `-`.
   Aqui só entram valores diferentes de zero. **Nenhuma soma muda**, mas o arquivo fica bem menor que os 80 MB da v2.
3. **Sem duplicação pela `DIM_CASOS`.** O `LEFT JOIN` final do colega lê a `DIM_CASOS.qvd` bruta, com `Proc. Identificação`, sem excluir `NC`.
   Um IPL com NC e IPL **duplica todas as linhas** desse Caso (mesmo problema resolvido no ext 051 em 2026-10-15). Aqui o município vem por
   `ApplyMap` da `DIM_CASOS` tratada, com um IPL por linha.
4. **Prisões em flagrante uma vez só.** A link table liga cada evento de Casos_Data a **todas** as operações do Caso (067). Uma tabela do
   front-end com `ID_OPERACAO` como dimensão repete a prisão em cada operação, e a soma das linhas fica inflada. Aqui cada evento entra uma vez e
   recebe uma operação pela regra do tra 052 (decisão de 2026-11-18): a deflagração mais recente até a data da prisão; se a prisão é anterior a
   todas, a primeira deflagração. O TRACE `prisões em flagrante em Caso com mais de uma operação` mostra quantos eventos eram repetidos.
5. **Quantidades com mais casas decimais no CSV** (`#.##0,00####`). Na v2, drogas em kg com menos de 5 g saem `0,00`.
6. **Valores em R$ sem o símbolo** no `QTD` (a unidade está em `UN_MEDIDA`), como já era na v2.

## Perguntas em aberto

1. **Seleções nas quatro páginas.** As colunas `Sum([GestãoBens Item Quantidade Apreendida Ajustada])` dos CSVs indicam expressões sem set
   analysis. Fora o período e a categoria (Drogas; Armas, explosivos, munições...), havia outra seleção fixa nessas páginas (vínculo, classe de
   arma, só ePol, `É Item Descapitalização`...)? Se havia, ela precisa entrar no 0728.
2. **Regra da operação das prisões em flagrante** (diferença 4): manter a regra do 052 ou repetir a prisão em todas as operações, como no CSV atual?
3. **Corte da homologação no dia 6:** manter? Ele tira do envio as operações deflagradas no mês anterior e homologadas depois do dia 5.
4. **Local do script:** `07_dimensoes/0728` (proposto) ou uma pasta nova de exportações?
5. **Explosivos:** a categoria de armas inclui explosivos e materiais relacionados (grupo = classe). O CSV de armas tinha só armas e munições? Se tinha, filtrar pelas classes.

## Aplicação

1. **tra:** criar a aba `0728_EXPORTACAO_INDICADORES_MJ` logo depois da `0727_DIM_TNBIA` e antes da `081_SECTION_ACCESS`.
   Usa `vCaminhoTransformadosV3` e `vCaminhoCORPDICORCOP` (tra 021) e a SUB `Store` (tra 022). Sem outra mudança no tra.
2. **app:** criar a aba `0321_INDICADORES_MJ` depois da `032_FATOS` e a aba `077_VARIAVEIS_DE_METRICAS_INDICADORES_MJ` depois da `076`.
3. **Front-end** (página de **Relatório** "Indicadores MJ"): tabela simples com as dimensões `MJ ID da Linha` (pode ficar oculta;
   garante uma linha por linha do CSV), `MJ Grupo do Indicador`, `MJ Indicador`, `MJ Unidade de Medida`, `MJ Data`, `MJ Ano`, `MJ Mês`,
   `MJ ID da Operação`, `MJ Nome da Operação`, `MJ Unidade do Caso`, `MJ UF do Caso`, `MJ Município do Crime`, `MJ UF do Crime`,
   `MJ Área de Atribuição`, `MJ FICCO`, `MJ GISE`, `MJ Ambiental Amazônia Legal`, `MJ Abuso Infantojuvenil`, os cinco `MJ Arma ...`,
   `MJ IPL Anonimizado` e `MJ ID do Item Anonimizado`.
   Medida `=$(vMJQtd)`. Painel de filtros com `MJ Grupo do Indicador`, `MJ Indicador`, `MJ Ano`, `MJ Mês` e `MJ UF do Caso`.
   Os filtros das outras páginas **não** filtram esta tabela, porque ela é isolada.
4. **App do colega:** depois da validação, o arquivo `qlik/planilha resultados operacionais para MJ EM NÚMEROS.qvs` sai do repositório (está na
   lista de problemas conhecidos do CLAUDE.md).

## Validação (fazer no reload e me mandar os resultados)

**tra**
1. O reload termina sem erro? Cole **todos** os TRACE `INDICADORES_MJ: ...`, em especial:
   - linhas por indicador e total de linhas;
   - `DUPLICIDADE ...`: quantas linhas repetidas saíram de cada tabela;
   - `apreensões antes do fato = ... depois = ...`: **devem ser iguais**;
   - `pares Caso x operação`;
   - `prisões em flagrante = ... eventos, ... com operação`;
   - `DIAGNÓSTICO sem operação = ... linhas, ... com operação no Caso`.
1a. No CSV do MJ, `IPL_ANONIMIZADO` e `ID_ITEM_ANONIMIZADO` vêm preenchidos e nenhum valor tem `;`. Em `DIAG_MJ_LINHAS_SEM_OPERACAO.csv`,
   abrir o item do GISE/MS de R$ 202.948.227,96 (04/11/2026) e ver o Caso e a coluna `[Caso tem operação]`.
2. Os três arquivos foram gravados (`T3_INDICADORES_MJ.qvd` e, em `CORP_DICOR_COP`, `INDICADORES_MJ.qvd` e `INDICADORES_MJ.csv`)?
3. Abra o CSV no Excel: separou por `;`, os acentos estão certos (`Polícia`, `Município`) e `QTD` tem vírgula decimal?

**Comparação com os arquivos de 08–09/12 (mesmo período, até nov/2026)**, somando `QTD` por indicador:

| Indicador | Comparar com | Esperado |
|---|---|---|
| `Operações deflagradas` | linhas `Quantidade operações` da v2 (10.363) | igual ou muito próximo (operações homologadas desde então) |
| `Prisões Preventivas`/`Temporárias`/`MBAs Cumpridos` | soma na v2 | igual |
| `Total_Descapitalização` e LVL1 | soma das colunas do `descapitalizacao_baggio_09-12-2026.csv` | igual |
| Drogas por material | `drogas_baggio_09-12-2026.csv` | igual |
| Armas e munições por material | `armas_municoes_baggio_09-12-2026.csv` | igual, a menos de explosivos (pergunta 5) |
| `Prisões em Flagrante` | `prisoes_em_flagrante_baggio_09-12-2026.csv` | **menor ou igual**: a diferença deve ser explicada pelos eventos repetidos (diferença 4) |

**app**
4. Reload sem chave sintética e com a `INDICADORES_MJ` isolada no visualizador do modelo.
5. `=$(vMJLinhas)` = total de linhas do TRACE do tra.


## Mudança de lógica


Considerando o problema da duplicidade da quantidade no número de flagrantes, haja vista esse número vir do Caso e cada poder ter mais de uma Operação.
Vamos mudar lógica para acrescentar o ID_OPERACAO à TEMP_DIM_CASOS_DATA usando a mesma lógica temporal do intervalo entre deflagrações de cada ID_OPERACAO do @painel_sigacrim_estatisticas/qlik/tra/05_ajustes_qvds_originais/052_ADICIONA_OPERACAO_INTERVALOS_AO_ITEM_APREENSAO.qvs  que acrescentou a o ID_OPERACAO ao item de apreensão, sabendo que a TEMP_DIM_CASOS_DATA e de fato uma tabela fato que registra tudo que acontece no Caso no seu dia a dia entuanto a TEMP_DIM_CASOS é na realidade um resumo onde cada linha contem os dados de cada Caso já sumarizados de alguma forma que eu mesmo não entendo.
foi feita análise a @painel_sigacrim_estatisticas/qlik/app/07_variaveis_de_metricas/076_VARIAVEIS_DE_METRICAS_DO_EPOL.qvs e identificados todas os indicadores que vêm da DIM_CASOS_DATA (como indiciamentos e etc) para saber se aconteceria a mesma duplicidade que está acontecendo com as prisões em flagrante caso eu as colocasse na tabela do MJ.

Sim: todos os indicadores do 076 que vêm do Casos_Data duplicariam do mesmo jeito que as prisões em flagrante, se fossem exportados por operação.

**Por que duplica**

No tra [067](painel_sigacrim_estatisticas/qlik/tra/06_fatos/067_FATO_CASOS_DATA_DIM_CASOS_DATA.qvs#L163-L173), cada linha do Casos_Data na link table recebe, por LEFT JOIN pelo Caso, **todas** as operações do Caso. Um Caso com 3 operações gera 3 linhas na link table para o mesmo evento.

- **No app, os totais estão certos.** `Sum`/`Count` contam cada linha do `FATO_CASOS_DATA` uma vez, não importa quantas linhas da link table apontam para ela.
- **A duplicação aparece quando a operação é dimensão do gráfico.** Cada operação mostra o valor inteiro do Caso. Ao exportar a tabela e somar as linhas, como faz o Power BI do MJ, o Caso é contado uma vez por operação.

Isso vale para qualquer indicador do Casos_Data, não só para prisões. O mesmo acontece com atributos que vêm da operação, como `AREA_FRONTEIRA`.

**Indicadores do 076 que vêm do Casos_Data** (filtro `[Tipo do Fato] = {'Casos_Data'}`)

| Tipo | Variáveis | Campo | Na tabela do MJ |
|---|---|---|---|
| Soma | `vPrisEmFlagr`, `vPrisEmFlagrInt`, `vPrisEmFlagrExt` | `[Proc_Data Prisão]` | duplica |
| Soma | `vIndiciam`, `vIndiciamEmAreaFront` | `[Proc_Data Indiciamento]` | duplica |
| Contagem | `vIplInst`, `vIplInstInicProp` | `[Proc_Data IPL Instaurado ID]` | duplica |
| Contagem | `vIplRelat` | `[Proc_Data IPL Relatado ID]` | duplica |
| Contagem | `vIplSoluc`, `vIplComAutIdent`, `vIplNaoCrime`, `vIplNaoSoluc` | sinalizadores `[Proc_Data IPL ...]` | duplica |
| Contagem | `vReRecAtivInst`, `vReRecAtivRelat` | `[Proc_Data RE Instaurado/Relatado ID]` | duplica |
| Contagem | `vFlaInst`, `vFlaInstInt`, `vFlaInstExt`, `vTcoInst` | `[Proc_Data Flagrante Instaurado ID]` | duplica |
| Contagem | `vTcoEnce` | `[Proc_Data TC Encerrado ID]` | duplica |
| Média / % | `vDurMedIplRelat`, `vDurMedReRecAtivRelat`, `vPerc*`, `vIplRelatPorInst`, `vPrisEmFlagrPorFlaInst`, `vIplInstInicPropPorInst` | — | não podem ser somadas em linhas. Para o MJ, precisariam ir como numerador e denominador separados. Com a duplicação, a média também fica distorcida, porque pesa o Caso pelo número de operações. |
| Estoque (DIM_CASOS) | `vIplEmAnd`, `vReRecAtivEmAnd`, `vDurMed*EmAnd` | `[Proc. Identificação]`, `[Proc. Duração Dias]` | não são do Casos_Data e não têm data (são uma fotografia da carga). Não se encaixam na estrutura mensal da tabela do MJ. |

Encontrei dois pontos fora da pergunta que vale conferir:
- **`vTcoInst`** ([076:1030](painel_sigacrim_estatisticas/qlik/app/07_variaveis_de_metricas/076_VARIAVEIS_DE_METRICAS_DO_EPOL.qvs#L1030)) filtra por `[Foi Instaurado por TC]`, mas conta `[Proc_Data Flagrante Instaurado ID]`. O campo `[Proc_Data TC Instaurado ID]` existe no fato. Pode ser engano.
- **067, join do Palas** ([linhas 169-173](painel_sigacrim_estatisticas/qlik/tra/06_fatos/067_FATO_CASOS_DATA_DIM_CASOS_DATA.qvs#L169-L173)): esse segundo LEFT JOIN casa por `%CASOSKEY` **e** `%OPERACOESKEY`, porque o primeiro join já criou o `%OPERACOESKEY`. Nas linhas sem operação SIGACrim, o `%OPERACOESKEY` é nulo e não casa com nada. Nas que têm, só casaria a mesma operação. Pela lógica do LEFT JOIN, operações do Palas nunca entram no Casos_Data. Isso contradiz o teste de 2026-10-24 ("ambos funcionam"), então vale conferir no reload.

**Sobre o item 3 (operação no Casos_Data pelos intervalos do 052)**

A ideia resolve o problema na origem. Cada evento do Casos_Data (`Proc_Data ID`) recebe uma única operação, com a mesma regra das apreensões. Como o Caso do Casos_Data também está no formato `AAAA.NNNNNNN`, os eventos de um RE já casam com os intervalos do RE. Antes de escrever a proposta, preciso que você decida três pontos:

1. **Evento antes da 1ª deflagração.** No 052, a apreensão anterior à 1ª deflagração fica com a 1ª operação. Para o Casos_Data, isso faz a instauração do IPL e os flagrantes que originaram o Caso irem para uma operação deflagrada meses ou anos depois. Mantenho a mesma regra, ou eventos anteriores à 1ª deflagração ficam sem operação ("Polícia Judiciária - Outros")?
2. **Quais operações entram.**
   - O 052 usa todas as operações SIGACrim com `DT_DEFLAGRACAO`, homologadas ou não, e não usa o Palas.
   - O 067 hoje usa `TEMP_SIGACrimHomologadas` e tenta incluir o Palas.
   - Uso as mesmas do 052, para ficar coerente com as apreensões?
3. **Onde usar a operação atribuída.**
   - **(a) Só na tabela do MJ (0728):** substitui a regra que eu tinha posto, que é parecida mas não trata RE nem empates. O app não muda.
   - **(b) Também no 067:** troca o LEFT JOIN com todas as operações pela operação atribuída. Com isso, a tabela por operação no app deixa de duplicar e a link table perde linhas. Em troca, muda o filtro cruzado: selecionar a operação X passa a mostrar só os eventos atribuídos a X, não todos os eventos do Caso. Afeta, por exemplo, `vIndiciamEmAreaFront` e a decisão de 2026-10-23 sobre o join do 067.

Para implementar, a ideia é não apagar a `TEMP_INTERVALOS` no fim do 052, ou transformar a montagem dos intervalos numa SUB. Depois, um novo script `054_ADICIONA_OPERACAO_INTERVALOS_AO_CASOS_DATA.qvs` aplicaria o `IntervalMatch` ao `TEMP_DIM_CASOS_DATA` (cerca de 1,2 milhão de linhas) por Caso e `Proc_Data Data`, com o mesmo diagnóstico de eventos ambíguos. Com as respostas, escrevo a proposta em `artifacts/propostas/`.

Respostas sobre os três pontos a decidir:

	1. Evento antes da 1ª deflagração. No 052, a apreensão anterior à 1ª deflagração fica com a 1ª operação. Para o Casos_Data, isso faz a instauração do IPL e os flagrantes que originaram o Caso irem para uma operação deflagrada meses ou anos depois. Mantenho a mesma regra, ou eventos anteriores à 1ª deflagração ficam sem operação ("Polícia Judiciária - Outros")?
Resposta: mantém a mesma regra?
	2. Quais operações entram.
	O 052 usa todas as operações SIGACrim com DT_DEFLAGRACAO, homologadas ou não, e não usa o Palas.
	O 067 hoje usa TEMP_SIGACrimHomologadas e tenta incluir o Palas.
	Uso as mesmas do 052, para ficar coerente com as apreensões?
Resposta: o ideal seria usar SIGACrim e Palas.
O @052 não usa Palas, por causa da diferença de granularidade das descapitalizações (sequestro, apreensões e  bloqueios) na época do Palas. Na época do Palas, o próprio palas registrava as descapitalizações (sequestro, apreensões e  bloqueios), e era essa orientação, pois o módulo de apreensões do ePol não estava funcionando. Já na época do SIGACrim, em 2024, houve uma superposição e as descapitalizações (sequestro, apreensões e  bloqueios) foram contabilizadas de acordo com regras especiais tanto no SIGACrim quanto no módulo de apreensões do ePol. Por isso, as regras especiais de cálculo das descapitalizações (sequestro, apreensões e  bloqueios) nos comentários no início do @061.
Mas no caso dos acontecimentos registrados na Casos_Data, o ideal seria tentar correlacionar tanto com a SIGACrim, quanto com o Palas, que foi o que eu tentei no @067 , mas fiz errado e pedi acima para tentar ajustar. 
	3. Onde usar a operação atribuída.
	(a) Só na tabela do MJ (0728): substitui a regra que eu tinha posto, que é parecida mas não trata RE nem empates. O app não muda.
	(b) Também no 067: troca o LEFT JOIN com todas as operações pela operação atribuída. Com isso, a tabela por operação no app deixa de duplicar e a link table perde linhas. Em troca, muda o filtro cruzado: selecionar a operação X passa a mostrar só os eventos atribuídos a X, não todos os eventos do Caso. Afeta, por exemplo, vIndiciamEmAreaFront e a decisão de 2026-10-23 sobre o join do 067.
Resposta: o ideal seria substituir o LEFT JOIN do @067 que inclusive não está funcionando direito pois não está incluindo os casos da TEMP_Palas_Operacoes_Tratadas_2022_2023.
	
Penso que poderíamos a montagem dos intervalos numa SUB. Depois, um novo script 054_ADICIONA_OPERACAO_INTERVALOS_AO_CASOS_DATA.qvs aplicaria o IntervalMatch ao TEMP_DIM_CASOS_DATA (cerca de 1,2 milhão de linhas) por Caso e Proc_Data Data, com o mesmo diagnóstico de eventos ambíguos.

Mas antes de prosseguir, poderia me explicar o que vai afetar, por exemplo, na vIndiciamEmAreaFront e na decisão de 2026-10-23 sobre o join do 067? Quero dizer, vai aumentar ou diminuir as linhas da linktable? Causaria diferenças nas métricas?

Resumindo: com a troca, a link table perde linhas, os totais sem seleção de operação continuam iguais e só mudam os números de quando você filtra por operação ou por atributo dela. A `vIndiciamEmAreaFront` é a métrica que mais sente.

**Hoje**, cada evento do Casos_Data entra na link table uma vez para cada operação SIGACrim do Caso, sem olhar a data. Os eventos de Casos que só têm operação Palas ficam sem operação, por causa do erro do 067.

**Depois**, cada evento entra **uma vez**, com uma única operação, escolhida pelo intervalo de deflagrações do Caso (SIGACrim ou Palas). Se o Caso não tem operação, o evento fica sem operação, como hoje.

### Linhas da link table: diminuem

- O bloco Casos_Data passa a ter exatamente uma linha por evento (`Proc_Data ID`).
- O que sai são as cópias. Um evento de um Caso com 3 operações hoje ocupa 3 linhas e passa a ocupar 1.
- Incluir o Palas não acrescenta linhas: preenche a operação de eventos que hoje já estão lá, só que sem operação.
- A redução depende de quantos Casos têm mais de uma operação. O TRACE do reload mostra o número antes e depois.

### Métricas

**Sem seleção de operação: nada muda.** No app, `Sum`/`Count` já contam cada linha do `FATO_CASOS_DATA` uma vez, por mais linhas que a link table tenha. Isso vale para os totais por ano, UF, unidade do caso ou área: esses campos são do Caso, não da operação.

**Com seleção de operação ou de atributo dela** (nome, `AREA_FRONTEIRA`, `ETAPAOPERACAO` etc.):

| Situação do Caso | Hoje | Depois |
|---|---|---|
| Uma operação SIGACrim | todos os eventos ligados a ela | igual (antes da deflagração ficam com ela; depois também) |
| Várias operações SIGACrim | cada operação mostra **todos** os eventos do Caso | cada evento vai para **uma** operação; a soma das operações = total do Caso |
| Só operação Palas (2022–2023) | eventos sem operação (erro) | eventos ligados à operação Palas → os números por operação **aumentam** |
| Sem operação | sem operação | igual |

Na tabela por operação, que é a origem do CSV do MJ, a soma das linhas passa a bater com o total.

### `vIndiciamEmAreaFront`

O `AREA_FRONTEIRA` é campo do `FATO_OPERACOES` (só SIGACrim). A métrica soma `[Proc_Data Indiciamento]` dos eventos cuja linha na link table aponta para uma operação de fronteira.

- **Hoje** ela conta todos os indiciamentos de qualquer Caso que tenha **alguma** operação de fronteira, em qualquer data. Isso inclui uma operação deflagrada depois do indiciamento.
- **Depois** ela conta só os indiciamentos cuja operação atribuída pela data é de fronteira.
- **O valor só pode cair ou ficar igual.**
  - Exemplo: o Caso tem a operação A (fronteira, mar/2024) e a B (não fronteira, jun/2025). Um indiciamento de set/2025 hoje conta; depois vai para B e deixa de contar.
  - O Palas não ajuda, porque não tem `AREA_FRONTEIRA`.

A pergunta de negócio é se "indiciamento em área de fronteira" é um atributo do **Caso** ("o Caso teve alguma operação de fronteira") ou da **operação** ("o indiciamento aconteceu no período daquela operação de fronteira"). A regra nova segue a segunda leitura. Se a primeira for a certa, o caminho seria um campo `[Caso com Operação em Área de Fronteira]` no Caso, sem depender da link table.

### Decisão de 2026-10-23 (join do 067)

O princípio continua valendo: a linha do Casos_Data precisa ter o `%OPERACOESKEY` para que filtros por operação cheguem ao ePol. Ela continua tendo, só que uma chave por evento em vez de todas as do Caso. O que muda é o significado do filtro: de "eventos dos Casos ligados à operação X" para "eventos atribuídos à operação X pela data". Ao aplicar, registro a nova decisão no CLAUDE.md.

### Dois pontos para a proposta

1. **Evento anterior à 1ª deflagração** (você respondeu com "?", então dou minha recomendação). Para apreensões, a regra "fica com a 1ª operação" faz sentido. Para o Casos_Data, ela joga na operação a instauração do IPL e o flagrante que deu origem ao Caso. Para o MJ, isso vira "prisão em flagrante da operação X" mesmo tendo acontecido meses antes dela. Recomendo deixar sem operação os eventos anteriores à 1ª deflagração. A diferença na implementação é pequena: o primeiro intervalo começa na deflagração, não em 01/01/1900. Se preferir manter igual ao 052, também funciona; me diga qual.
2. **Conjunto de operações.** Os intervalos do Casos_Data precisam usar as **mesmas operações que existem no modelo**: as do `TEMP_SIGACrimHomologadas`, que o 067 usa hoje, mais o `TEMP_Palas_Operacoes_Tratadas_2022_2023`. O 052 usa a `TEMP_TEMP_SIGACrimHomologadas`, que inclui operações não homologadas. Se usássemos as mesmas, o evento poderia receber uma operação que não está no `FATO_OPERACOES` e ficaria com uma chave que não leva a lugar nenhum. Por isso, a SUB dos intervalos receberia a tabela de origem das operações como parâmetro. O 052 continua como está para as apreensões, e o 054 chama a SUB com SIGACrim e Palas juntos.

Também anotei que a contagem da `vTcoInst` está correta pela regra de negócio; registro isso no CLAUDE.md quando aplicar. Com a sua resposta sobre os dois pontos, escrevo a proposta: a SUB, o 054, o 067 corrigido e o ajuste do 0728.



Dois pontos para a proposta
	1. Evento anterior à 1ª deflagração (você respondeu com "?", então dou minha recomendação). Para apreensões, a regra "fica com a 1ª operação" faz sentido. Para o Casos_Data, ela joga na operação a instauração do IPL e o flagrante que deu origem ao Caso. Para o MJ, isso vira "prisão em flagrante da operação X" mesmo tendo acontecido meses antes dela. Recomendo deixar sem operação os eventos anteriores à 1ª deflagração. A diferença na implementação é pequena: o primeiro intervalo começa na deflagração, não em 01/01/1900. Se preferir manter igual ao 052, também funciona; me diga qual.
mantém a mesma regra do 052
	2. Conjunto de operações. Os intervalos do Casos_Data precisam usar as mesmas operações que existem no modelo: as do TEMP_SIGACrimHomologadas, que o 067 usa hoje, mais o TEMP_Palas_Operacoes_Tratadas_2022_2023. O 052 usa a TEMP_TEMP_SIGACrimHomologadas, que inclui operações não homologadas. Se usássemos as mesmas, o evento poderia receber uma operação que não está no FATO_OPERACOES e ficaria com uma chave que não leva a lugar nenhum. Por isso, a SUB dos intervalos receberia a tabela de origem das operações como parâmetro. O 052 continua como está para as apreensões, e o 054 chama a SUB com SIGACrim e Palas juntos.
isso mesmo

Mas a área de negócio passou agora outras regras, que se assemelham as regras do @painel_sigacrim_estatisticas/qlik/tra/05_ajustes_qvds_originais/051_ADICIONA_EVENTO_APREENSAO_OPERACAO_EVENTOS_AO_ITEM_APREENSAO.qvs  , e algumas restrições a quais indicadores do 076 poderiam aderir a essas regras e quais.

Somente interessa fazer essa vinculação direta com os indicadores de indiciamento e de prisão em flagrante, para se saber quantos indiciamentos e quantas prisões em flagrante cada operação teve

Com relação às prisões em flagrante por exemplo, seria preciso fazer a comparação com os Eventos PF, de forma análoga a que é feita no 051, ou seja, seria possível fazer a vinculação do ID_OPERACAO ao CASO_DATA pelo IPL no qual foi registrado o evento prisão com cd_tipo_prisao 'FLAGRANTE' utilizando-se regras análogas de deduplicação baseadas na similaridade da quantidade de presos, pela similaridade da data do evento prisão e a data do CASO_DATA e caso ainda haja CASO_DATA duplicado considerando como última solução o menor Proc_Data ID. 

Dessa forma, o critério temporal seria apenas subsidiário, como no @painel_sigacrim_estatisticas/qlik/tra/05_ajustes_qvds_originais/052_ADICIONA_OPERACAO_INTERVALOS_AO_ITEM_APREENSAO.qvs  e @painel_sigacrim_estatisticas/qlik/tra/05_ajustes_qvds_originais/053_ADICIONA_OPERACAO_AO_ITEM_APREENSAO.qvs.

A proposta está pronta em [artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/](painel_sigacrim_estatisticas/artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/README.md). Não alterei nada em `qlik/` e os scripts ainda não rodaram: precisam de um reload para validar.

**Correção do que eu disse antes:** a `TEMP_SIGACrimHomologadas` (tra 054) tem as mesmas linhas da `TEMP_TEMP_`, ou seja, todas as etapas, não só as homologadas. O 064 e o 065 também carregam todas as operações. Então o 052 e o 067 já usavam o mesmo conjunto do SIGACrim. A única diferença real é o Palas.

**Arquivos**

| Arquivo | O que faz |
|---|---|
| [022_SUB_MONTAR_INTERVALOS_OPERACOES.qvs](painel_sigacrim_estatisticas/artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/022_SUB_MONTAR_INTERVALOS_OPERACOES.qvs) | Trecho para acrescentar ao final do 022: a SUB `MontarIntervalosOperacoes`, que é a montagem dos intervalos do 052 sem mudança de regra. |
| [052](painel_sigacrim_estatisticas/artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/052_ADICIONA_OPERACAO_INTERVALOS_AO_ITEM_APREENSAO.qvs) | Passa a chamar a SUB. O resultado deve ser idêntico ao atual. |
| [055_ADICIONA_OPERACAO_AO_CASOS_DATA.qvs](painel_sigacrim_estatisticas/artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/055_ADICIONA_OPERACAO_AO_CASOS_DATA.qvs) | Script novo. Ficou com o número 055 porque o 054 já existe e o 055 precisa rodar depois dele. Dá uma operação a cada linha de prisão em flagrante e de indiciamento do Casos_Data. |
| [067](painel_sigacrim_estatisticas/artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/067_FATO_CASOS_DATA_DIM_CASOS_DATA.qvs) | Sem os dois LEFT JOINs com operações; o `%OPERACOESKEY` passa a vir do 055. Também grava no fato o campo `Proc_Data Origem da Operação`. |

**Como o 055 escolhe a operação**

1. **`EVENTO`** (só prisões em flagrante): pareia a linha com um evento PF de prisão em flagrante do mesmo IPL, como você descreveu. Critérios, em ordem:
   - menor diferença entre o número de presos distintos do evento e `Proc_Data Prisão`;
   - menor diferença de dias;
   - menor `Proc_Data ID`.

   O pareamento é 1:1 em duas etapas, como no 051. A operação do evento só vale se estiver entre as operações do modelo.
2. **`INTERVALO`** (prisões sem operação pelo evento e todos os indiciamentos): regra do 052, agora com SIGACrim (IPL e RE) e Palas (IPL).
3. **`SEM_OPERACAO`**: o Caso não tem operação.

O 055 grava os pares evento × linha numa auditoria em CSV, com nível de confiança, e mostra no TRACE quantas linhas ficaram em cada origem.

**Preciso que você confirme alguns pontos** (estão no README):
1. **Efeito nos outros indicadores (o mais importante):** como só flagrantes e indiciamentos recebem operação, instaurações, relatórios, TC, RE etc. deixam de responder à seleção de operação e ficam vazios quando há operação selecionada. Se alguma página filtra esses indicadores por operação, posso dar a eles a operação do intervalo, uma por linha e sem duplicar.
2. Os indiciamentos usam só o intervalo, porque não há evento PF equivalente. Está certo?
3. Considerei que o Palas não tem `RE_SEQUESTRO` nem `DT_CADASTRO`.
4. Não há limite de dias no pareamento, igual ao 051. Posso pôr, por exemplo, 30 dias.
5. O `dt_prisao` é texto. O 055 aceita data numérica, `DD/MM/AAAA` e `AAAA-MM-DD`.

**Na validação, o principal é conferir:**
- o 052 dá os mesmos números de antes (inclusive os 46 empates);
- as linhas TRACE do 055;
- as linhas `Casos_Data` na link table ficam iguais ao número de `Proc_Data ID` distintos;
- no app, `vPrisEmFlagr` e `vIndiciam` sem seleção não mudam;
- numa tabela por operação, a soma das linhas bate com o total;
- `vIndiciamEmAreaFront` fica menor ou igual ao de antes.

Registrei a tarefa no `workLog` do `.pipeline-state.json`. Depois da validação, simplifico as prisões no 0728 do MJ e acrescento os indiciamentos. Para isso preciso dos rótulos do MJ (`grupo_indicador` e `indicador_produtividade`) e da unidade de medida.

## Continua no painel_sigacrim_estatisticas\artifacts\propostas\2026-12-10_OPERACAO_NO_CASOS_DATA\README.md

