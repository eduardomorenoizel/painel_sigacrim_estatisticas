# CLAUDE.md — Painel SIGACrim Estatísticas Criminais

Memória persistente do projeto. Lida automaticamente pelo Claude Code em toda sessão.
**Idioma de trabalho: português brasileiro.**

Última revisão completa do repositório: **2026-10-23** (arquivos como estavam no disco, inclusive alterações ainda sem commit).

## 1. Contexto

Aplicativo de BI em Qlik Sense do NGE/COP/DICOR da Polícia Federal. Integra, num único painel,
dados de vários outros painéis/fontes para atender às demandas de gestão estratégica das
Diretorias, das Unidades Regionais (SR) e das Descentralizadas.

Domínios integrados:
- Operações (SIGACrim Homologadas, Palas Operações Tratadas 2022–2023)
- Eventos operacionais (TabelaoEventos)
- Apreensões, incluindo valores de descapitalização (ePol DIM_CASOS_APREENSAO_BENS, SIGACrim, Palas, CGPRE drogas/armas/munições)
- Prisões (Eventos_Prisoes)
- Procedimentos investigativos (ePol DIM_CASOS, DIM_CASOS_DATA, DIM_CASOS_TIPO_PENAL)
- Unidades (DIM_UNIDADE, hierarquia técnica, circunscrição, municípios/UF, faixa de fronteira)
- Efetivo de servidores (DIM_SERVIDOR_ATIVO — sem terceirizados e estagiários)

Recorte temporal: as análises valem **a partir de 2022**. IPLs (casos) anteriores a 2022 entram no modelo
só para dar atributos (unidade, data de instauração etc.) a apreensões, operações e eventos de 2022 em diante;
não entram em nenhuma métrica com data.

## 2. Objetivos atuais (em ordem de prioridade)

1. **Enxugar a link table** (chegou a 61 milhões de linhas e deixou o app lento): uma linha por linha de fato,
   só com as chaves e a data comuns, sem LEFT JOIN entre fatos. **Em andamento**: a maior parte dos joins já saiu
   (commit `668c9e5` e alterações locais) e a link table caiu para **2.505.344 linhas** (2026-10-23); faltam 064 e 067. Detalhes em
   [docs/link_table_relacionamentos.md](docs/link_table_relacionamentos.md) ("Diagnóstico de volume" e "Próximos passos").
2. **Concluir a modelagem dos eventos operacionais, dos eventos de apreensões e dos eventos de prisões**
   (fatos, dimensões, integração à link table, métricas e medidas mestras). Fatos e dimensões prontos;
   métricas do 073 prontas e validadas (2026-10-28); medidas mestras do 082 ainda são cópia do 081 (modelo).
3. Refatorar o repositório (limpeza de duplicados, padronização de nomes, organização das camadas).
4. Outras melhorias de desempenho, qualidade de dados e usabilidade.

## 3. Tipos de página do app (requisito de UX)

- **Painéis** — comparações históricas, visualizações rápidas, informações essenciais, leitura rápida.
- **Análises** — comparações por UF, SR, Descentralizadas, Bases e Efetivos; exploração em profundidade;
  insights; responder ao "por quê"; filtros e detalhamentos.
- **Relatórios** — maior granularidade, informações granulares, exportação, interação com detalhes de tabelas e linhas.

## 4. Arquitetura existente (resumo)

Três apps encadeados por QVDs (ext → tra → app). Essa separação é **intencional**. Cada camada tem
`00_orquestracao/000_MAIN.qvs` como ponto de entrada:
- `qlik/ext/` — extração das fontes → QVDs intermediários. Aqui é criado o campo `IPL`
  (Caso no formato `AAAA.NNNNNNN`, pela variável `vTransformaProcIdentificacaoEmCaso`).
  Casos: `05_casos_deduplicados/051` (deduplica a DIM_CASOS por `Proc. Identificação` com `LastValue`, **sem `Proc. Tipo = 'NC'`**)
  e `10_casos/101_TEMP_DIM_CASOS` (carrega só os IPLs usados pelas outras fontes + relatados a partir de 2022 + em andamento,
  sem migrados do Sinpro, com INNER JOIN). Casos_Data em `11_casos_data/111`.
- `qlik/tra/` — transformação e **toda a modelagem dimensional** → `FATO_*`, `DIM_*` e a **link table**.
  A `LINK_TABLE_APREENSOES_OPERACOES_CASOS` é montada nos scripts de `tra/06_fatos/` (061 cria, 062 a 0610 concatenam)
  e gravada em `tra/07_dimensoes/0722_DIM_UNIDADE_SUBUNIDADE.qvs`. Otimização da link table se faz no tra.
- `qlik/app/` — só carrega o modelo (fatos 032, link table 042, dimensões 052) e define as métricas (07x)
  e medidas mestras (08x) como variáveis; section access.

Modelo: star schema com link table. Chaves de caso na link table: `%CASOSKEY` / `%PROC_IDENTIFICACAO_KEY`
= `AutoNumberHash128("IPL")`. Documentação em `docs/`:
- [docs/arquitetura_bi.md](docs/arquitetura_bi.md)
- [docs/modelo_dimensional.md](docs/modelo_dimensional.md)
- [docs/link_table_relacionamentos.md](docs/link_table_relacionamentos.md)
- [docs/dicionario_indicadores.md](docs/dicionario_indicadores.md)

Métricas do app (pasta `app/07_variaveis_de_metricas`): 071 controle, 072 operações, 073 eventos (radicais `vEven*`, `vApre*`, `vCapt*`),
074 apreensões, 075 drogas/armas/munições, 076 ePol. Medidas mestras (pasta `app/08_...`): 081 operações,
082 eventos (cópia do 081 usada como modelo), 083 apreensões, 084 drogas/armas/munições, 085 ePol, 086 efetivo.

## 5. Regras obrigatórias

