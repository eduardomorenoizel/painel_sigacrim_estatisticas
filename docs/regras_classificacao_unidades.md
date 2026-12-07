# Regras para classificação das categorias das unidades e criação da Unidade Sigla Unificada

> **Situação em 2026-12-06:** implementado e validado no reload. O texto abaixo registra a discussão original.
> Os nomes de campos e os tipos foram revistos em [DIMENSOES_NOVA_HIERARQUIAS.md](DIMENSOES_NOVA_HIERARQUIAS.md):
> - tabela `DIM_HIERARQUIA_UNIDADE_CORP`;
> - tipos Bases, Descentralizadas, Superintendências com/sem Descentralizadas e Centrais;
> - campos `[SR]`, `[DPF]`, `[Base]` e `[Especializada]`;
> - sigla completa nos campos de unidade, sem a Sigla Raiz.
>
> Mudanças em relação ao texto abaixo:
> - BASEQUADRANTE e BRBA não são bases (gabarito v11);
> - as bases avançadas da FICCO são bases independentes.
>
> Regras finais no cabeçalho do `artifacts/propostas/2026-11-25_CLASSIFICACAO_UNIDADES/0720_DIM_HIERARQUIA_TECNICA.qvs`.
> Decisão registrada no CLAUDE.md, seção 8, em 2026-12-06.

## Classificação das categorias das unidades

Cheguei a conclusão de que todo o trabalho de tradução de lógicas atualmente constantes nas fórmulas da planilha excel, da qual muitos dos resultados não estavam atendendo às lógicas que eu tinha em mente, conforme `docs/spec_regras.md`,   `docs/inventario_regras.csv` e `docs/inventario_formulas.csv` (gerados por `scripts/extrair_formulas_excel.py`, 2026-10-31) tornou-se irrelevante, pois a planilha excel original foi criada para agregar indicadores e métricas das unidades com suas subunidades da DIM_UNIDADE `qlik\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs`, considerando as 4 categorias de unidades (Unidades Centrais, Unidades Regionais, Unidades Descentralizadas e Bases), e também para categorizar cada uma dessa unidades como PJ, que são as unidades investigativas, e NPJ que são as unidades não investigativas.

Contudo, eu passei a utilizar a função HierarchyBelongsTo no DIM_UNIDADE_SUBUNIDADE 
`qlik\tra\07_dimensoes\0722_DIM_UNIDADE_SUBUNIDADE.qvs` para agregar os indicadores e o efetivo de uma unidade com suas subunidades e grande parte da planilha deixou de fazer sentido, com exceção da categorização das unidades (Unidades Centrais, Unidades Regionais, Unidades Descentralizadas e Bases), tanto é que o campo Unidade com Subunidades não vinha da planilha mas do HierarchyBelongsTo.

Eu também continuei utilizando a planilha para categorizar de forma manual todas as unidades da PF em PJ e NPJ - um trabalho hercúleo, considerando que existem parâmetros objetivos para tanto, que apesar de poderem mudar, são bastante objetivos: 

1. unidades regionais subordinadas à DRPJ, incluindo a própria DRPJ, 
2. todos os setores das unidades descentralizadas que não possuírem DPJ na sua estrutura
3. somente os setores subornidados às DPJ, incluindo a própria, das unidades descentralizadas que possuírem DPJ e
4. todas as bases e suas subunidades

Então vamos abandonar o planejamento anterior e iniciar outro planejamento novo com dois objetivos, com os requisitos abaixo descritos para cada um:

	1) categorizar as unidades em 4 categorias não superpostas (Unidades Centrais, Unidades Regionais, Unidades Descentralizadas e Bases)
	2) Categorizar todas as unidades em PJ ou NPJ, de acordo com o critério atual
    3) Refatorar o campo Unidade Sigla Unificada

### 1 categorizar as unidades em 4 categorias não superpostas (Unidades Centrais, Unidades Regionais, Unidades Descentralizadas e Bases):

Devido à hierarquia das unidades da PF no DIM_UNIDADE `qlik\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs`, eu preciso criar parâmetros para diferenciar os tipos de unidade de forma a agregar as metricas e os indicadores especificos de cada um dos 4 tipos de unidade sem que as métricas se superponham:

Existem 4 tipos de unidades:
 
	1) Unidades Centrais, que são as Diretorias com suas subunidades e o gabinete do DG com seus órgãos de assessoria, com a sigla terminando em '/PF' ('*/PF')
	2) Unidades regionais, as chamadas superintendências, com  a sigla terminando em 'SR/PF/UF', sendo UF a sigla do estado, por exemplo '*SR/PF/PA' para Superintendência Regional da Polícia Federal no Pará, onde estão as delegacias especializadas comp or exemplo a 'DRE/DRPJ/SR/PF/PA' para Delegacia de Repressão a Entorpecentes da Delegacia Regional de Polícia Judiciária da Superintendência Regional da Polícia Federal no Pará
	3) Unidades ou delegacias descentralizadas, que são as delegacias do interior, com a sigla terminando em 'DPF/???(sigla da cidade)/UF(sigla do estado)', como por exemplo 'DPF/TBA/AM' para Delegacia de Polícia Federal em Tabatinga no Amazonas;
	4) Bases, que são unidades que podem estar tanto dentro de superintendência quanto dentro de delegacias do interior e são identificadas por denominações especificamente previamente listadas, como FICCO, GISE, BRBA, LAFIN, e que têm essas siglas embutidas nas siglas de suas unidades como por exemplo, GISE/SR/PF/MT, ou FICCO/DPF/CAS/SP

Como se vê, há um problema ao utilizar somente a função HierarchyBelongsTo, pois, pela hierarquia das unidades da DIM _UNIDADE `qlik\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs`, as superintendências são as unidades superiores tanto das suas unidades regionais internas das superintendências, incluindo tanto as delegacias especializadas como a DRE/DRPJ/SR/PF/PA, quanto das unidades descentralizadas como por exemplo a DPF/SNM/PA, quanto das bases como por exemplo a FICCO/DRPJ/SR/PA.

Se eu quiser agregar os indicadores e métricas e estatísticas de um Estado, o hierarchybelongsto funciona porque todas as unidades do Estado (unidades regionais, unidades descentralizadas e bases) estão subordinadas à superintendência.

Eu consigo, pela sigla da base, previamente definida ou parametrizada, e utilizando a função hierarchybelongsto, agregar os indicadores das bases.

Mas, utilizando somente a hierarquia da DIM_UNIDADE `qlik\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs` e a função hierarchybelongsto `qlik\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs`, eu não consigo auferir os indicadores somente das Unidades Regionais sem as delegacias descentralizadas e sem as bases), pois todas são subornidadeas hierarquicamente à superintendência e muitas bases são subordinadas às superintendências e outras às delegacias.

Eu também não consigo auferir os indicadores somente das unidades descentralizadas, pois muitas bases são subornidadas a elas.

Foi por isso que eu criei vários subterfúgios na planilha excel, para classificar as unidades nessa 4 categorias (unidades centrais, unidades regionais, unidades descentralizadas, bases)de forma que eu pudesse encontrar os indicadores de cada uma dessas categorias sem que houvesse sobreposição e sem contar indicadores duas vezes em duas classes.

Por isso,

1. para medir as estatísticas do Estado, eu utilizaria somente a unidade sigla da SR respectiva ou simplesmente a "Unidade Estado UF" do estado, pois todas as unidades do estado têm a mesma UF
2. para medir as estatísticas das superintendência SR eu teria que utilizar todas as unidades que ficam na própria SR, excluindo as delegacias descentralizadas DPF e as bases
3. para medir as estatísticas das delegacias especializadas, tais como (DELECOR, DELEFAZ...) eu teria que utilizar somen te as subordindasdas às unidades sigla das descentralizadas
4. para medir as estatísticas das descentralizadas eu teria que excluir as bases.

### 2 Categorizar todas as unidades em PJ ou NPJ, de acordo com o critério atual

No Encontro Nacional de DRPJ 2026, ficou ajustado que as unidades categorizada como PJ seriam:

	1) As DRPJ e todas suas subunidades
	2) Todas as unidades das delegacias descentralizadas que não tiverem DPJ
	3) AS DPJ e suas subunidades nas unidades decentralizadas que tiverem DPJ



### 3 Criar Unidades Sigla Unificada

o campo Unidade Sigla Unificada deve conter somente o primeiro substring do da unidade sigla

## Analisar arquivo `HIERARQUIA_TÉCNICA_PF.csv` para extrair as regras para serem implemntadas em códigos qliksense

Fiz uma atualização do arquivo excel, que exportei em `HIERARQUIA_TÉCNICA_PF.csv`, onde eu manualmente:

	1) categorizei as unidades em 4 categorias não superpostas (Unidades Centrais, Unidades Regionais, Unidades Descentralizadas e Bases)
	2) Categorizei todas as unidades em PJ ou NPJ, de acordo com o critério atual
    3) Refatorei o campo Unidade Sigla Unificada

Agora peço que analise o `HIERARQUIA_TÉCNICA_PF.csv` e a partir das regras aqui descritas e a partir das regras extraidas do .csv em anexo, monte um script que carregue as unidades da PF e faça essas três tarefas de forma automatizada.





Esclarecimento:

Na modelagem, existem dois tipos de unidades:

as Unidades Sigla do Caso, que são extraídas do "Proc. Unidade Exercício" da DIM_CASOS a partir do "Proc. Identificação"
as Unidade Sigla que vem da DIM_UNIDADE

Vamos permanecer assim, pois quando uma Unidade é extinta, o Caso permanece vinculado à unidade extinta e é incerto quando será atualizada a "Proc. Unidade Exercício").

Por outro lado, para medir o efetivo das unidades, é imprescindível a utilização da "Unidade Sigla" da DIM_UNIDADE, 

Também, as correlações são feitas através das "Unidade Sigla" e não pela "Unidade ID", porque muitas tabelas não tem o campo "Unidade ID", além disso tem o problema da extinção da Unidade.


Respostas às perguntas:

O CSV é só o gabarito de comparação, como recomendo, ou deve ser carregado como fonte no lugar do xlsx?
O CSV é só o gabarito de comparação.

As DPJ já existem como unidades ativas na DIM_UNIDADE? Se não existirem, a regra das DPJ ainda não tem efeito.
Corrigi o CSV e agora os campos todos estão preenchidos e todas as unidades foram carregadas da DIM_UNIDADE, pois o excel de onde saiu o CSV carrega as unidades do CALL StoreCsv('DIM_UNIDADE', '$(vCaminhoTabelasTeste)' & 'COM_HIERARQUIA_') do `\tra\07_dimensoes\0719_DIM_UNIDADES_DIM_UNIDADE.qvs` e eu faço a comparação via PROCX para saber as unidasdes novas e as unidases extintas.
Peço que analise o `C:\Users\eduardo.emi\GitHubProjects\HIERARQUIA_TECNICA_PF_v10.xlsx` para que entenda como eu carrego as unidades atuais na planilha COM_HIERARQUIA_DIM_UNIDADE e comparo com a planilha HIERARQUIA_TECNICA_PF para identificar as unidades novas e na HIERARQUIA_TECNICA_PF comparo com a planilha COM_HIERARQUIA_DIM_UNIDADE para identificar as unidades extintas. depois eu apago as unidades extintas da planilha HIERARQUIA_TECNICA_PF e completo com as unidades novas da  COM_HIERARQUIA_DIM_UNIDADE tudo manualmentre. acredito que essa tarefa possa ser substituída pela carga das unidades do DIM_UNIDADE e a classificação automática pelas regras

As Centrais são sempre NPJ, ou as 36 marcadas como PJ no CSV viram exceções?
As Centrais são sempre NPJ, com exceção das unidades da CINQ/DICOR (no futuro terá seu nome mudado para CGINQ)  da CGCINT/DIP e da CGAIN/COGER, pois essas unidades tem na sua estrutura NUPROC ou SEPROC que são os setores onde as investigações são cadastradas oficialmente

Sigla Unificada: as fórmulas por nível do documento se contradizem nas DPFs (o nível 5 dá GRE/DPJ e o nível 6 dá DPJ). Qual rótulo você espera para:
Eu devo ter errado na categorização manual que fiz, afinal errar é humano.

GRE/DPJ/DPF/CAS/SP = GRE
DEP/NUPROC/DPJ/DPF/FIG/PR = DEP
UFTI/DELEMIG/DREX/SR/PF/AP = UFTI
E o que é a "Exceção SCV"?
pode desconsiderar essa parte, é outro plano abandonado

A regra de PJ vale como está escrita, ou a DELEX (e o GCAP) é sempre NPJ?
A regra de PJ vale como está escrita, ou a DELEX (e o GCAP) é sempre NPJ

A lista de bases está completa? Hoje é FICCO, GISE, GIASE, GISECONT, BRBA, BABC, BAC, BEMIG, BASEPLATANOS, BASEQUADRANTE, BASELACOR e LAFIN-*.
sim está completa, apenas as FICCO ganharam as bases avançadas, mas que continuam sendo FICCO


Gostaria de alterar as nomenclaturas dos campos do DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO para explicitar bem a diferença que são unidades 'do caso'