Seguir **[padroes_qvs.md](padroes_qvs.md)** (fonte oficial). Destaques:
- Nomes de scripts `NNN_DESCRITIVO.qvs`, MAIÚSCULAS, português, sem acentos/espaços, sem versão no nome.
- Toda métrica e medida mestra em script (nada criado manualmente no front-end).
- Section access em script separado, ao final de cada camada.
- Nunca versionar dados (`.qvd`, `.csv`, `.xlsx`) nem credenciais.
- Commits semânticos (`feat:`, `fix:`, `refactor:`, `docs:`).
- Nunca usar sintaxe SQL em LOAD do Qlik (CASE WHEN, IS NULL, BETWEEN, IN, HAVING, aliases de tabela etc.).
- Não alterar os scripts de `qlik/` sem aprovação: as propostas são geradas em `artifacts/propostas/` e aplicadas após validação.

## 6. Como trabalhamos

- **Este repositório é a fonte da verdade.** Decisões tomadas em qualquer canal (Claude Code no VS Code ou no
  Claude Desktop, chat do Claude.ai, Cowork) devem ser registradas aqui (seção 8) e nos `docs/`; as conversas
  desses canais não ficam salvas no repositório.
- Uso o plugin **Qlik Agents** em pipeline de fases (0 a 8). Estado oficial em **`.pipeline-state.json`** — sempre ler antes de continuar.
  Na prática, desde 2026-10-09 o trabalho tem sido feito em tarefas pontuais fora do pipeline (registradas em `workLog` no `.pipeline-state.json`).
- Projeto brownfield: `inputs/` aponta para os scripts e docs existentes (não foram copiados — ver `inputs/README.md`).
- MCP do Qlik Cloud: não disponível (ambiente Qlik Sense Enterprise/Desktop). Validação de carga é feita por mim manualmente, e eu reporto os resultados.
- Commitar com frequência: há muitas alterações locais sem commit; sem commit, outra sessão (ou outro canal) não consegue saber o que mudou.
- Para retomar: "Continue o pipeline do SIGACrim" ou descrever a tarefa pontual.

## 7. Problemas conhecidos (revistos em 2026-10-23)

**Resolvidos no código atual:**
- (2026-10-09) não há mais arquivos `_ATUAL_FUNCIONANDO` nem `Untitled-1.js`; 037 renomeado; eventos de apreensões e prisões
  renomeados para `*_UNIFICADOS` / `FATO_EVENTOS_*`; chaves de caso passaram para `IPL`.
- (2026-10-23) LEFT JOINs entre fatos retirados de 061, 064 (Casos_Data e eventos), 065, 066, 068, 069 e 0610.
- (2026-10-23) O 068 não faz mais LEFT JOIN com a unidade do caso: eventos usam só a unidade participante.
- (2026-10-23) IPL único em `TEMP_DIM_CASOS` (teste no reload: nenhum duplicado): o 051 exclui `Proc. Tipo = 'NC'` e o 101 usa INNER JOIN. Os joins de unidade do caso são 1:1.
- (2026-10-23) O 052 já carrega `Data/Ano/Mês do Evento Prisão` na DIM_EVENTOS_PRISOES.
- (2026-10-27) **064**: LEFT JOIN com itens ePol restaurado (as métricas de operações voltam a responder a atributos de apreensão;
  custa ~84 mil linhas na link table).
- (2026-10-27) **`DIM_TNBIA` ligada ao modelo**: a chave era `%ITEM_SUBCLASSE_KEY` (nenhuma outra tabela do app tinha esse nome) e
  passou a ser `%SUBCLASSESKEY`, igual à link table, na origem (tra 0727) e no app 052. Antes, selecionar `GestãoBens Item Material`,
  `... Classe`, `... Categoria` ou `... Subclasse Código` não filtrava nenhuma métrica.
- (2026-10-27) **ePol filtrado por atributo de apreensão** (subclasse, material, classe, categoria, classe de descapitalização) pelo filtro
  na métrica (`P()` sobre `%CASOSKEY` + `vSemSelAtributosApreensao` gerada pela SUB `GerarListaSemSelecaoTabelas` no app 021;
  aplicado nos filtros base com data do app 076). Proposta: `artifacts/propostas/2026-10-24_FILTRO_EPOL_POR_APREENSAO_NA_METRICA.md`.
  O app vinha carregando uma versão antiga do 076, sem o filtro (`076_VARIAVEIS_DE_METRICAS_DO_EPOL_CARREGADA_ATÉ_HOJE.qvs`). **Validado em
  2026-12-16** com o reload do app com o `076_VARIAVEIS_DE_METRICAS_DO_EPOL.qvs` correto (sem a proposta 2026-12-10): o desenvolvedor informou
  que deu tudo certo (números dos testes não registrados).
- (2026-10-28) **`[Evento em Unidade Diferente do Caso]`** ('Sim'/'Não'/'Sem caso') no `FATO_EVENTOS_OPERACIONAIS`: calculado no tra 068
  (`MAP_IPL_UNIDADE_SIGLA_DO_CASO`, mesma regra do `vCarregaUnidAreaDirCoorGeralDoCaso`, inclusive FICCO/GISE), carregado no app 032 e usado em
  `vFEvenPr10Exec` (app 073). Teste do filtro aprovado pelo desenvolvedor. Proposta: `artifacts/propostas/2026-10-27_FLAG_EVENTO_EM_UNIDADE_DIFERENTE_DO_CASO.md`.
- (2026-10-28) **073**: colisão com o 072 resolvida (os `CALL` de `vPris*EmOper`/`vBusc*EmOper` estão comentados); filtros sem `>` sobrando;
  SUBs `GerarMetricaSomaCompletaEvenApre` e `...EvenPris` definidas uma vez cada. Radicais próprios: `vEven*`, `vBaseApre`/`vApre*`, `vBaseCapt`/`vCapt*`.
  `vBaseCapt`/`vCapt*` deixaram de somar `nome_cpf_preso` e passaram a contar presos distintos (`GerarMetricaContagemCompletaEvenPris`,
  `Count(distinct nome_cpf_preso)`); a SUB `GerarMetricaContagemCompletaEvenApre` conta `distinct id_evento_apreensao`.
- (2026-10-24) `[Ano]` sem anos anteriores a 2022: Casos_Data filtrado no tra 039 e data nula para casos instaurados antes de 2022 no tra 066.
- (2026-10-23) Métricas do ePol (076) cortadas em 2022 (`vAnoMinimoEpol`); correção do `=` que faltava nas variantes de ano anterior.
- (2026-11-18) **tra 051**: o `Peek('[GestãoBens Item ID]')` (com colchetes dentro da string), na linha 419, zerava o `RN_ITEM` e deixava
  passar vários eventos por item (milhares de itens com 2 a 48 linhas). Ficou `Peek('GestãoBens Item ID')`.
- (2026-11-18) **tra 052**: o `RE_SEQUESTRO` não era separado (só operações com um RE casavam) e o IPL sempre vencia o RE. Foi substituído
  pela proposta `artifacts/propostas/2026-11-18_CORRECAO_052_INTERVALOS_IPL_RE.qvs` (regra na decisão de 2026-11-18, seção 8).
  Validação: 10.523 operações com data e nenhuma perdida; 0 apreensões `SEM_OPERACAO` com IPL nas listas de RE múltiplo (antes eram centenas);
  itens por origem: `INTERVALO` 98.838, `EVENTO` 3.708, `SEM_OPERACAO` 513.083. Os totais de DESCAPITALIZAÇÃO e da `DESCAPITALIZACAO_POR_OPERACAO`
  não mudaram, e o IPL e o `RE_SEQUESTRO` dessa exportação seguem a regra. Há 46 combinações de Caso e data com mais de uma operação, desempatadas
  pelo maior `DT_CADASTRO` e, depois, pelo maior `ID_OPERACAO`; elas são gravadas em `DIAGNOSTICO_CONFLITOS_DEFLAGRACAO.csv`.
- (2026-11-19) **tra 038**: 41 itens de apreensão tinham 2 linhas na `TEMP_DIM_CASOS_APREENSAO_BENS` (ePol e CGPRE), porque o ePol era
  excluído só pela subclasse. Aplicada a proposta `artifacts/propostas/2026-11-18_CORRECAO_038_MESCLAGEM_EPOL_CGPRE.qvs` (regra na decisão
  de 2026-11-19, seção 8). Validação: 615.659 linhas para 615.659 itens; 47.101 linhas do ePol excluídas pelo ID; 290 parentes de outro
  material mantidos; 134 pais extintos enriquecidos pelo filho (ex.: 63288 recebe o 91415, maconha, mesma subclasse, no lugar da caixa).

- (2026-12-06) **Classificação das unidades** automática no tra 0720/0721 (`DIM_HIERARQUIA_UNIDADE_CORP` e `..._SIGLA_DO_CASO`), validada no
  reload; o 023 passou a filtrar o efetivo pelas flags da unidade do servidor (`[É Base]` não existia). Decisão de 2026-12-06, seção 8.
  Aplicada em `qlik/` em 2026-12-07 (tra 0720_DIM_HIERARQUIA_UNIDADE_CORP e 0721, app 052 e 023, ext 151 e 021); scripts antigos
  (0720_DIM_HIERARQUIA_TECNICA, ext 142, tra 0314) removidos, commits feitos e front-end ajustado pelo desenvolvedor.

- (2026-12-07) **Siglas do caso incompletas do SISCART**: 7 siglas `Sem classificação do Caso` (DELDIA, NUCART, DELEFAZ, DELEPAT,
  DELEPREV, DELEMAPH = DMA, SINQ/CGRC/DICOR) em 25 TCs antigos migrados do SISCART. `"Proc. Unidade Exercício"` corrigida no tra 0310
  (`TEMP_DIM_CASOS`) para `<sigla>/DRPJ/SR/PF/<Unidade UF>` (DELDIA -> DELEFAZ; NUCART e SINQ/CGRC/DICOR -> DRE). 0721 sem mudança.
  Validado no reload de 2026-12-07: TEMP_DIM_CASOS 372.221 linhas antes e depois; 0721 com 953 siglas e nenhuma `Sem classificação do
  Caso` (as siglas corrigidas já existiam).

- (2026-12-16) **app 076 carregado da versão errada:** até 2026-12-16 o app carregava `076_VARIAVEIS_DE_METRICAS_DO_EPOL_CARREGADA_ATÉ_HOJE.qvs`,
  igual ao `076_VARIAVEIS_DE_METRICAS_DO_EPOL.qvs` exceto pelo filtro por atributo de apreensão (bloco `vFCasoComApreensaoSelecionada` e o
  `,$(vFCasoComApreensaoSelecionada)` nos 15 filtros base). Efeito: com seleção em campo de apreensão, as métricas do ePol ficavam vazias; sem essa
  seleção, nada mudava. O 076 correto foi carregado e validado em 2026-12-16, e o arquivo antigo foi removido de `qlik/` pelo desenvolvedor no
  mesmo dia. Só existe agora o `076_VARIAVEIS_DE_METRICAS_DO_EPOL.qvs`, que é onde se aplica o trecho do 076 da proposta `2026-12-10_OPERACAO_NO_CASOS_DATA`.

**Ainda abertos:**
- (2026-11-19) Possível descompasso fora do 038: a `GestãoBens Item Quantidade Normalizada Apreendida` dos itens da CGPRE vem sempre do ePol
  e não reflete a quantidade corrigida pela CGPRE. Avaliar se as métricas de drogas usam esse campo.
- (2026-11-19) 1.705 famílias de desmembramento com mais de um ID na CGPRE (`AUDIT_038_FAMILIAS_COM_VARIOS_IDS_CGPRE`); onde
  `AUDIT_RAIZ_NA_CGPRE = 'Sim'`, a CGPRE tem o pai e os filhos — possível contagem em dobro dentro da CGPRE (só sinalizado).
- **Volume da link table**: medido em 2026-10-23 com **2.419.461 linhas** (antes ~61 milhões; redução de ~96%).
  Por `[Tipo do Fato]`: Casos_Data 1.202.265 (~50%), Apreensões 619.277, Casos 363.389, Operações 101.243, eventos ~133 mil.
  Nenhuma linha com `Tipo do Fato` nulo.