[Tipo da Unidade do Caso] fica igual
[É Órgão Central] vira [É Unidade Central do Caso]
[Órgão Central] vira [Unidade Central do Caso]
[É Órgão Regional] vira [É Unidade Regional do Caso]
[Órgão Regional] vira [Unidade Regional do Caso]
[É Órgão Delegacia Descentralizada] vira [É Unidade da Delegacia Descentralizada do Caso]
[Órgão Delegacia Descentralizada] vira [Unidade da Delegacia Descentralizada do Caso]
[É Órgão Base] vira [É Unidade da Base do Caso]
[Órgão Base] vira [Unidade da Base do Caso]
[Base] vira [Base do Caso]
[É Delegacia Especializada PJ] vira [É Delegacia Especializada PJ do Caso]
[Órgão Especializada PJ] vira [Unidade da Especializada PJ do Caso]
[Delegacia Especializada PJ] vira [Delegacia Especializada PJ do Caso]
[É DELECIBER] vira [É DELECIBER do Caso]
[É DELECOR] vira [É DELECOR do Caso]
[É DELEFAZ] vira [É DELEFAZ do Caso]
[É DELEPAT] vira [É DELEPAT do Caso]
[É DELEPREV] vira [É DELEPREV do Caso]
[É DRE] vira [É DRE do Caso]
[É DELINST] vira [É DELINST do Caso]
[É DMA] vira [É DMA do Caso]
[É DELEINQUE] vira [É DELEINQUE do Caso]
[É FICCO] vira [É FICCO do Caso]
[É GISE] vira [É GISE do Caso]
[É BEMIG] vira [É BEMIG do Caso]
[Especializadas e Bases] vira [Especializadas e Bases do Caso]

Assim, teria que modificar as nomenclaturas também em todos os scripts posteriores do `app`

Gostaria que fizesse uma classificação análoga à DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO, para as Unidades Sigla vindas da DIM_UNIDADE, na DIM_HIERARQUIA_TECNICA:

    ,[É Unidade Central]
    ,[É Unidade Regional]
    ,[É Unidade Base]
    ,[É Unidade Descentralizada]
    ,[Unidade Sigla Raiz]
    ,[Unidade Sigla Unificada]
    ,[Unidade Central]
    ,[Unidade Central Investigativa]
    ,[Unidade Central Não Investigativa]
    ,[Unidade Regional]
    ,[Unidade Regional Investigativa]
    ,[Unidade Regional Não Investigativa]
    ,[Unidade Base]
    ,[Unidade Descentralizada]
    ,[Unidade Descentralizada Investigativa]
    ,[Unidade Descentralizada Não Investigativa]
    ,[PJ/NPJ]
    ,[Unidade PJ/NPJ]

Acrescenta: 

[Tipo da Unidade]
[É Unidade Delegacia Especializada PJ]
[Unidade Delegacia Especializada PJ]
[É Unidade DELECIBER]
[É Unidade DELECOR]
[É Unidade DELEFAZ]
[É Unidade DELEPAT]
[É Unidade DELEPREV]
[É Unidade DRE]
[É Unidade DELINST]
[É Unidade DMA]
[É Unidade DELEINQUE]
[É Unidade FICCO]
[É Unidade GISE]
[É Unidade BEMIG]
[Unidades Especializadas e Bases]

saem:
    ,[Unidade com Subunidades]
    ,[Unidade Central com Subunidades]
    ,[Unidade Regional com Subunidades]
    ,[Unidade Base com Subunidades]
	,[Unidade Descentralizada com Subunidades]
    ,[Unidade Sigla Abrangência Unificada]
    ,[Hierarquia Administrativa]
    ,[Hierarquia Técnica]
    ,[Unidade Abrangência]










Perguntas:

DELEX e GCAP: a sua resposta repetiu a pergunta. Vale (a) a regra escrita, em que numa delegacia sem DPJ tudo é PJ, inclusive DELEX e GCAP? Ou (b) DELEX e GCAP são sempre NPJ?
resposta:  DELEX e o GCAP é sempre NPJ
Tipo da Unidade: "Delegacia Especializada PJ" deve ser um valor próprio, como no 0721? Ou o campo fica só com as 4 categorias?
resposta: o campo fica com 4 categorias. "Delegacia Especializada PJ" no nosso contexto é a mesma coisa que "Delegacias Especializadas"
Unidade Delegacia Especializada PJ: deve conter o nome (DRE) ou a sigla (DRE/DRPJ/SR/PF/PA)?
resposta: somente nome DRE, mas prestar atenção pois na SR/PF/RJ existe uma unidade entre a DRE e a DRPJ chamada SCV por isso fica DRE/SCV/DRPJ/SR/PF/RJ, mas no campo fica somente DRE
CSV gabarito: o Qlik não enxerga C:\Users\eduardo.emi\GitHubProjects\. Pode colocar o CSV em $(vCaminhoTabelasCorpDicorNge)?
Resposta: coloquei já


o que vale é 

(a) O GCAP não tem regra própria. Numa delegacia sem DPJ ele é PJ, como todas as outras unidades. Numa delegacia com DPJ, fica NPJ quando está fora do ramo da DPJ. Nesse caso, GRA/PR e CAC/PR passam de NPJ para PJ.
Nas SRs não muda nada: os GCAP ficam sob a DREX e já são NPJ por estarem fora da DRPJ.
mais uma coisa que lembrei: nas delegacias descentraizadas que tem DPJ e DELEX tudo que não estiver nesses ramos é NPJ, ou seja, só é PJ o que está no ramo DPJ