- **067**: o LEFT JOIN do Palas **não funciona** (corrige o teste de 2026-10-24): casa por `%CASOSKEY` **e** pelo `%OPERACOESKEY` já criado
  pelo join do SIGACrim, e nenhuma operação do Palas entra no Casos_Data. A correção estava na proposta 2026-12-10, abandonada em 2026-12-16;
  continua sem correção.
- **Filtros cruzados possivelmente quebrados** pelos joins retirados em `668c9e5`/alterações locais (061, 064, 065, 066, 068, 069, 0610):
  rodar a matriz de testes de `docs/link_table_relacionamentos.md` e restaurar só os joins que um filtro realmente usado exigir.
- **0610**: `Data` e `Tipo do Fato` vêm de LEFT JOIN com o evento (hoje todas as prisões casam; frágil se os filtros de ano divergirem).
- **082 (em reescrita)**: SUBs e `CALL` ainda com nomes e aliases do 081 — risco de sobrescrever as medidas mestras de operações (ver 7.1).
- `.gitignore`: a regra `*key*` ignora qualquer arquivo com "key" no nome (não só credenciais). `.pipeline-state.json` versionado por exceção
  (`!.pipeline-state.json`, commit `18892ea`).
- Rótulos "Externo/Estrangeiro" nos nomes das TEMP_LINK de 069/0610, embora incluam eventos PF.
- `StoreCsv` de tabelas com dados pessoais (032, 033, 034, 051) em pasta compartilhada — verificar PII.
- Os `000_MAIN.qvs` não têm `$(Include=...)`, então a ordem de carga real não está no repositório.
- Arquivo avulso `qlik/planilha resultados operacionais para MJ EM NÚMEROS.qvs` (teste) fora das camadas. Será substituído pela proposta
  `artifacts/propostas/2026-12-09_EXPORTACAO_INDICADORES_MJ/` (tabela `INDICADORES_MJ` gerada no tra), ainda não aplicada.
- (2026-12-10) Tabelas do app com a operação como dimensão repetem cada evento do Casos_Data em todas as operações do Caso (a soma das linhas
  passa do total). A proposta `2026-12-10_OPERACAO_NO_CASOS_DATA` foi abandonada em 2026-12-16. Na tabela do MJ, o 0728 contorna o problema
  das prisões em flagrante escolhendo uma operação por evento.
- Nomes fora do padrão: acento em `tra/07_dimensoes/074_..._RECUPERAÇÃO_...`, minúsculas em `0318_..._Mun_Faixa_de_Fronteira...`
  e `076_..._Palas_...`, espaço em `ext/05_casos_deduplicados/051 TEMP_TEMP_DIM_CASOS.qvs`, sufixo `_` em vários `07_dimensoes/07xx_..._.qvs`.
- `qtd_presos` se repete por unidade participante, com risco de inflar somas.

## 7.1 Ponto de retomada (atualizado em 2026-12-17)

**Próxima tarefa (urgente; o prazo do relatório era 2026-12-16): aplicar e validar a tabela do MJ,
`artifacts/propostas/2026-12-09_EXPORTACAO_INDICADORES_MJ/`.** Ainda não aplicada em `qlik/`, mas o 0728 já rodou no editor do tra.

**Reload do tra de 2026-12-17 (0728 com anonimização e diagnóstico): sucesso, 0 erros, 0 chaves sintéticas.**
- DUPLICIDADE = 0 em todos os blocos, exceto `FATO_OPERACOES` (25 linhas repetidas de 10.778). Falta comparar os totais com os arquivos de 08–09/12.
- Pares Caso x operação (IPL e RE) = 14.102.
- Prisões em flagrante = 20.787 eventos, 385 com operação e 19 em Caso com mais de uma operação.
- 192.366 linhas no total. Diagnóstico: 86.826 linhas sem operação, das quais 1.914 têm operação no Caso.
- GISE/MS de 04/11/2026: no diagnóstico são cerca de 95 itens de vários Casos, todos `Não` (fora de operação). A linha de R$ 202,9 mi da planilha
  de 11/12 deve ser uma soma, não um item só. A soma ainda não foi conferida.
- O desenvolvedor informou que os arquivos foram gravados e os acentos estão ok, **mas as casas decimais saíram zeradas**.
  - A causa é o campo `QTD` herdar o formato do campo de origem (`R$ #.##0,00`).
  - A correção já está no 0728 da proposta: campo intermediário `MJ_QTD` e `Num(MJ_QTD, vMJFormatoQtd) AS QTD` só na tabela final e no diagnóstico.
    Decisão de 2026-12-17 na seção 8.
  - **Falta colar o 0728 corrigido no editor, rodar o tra de novo e conferir no CSV do COP** que a coluna QTD sai sem `R$` e com os centavos
    (ex.: item do Caso 2026.0123295 = 13.203,45).

1. **Voltar `qlik/` ao estado anterior à proposta 2026-12-10**, que foi abandonada (decisão de 2026-12-16, seção 8). Ela estava aplicada em
   tra 022 (SUB `MontarIntervalosOperacoes`), tra 055 (novo), tra 067, app 042 e app 076.
   - **Repositório: feito (conferido em 2026-12-17).** A proposta nunca foi commitada: o último commit nesses arquivos é o `e14d3d0`.
     `qlik/` não tem nenhum resquício dela, o 055 não existe mais e o `git status` não mostra nada em `qlik/`.
   - **Falta o editor do Qlik**, se as abas foram coladas lá: deixar 022, 067, 042 e 076 iguais ao repositório e apagar a aba 055 e as duas DIAG.
2. **tra:** criar a aba `0728_EXPORTACAO_INDICADORES_MJ` depois da 0727 e rodar.
   - O 0728 tem a SUB `MJDeduplica` (2026-12-16): uma linha por `%OPERACOESKEY`, `%CASOSDATAKEY` e `%APREENSOESKEY`, na link table e nos fatos,
     antes de cada JOIN.
   - Conferir as linhas `INDICADORES_MJ: DUPLICIDADE ...`: valor maior que 0 indica onde a soma inflava. Se todas derem 0 e os números não baterem,
     a diferença está na regra, não em duplicidade.
   - Comparar com os arquivos de 08–09/12 pela tabela "Validação" do README.
3. **app:** abas 0321 e 077 e a página "Indicadores MJ" (README, "Aplicação").
4. Perguntas 1, 3, 4 e 5 do README continuam sem resposta. Prisões em flagrante: o próprio 0728 escolhe uma operação por evento (regra do 052).

Histórico da proposta abandonada (medições, cenário A): `artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/README.md`.

**Tarefa seguinte (parada desde 2026-10-28): medidas mestras dos eventos operacionais** (`app/08_variaveis_de_medidas_mestras/082_...`), a partir das
métricas do `app/07_variaveis_de_metricas/073_...`.

- O 082 está sendo reescrito a partir do 081 (commit `3bd8353`, de ~19,6 mil para ~1,7 mil linhas, com SUBs). Situação em 2026-10-28:
  - já renomeadas: `GerarMedidasMestrasEventoOperacional6` (usa `$(vTemSelecaoDatasContextoFato)` e variantes `...DtMesAnoEven`) e
    `GerarTitulosERodapesEventosOperacionais`;
  - ainda com o **mesmo nome do 081**: `GerarMedidasSoPfKpi`, `GerarBlocoPorOperacaoHomologada`, `GerarBlocoPorOperacaoHomologadaApre`,
    `GerarBlocoCadastradas`. Se o 082 carregar depois do 081, essas SUBs são redefinidas;
  - os `CALL` ainda são os do 081 (`GerarMedidasMestrasDeflagracao6('OperacoesHomologadas', 'vOperHom')` etc.): **recriam as
    `vMedidaMestra*` de operações** e, se as SUBs redefinidas forem diferentes, sobrescrevem as medidas do 081. Trocar por aliases e
    radicais de eventos (`vEven*`, `vApre*`, `vCapt*`) e pelas SUBs renomeadas antes do reload que incluir o 082.
- O 073 está corrigido (colisão com o 072, `>` sobrando, SUBs, contagem de presos distintos por `nome_cpf_preso`) e **validado no reload
  em 2026-10-28** (só faltava apagar um `]` sobrando na linha 1138).
- Radicais do 073 a usar no 082: `vEvenBase`, `vEvenPf`/`Ext`/`Est` (+ `Exec`/`Info`/`Apoi`), `vEvenPr10Info`, `vEvenPr10Exec`;
  `vBaseApre`, `vApre*`; `vBaseCapt`, `vCapt*` (inclui `vCaptCGAP*`).
- `vEvenPr10Exec` = eventos PF de execução direta em unidade diferente da unidade do caso (`[Evento em Unidade Diferente do Caso] = {'Sim'}`)
  **que geraram prisão ou apreensão** (`[Evento com Prisão ou Apreensão] = {'Sim'}`; proposta de 2026-10-29 ainda não aplicada). Antes de voltar ao 082,
  aplicar essa proposta, que também corrige o `|` sobrando na linha 104 do 073.
- Datas dos eventos na link table: `Tipo da Data` = `'Evento Operacional'`, `'Evento Apreensão'`, `'Evento Prisão'`; campos próprios
  `[Ano do Evento ...]` nas dimensões 0715/0716/0717. Unidade: `unidade_participante` (`[Unidade Sigla do Evento Operacional]`).
- Avaliar se as métricas de eventos devem ter o corte de 2022 (como o 076) e o filtro por atributo de apreensão na métrica.

## 8. Decisões tomadas

Registrar aqui toda decisão relevante (data — decisão — motivo).

- 2026-09-30 — Usar o pipeline Qlik Agents com CLAUDE.md como memória do projeto — evitar repetir contexto entre sessões.
- 2026-09-30 — `inputs/` referencia os arquivos existentes em vez de copiá-los — evitar duplicação e divergência.
- 2026-10-09 — A arquitetura de 3 apps (ext extrai; tra transforma e faz toda a modelagem, inclusive a link table; app só carrega o modelo e define métricas e medidas mestras em variáveis) é intencional — a otimização da link table é feita no tra.
- 2026-10-09 — Manter só datas comuns na link table e abandonar as "datas específicas relacionadas" (ex.: apreensões das operações deflagradas no período) — a link table passou de 61 milhões de linhas e o app ficou lento; cada indicador conta de forma independente por período.
- 2026-10-09 — Correlações na link table pelo Caso (IPL) no formato `AAAA.NNNNNNN`, não pelo `Proc. Identificação` — o tipo do procedimento (IPL/FLA/TC/RE) muda durante a tramitação; a DIM_CASOS mantém o `Proc. Identificação` atual.
- 2026-10-09 — Unidade comum: unidade do caso para ePol e SIGACrim (a unidade da operação é sempre a do caso); Palas usa a `UNIDADE` da operação; eventos PF, externos e estrangeiros usam só a unidade do evento (unidade participante) — regra única por fonte.
- 2026-10-09 — Métricas 073 e medidas mestras 082 de eventos partem de modelos copiados de operações — não são erro; as métricas de eventos estão sendo escritas.
- 2026-10-14 — Cada bloco da link table leva só as chaves do próprio fato, sem LEFT JOIN com outros fatos (commit `668c9e5`) — eliminar o fan-out.
- 2026-10-15 — Excluir `Proc. Tipo = 'NC'` na deduplicação da DIM_CASOS (ext 051) e carregar a TEMP_DIM_CASOS com INNER JOIN (ext 101) — os NC originais não são apagados quando viram IPL e duplicariam o Caso (IPL).
- 2026-10-20 — Métricas do ePol (076) com data só mostram anos >= 2022 (variável `vAnoMinimoEpol`, com interseção `*=` com a seleção do usuário); métricas "Em Andamento" ficam sem esse corte — elas não têm histórico de datas e se referem à data da carga. Aplicado no `qlik/app/07_variaveis_de_metricas/076_...` em 2026-10-20.
- 2026-10-23 — IPLs anteriores a 2022 ficam no modelo só para dar atributos às investigações de apreensões, operações e eventos a partir de 2022; não entram em métricas. Anos < 2022 não são selecionáveis no app.
- 2026-10-23 — `app/08_.../082_VARIAVEIS_DE_MEDIDAS_MESTRAS_DE_EVENTOS_OPERACIONAIS.qvs` é cópia do 081 usada como modelo para as medidas mestras dos eventos — não é erro.
- 2026-10-23 — Distinguir **datas** de **filtros cruzados por atributo**: cada indicador conta pela sua própria data (sem "datas relacionadas"), mas um LEFT JOIN que leva a chave de outro fato é necessário quando as métricas de um fato precisam ser filtradas pelos atributos do outro. Na link table, a seleção só alcança as linhas que contêm a chave selecionada. Por isso o join do 067 (Casos_Data × operações SIGACrim) fica: sem ele, as métricas do ePol filtradas por operação (ex.: área de fronteira) zeram. (A alteração de 2026-12-14 foi abandonada em 2026-12-16; esta decisão continua valendo.)
- 2026-10-23 — Manter o limite de ano no app 076 mesmo com Casos_Data filtrado no tra 039 — as variantes por instauração usam `[Ano da Instauração]` de casos antigos que continuam no modelo por atributos; o limite também protege contra mudanças futuras no tra.
- 2026-10-27 — Chaves com o mesmo conteúdo devem ter o mesmo nome em todas as camadas (ex.: `%SUBCLASSESKEY` na link table e na DIM_TNBIA) — nome diferente isola a tabela no app sem gerar erro.
- 2026-10-24 — Filtro cruzado de alto volume vai para a métrica, não para a link table: quando o LEFT JOIN multiplicaria demais as linhas (ex.: Casos_Data × itens ePol = +5,5 milhões), usar `P()` sobre a chave comum (caso) e anular as seleções do outro domínio no set analysis.
- 2026-10-27 — Comparação entre dois campos da mesma linha (ex.: unidade participante × unidade do caso) é calculada no tra e gravada como campo do fato (`[Evento em Unidade Diferente do Caso]` no 068, via `ApplyMap` por IPL) — o set analysis não compara campos linha a linha e as linhas de eventos da link table não têm a unidade do caso; o campo não acrescenta linhas à link table. Validado em 2026-10-28.
- 2026-10-28 — Métricas de prisões em eventos (`vBaseCapt`/`vCapt*`, app 073) contam presos distintos (`Count(distinct nome_cpf_preso)`) — `Sum(nome_cpf_preso)` somava um campo de texto. Contagens de apreensões em eventos usam `distinct id_evento_apreensao`.
- 2026-10-29 — `vEvenPr10Exec` = eventos PF de execução direta, que geraram prisão **ou** apreensão, com lavratura em unidade diferente da do caso — o OU entre `houve_apreensao` e `houve_prisao` é calculado no tra 068 (`[Evento com Prisão ou Apreensão]`), porque o set analysis não faz OU entre campos na mesma lista de modificadores. Proposta: `artifacts/propostas/2026-10-29_FLAG_EVENTO_COM_PRISAO_OU_APREENSAO.md`.
- 2026-10-29 — `vEvenPr10Info` = eventos de qualquer tipo em que a unidade do evento presta informações (`prestacao_info`) e que geraram prisão ou apreensão feita por outras unidades ou forças — "por outras unidades/forças" já é garantido pela deduplicação (uma participação por unidade em cada evento), sem filtro extra. Mesma proposta.
- 2026-10-29 — As métricas de eventos usam só a `unidade_participante`; a `unidade_registradora` não entra — várias unidades registram o mesmo evento e a deduplicação (tra 032/033) não a considera.
- 2026-10-29 — Exportação `DESCAPITALIZACAO_POR_OPERACAO` (`.qvd` e `.csv`, formato numérico brasileiro) em `$(vCaminhoCORPDICORCOP)` para outros apps da COP, gerada no tra 063 antes do `StoreAndDrop` do `FATO_APREENSOES` — é o único ponto em que o fato completo e as TEMP com o `ID_OPERACAO` estão em memória. Soma só o `FATO_APREENSOES`, só apreensões com `ID_OPERACAO` não nulo (o nome pode ser nulo) e só operações homologadas (SIGACrim `ETAPAOPERACAO = 'Homologada'`; Palas todas). Validado. Proposta: `artifacts/propostas/2026-10-29_EXPORTACAO_DESCAPITALIZACAO_POR_OPERACAO.md`.
- 2026-11-04 — Exportação `DESCAPITALIZACAO_POR_OPERACAO`: (a) colunas `IPL_RE_Operacoes` (IPL + `RE_SEQUESTRO` da operação; RE só no SIGACrim, que vem separado por `:`) e `IPL_RE_Apreensoes` (IPLs distintos das apreensões), separados por vírgula e em ordem crescente; (b) só operações com `Sum([Valor Total Descapitalização]) > 0` (preceding load sobre o `GROUP BY`, no lugar do HAVING); (c) `IPL_RE_Apreensoes` só com apreensões que têm `[Valor Total Descapitalização] > 0` (`Exists`). Validado em 2026-11-06. O `IPL_RE_Apreensoes` vazio é esperado em operações do Palas sem IPL.
- 2026-10-29 — tra 062: campos `1 ... Imóveis` e `2 ... Móveis` estavam trocados (`VL_SEQUESTRO_VALOR_MOVEIS` × `..._ESTIMADO_IMOVEIS`); corrigidos. Não há colisão de `%APREENSOESKEY` entre Palas e ePol: o `ID_OPERACAO` do Palas tem o prefixo `'palas-'`.
- 2026-11-18 — Atribuição de `ID_OPERACAO_INTERVALOS` (tra 052): Caso = IPL ou cada RE da lista `RE_SEQUESTRO` (separador `:`); o IPL e os RE de
  uma operação compartilham a `DT_DEFLAGRACAO` dela; cada Caso tem um único conjunto de intervalos com todas as operações ligadas a ele (como IPL
  ou RE), sem prioridade do IPL sobre o RE; apreensão anterior à 1ª deflagração fica com a 1ª operação; empate no mesmo Caso e data fica com a
  operação mais recente (maior `DT_CADASTRO`, depois maior `ID_OPERACAO`), com diagnóstico; entram operações não homologadas que tenham
  `DT_DEFLAGRACAO` — regra repassada pela área de negócio.
- 2026-11-19 — Mesclagem ePol × CGPRE (tra 038, proposta `artifacts/propostas/2026-11-18_CORRECAO_038_MESCLAGEM_EPOL_CGPRE.qvs`,
  validada no reload: 615.659 linhas para 615.659 itens): a CGPRE é a fonte da verdade dos itens que tem; a linha do ePol sai se o
  `GestãoBens Item ID` está na CGPRE **ou** se a subclasse está entre as tratadas pela CGPRE. A família de desmembramento inteira **não** é
  excluída — no ePol o desmembramento também separa materiais diferentes (carregador, estojo, caixa, balança); 290 parentes ficam
  (`AUDIT_038_EPOL_PARENTES_CGPRE_MANTIDOS`). Pai extinto (ID da CGPRE que no ePol só existe como `Desmembramento Pai`): enriquecido pelo
  filho de mesma subclasse do item da CGPRE; senão, de subclasse tratada pela CGPRE; senão, qualquer filho; dentro da prioridade, a maior
  quantidade. Quantidades e valores do ePol desses itens ficam os do filho doador (decisão: manter assim). IDs compostos do SisCart
  (ex.: `326_643_2024_7_447`) sem correspondência no ePol (21.770) ficam só com os campos da CGPRE; a regra de migração para ID numérico
  é desconhecida.
- 2026-12-06 — Classificação automática das unidades (proposta `artifacts/propostas/2026-11-25_CLASSIFICACAO_UNIDADES/`, regras em
  `docs/DIMENSOES_NOVA_HIERARQUIAS.md`): a planilha HIERARQUIA_TECNICA_PF deixa de ser fonte; o tra 0720 gera a `DIM_HIERARQUIA_UNIDADE_CORP`
  (antiga DIM_HIERARQUIA_TECNICA) pelos ancestrais da DIM_UNIDADE, e o 0721 aplica as mesmas regras ao texto da `Unidade Sigla do Caso`
  (sufixo "do Caso"). Tipo da Unidade não sobreposto: Bases > Descentralizadas > Superintendências com/sem Descentralizadas (SR sem nenhuma DPF:
  DF, AL, SE) > Centrais. `[SR]` só para a SR e subunidades (nula em DPF e bases); `[DPF]` só para a DPF e subunidades (nula em bases); estado
  inteiro = UF. Campos de unidade com a sigla completa; `[Unidade Sigla Raiz]` saiu; "PJ" saiu dos nomes das especializadas. Listas em variáveis
  no 0720 (`vListaEspecializadas`, `vListaBases`, `vListaBasesComAvancadas` = FICCO, com `LET`/`Chr(39)` porque o `SET` tira as aspas de uma
  string única). Bases avançadas da FICCO (`*/FICCO/*`) são bases independentes, inclusive BAVAG e BACAS, que na hierarquia ficam sob DPF.
  BASEQUADRANTE e BRBA saíram da lista de bases (gabarito v11). PJ: bases; ramo DRPJ nas SR; nas DPF, DELEX NPJ, com DPJ só o ramo DPJ, sem
  DPJ tudo; centrais só CINQ/CGINQ, CGCINT, CGAIN. Validado em 2026-12-06: 4.712 unidades, igual ao gabarito v11 em tipo e PJ/NPJ (9 divergências
  esperadas: 3 unidades novas e 6 `#N/D` de Unificada); app sem chave sintética; SR + DPF + Base = efetivo de `SR/PF/*` (13.686).
- 2026-10-23 — Casos_Data carregado só a partir de 2022 (tra 039, `vAnoMinimoAnalise` no tra 021) — linhas anteriores não entram em nenhuma métrica.
- 2026-12-14 — **[SEM EFEITO: proposta abandonada em 2026-12-16]** **Operação no Casos_Data, por grupo de indicador** (regra da área de negócio; proposta
  `artifacts/propostas/2026-12-10_OPERACAO_NO_CASOS_DATA/`). Muda a decisão de 2026-10-23 sobre o join do 067.
  - **Uma operação por linha:** `vPrisEmFlagr`, `vPrisEmFlagrInt`, `vPrisEmFlagrExt`, `vIndiciam`, `vIndiciamEmAreaFront`, `vFlaInst`, `vFlaInstInt`,
    `vFlaInstExt`, `vTcoInst`, `vTcoEnce`. São fatos que, se ocorreram numa operação, ocorreram em uma só; interessa saber quantos cada operação teve.
  - **Todas as operações do Caso** (LEFT JOIN do 067 mantido): `vIplInst`, `vIplInstInicProp`, `vIplRelat`, `vIplSoluc`, `vIplComAutIdent`, `vIplNaoCrime`,
    `vIplNaoSoluc`, `vReRecAtivInst`, `vReRecAtivRelat` (e durações e percentuais). Um IPL instaurado pode ser base de várias operações, um relatório
    encerra várias, um RE pode ser usado em várias.
  - A mesma linha poderia estar nos dois grupos (na medição de 2026-12-16, nenhuma está; ver o cenário A abaixo). Por isso a link table leva dois vínculos, no campo `[Vínculo da Operação]`: `'Operações do Caso'` (todas as
    linhas × todas as operações do Caso) e `'Operação Atribuída'` (uma linha por `Proc_Data ID` do primeiro grupo). Cada métrica do 076 filtra o seu.
  - Operação atribuída (tra 055), como nas apreensões (051 → 052): 1º, só para prisão em flagrante, o evento PF de prisão `FLAGRANTE` do mesmo IPL
    (menor diferença de presos, depois de dias, depois menor `Proc_Data ID`; sem limite de dias; `dt_prisao` em `DD/MM/AAAA`); 2º, para o resto do grupo
    (indiciamentos, flagrantes instaurados, TC), o intervalo de deflagrações do 052, inclusive a regra "antes da 1ª deflagração fica com a 1ª operação".
    Não há evento PF equivalente ao indiciamento.
  - (2026-12-15) O flagrante instaurado **herda a operação da prisão em flagrante** do mesmo Caso mais próxima na data (origem
    `PRISAO_FLAGRANTE`), para a prisão e a instauração do mesmo flagrante ficarem na mesma operação; sem prisão com operação, vale o intervalo.
  - (2026-12-15) O pareamento evento × linha é feito em **rodadas** (até 5; `vCdRodadasPareamento`): eventos e linhas que sobraram tentam de novo
    entre si. Com 1 rodada, igual ao 051.
  - Operações: SIGACrim (IPL e cada RE de `RE_SEQUESTRO`) e Palas 2022–2023 (só IPL; o Palas não tem RE nem `DT_CADASTRO`), nos dois vínculos.
    Os RE no vínculo "todas as operações do Caso" foram confirmados em 2026-12-15 (antes o join usava só o IPL).
    O 052 (apreensões) continua sem o Palas, pela regra própria das descapitalizações da época do Palas (ver o cabeçalho do 061).
  - `vIndiciamEmAreaFront` passa a ser "indiciamento cuja operação atribuída é de fronteira", não "Caso com alguma operação de fronteira".
- 2026-12-16 — **[SEM EFEITO: proposta abandonada em 2026-12-16]** **Cenário A no vínculo `'Operações do Caso'`** (tra 067 da proposta `2026-12-10_OPERACAO_NO_CASOS_DATA`, `WHERE` no passo 1):
  fica fora desse vínculo a linha do Casos_Data que está no alcance do 055 (`ORIGEM_ID_OPERACAO_CASOS_DATA` preenchida) **e** não tem nenhum campo
  contado pelas métricas do vínculo no 076 (`IPL Instaurado ID`, `IPL Relatado ID`, `IPL Solucionado`, `IPL Autoria Identificada`, `IPL Não Crime`,
  `IPL Não Solucionado`, `RE Instaurado ID`, `RE Relatado ID`); ela fica só na `'Operação Atribuída'` — a cópia não entraria em nenhuma métrica.
  Medição: nenhuma linha do alcance tem esses campos; saem 252.208 linhas e o bloco Casos_Data fica com ≈ 1.299.148 (+0,4% sobre hoje, contra +19,9%).
  A condição é por campo: métrica nova em `'Operações do Caso'` com outro campo do Casos_Data exige acrescentar o campo ao `WHERE` do 067.
  Os filtros de vínculo do 076 ficam, mesmo redundantes hoje. **Cenário B não adotado** (tirar da link table as 553.675 linhas sem campo de nenhuma
  métrica, −43,6%): elas deixariam de responder a filtros de data, unidade e operação, e outros campos do Casos_Data poderão ser usados no futuro
  (`IPL Perícia` e `IPL Laudo Conclusivo` já são usados no front-end).
- 2026-12-16 — **Proposta 2026-12-10 (operação no Casos_Data) abandonada**: os números não bateram e o relatório do MJ tem prazo. As decisões de
  2026-12-14 e de 2026-12-16 (cenário A) sobre o Casos_Data **ficam sem efeito**. Volta a valer a decisão de 2026-10-23: o 067 liga cada linha a todas as
  operações SIGACrim do Caso, e o erro do join do Palas continua aberto. A tabela do MJ (0728) escolhe sozinha uma operação por prisão em flagrante e
  força uma linha por chave em cada bloco (SUB `MJDeduplica`).
- 2026-12-16 — **Tabela do MJ (0728) sem duplicidade por construção**: em cada bloco, uma linha por chave do fato (`%OPERACOESKEY`, `%CASOSDATAKEY`,
  `%APREENSOESKEY`), na link table e no fato **antes** de cada JOIN; fica a primeira linha de cada chave (`Not Exists`). O motivo: o `LOAD DISTINCT`
  não garante uma linha por chave (unidade do caso ou IPL diferentes), e um fato com linha repetida duplica mandados e valores no JOIN.
  As linhas removidas aparecem no TRACE `DUPLICIDADE ...`, para achar a origem no tra.
- 2026-12-17 — **Tabela do MJ (0728), resposta aos questionamentos do MJ.**
  - Colunas `IPL_ANONIMIZADO` (Caso da `DIM_CASOS` do tra) e `ID_ITEM_ANONIMIZADO` (`GestãoBens Item ID`), por sigilo: `Hash256` com sal secreto, lido
    de `MJ_SAL_ANONIMIZACAO.txt` em `vCaminhoTransformadosV3`. O sal nunca vai para o repositório, e sem sal válido o reload para.
  - Operações do Caso = IPL + cada RE de `RE_SEQUESTRO`, como no 052. Usadas para escolher a operação da prisão em flagrante; a quantidade continua
    sendo `[Proc_Data Prisão]` do Casos_Data.
  - Drogas, uma linha por item.
  - Diagnóstico interno `DIAG_MJ_LINHAS_SEM_OPERACAO.csv`, com Caso e item em claro, só na pasta do NGE.
  - Motivo: o CSV não tinha identificador, e itens distintos pareciam linhas repetidas.
- 2026-12-17 — **Formato da quantidade na tabela do MJ (0728).** As linhas intermediárias usam o campo `MJ_QTD`; o campo `QTD` só existe na tabela
  final e no diagnóstico, como `Num(MJ_QTD, '#.##0,00####')`.
  - Motivo: no Qlik, valores iguais de um mesmo campo guardam a primeira representação em texto carregada. Com `QTD` já preenchido a partir do
    campo de origem, o `Num()` final era ignorado e o CSV saía com `R$ 49.315,00` (texto) em vez de `49.315,00`.
  - Regra: para reformatar um número na carga, gravar o valor com outro nome de campo e só criar o campo definitivo na última tabela.
- 2026-12-14 — `vTcoInst` contar `[Proc_Data Flagrante Instaurado ID]` (e não `[Proc_Data TC Instaurado ID]`) está correto pela regra de negócio — não é erro.
