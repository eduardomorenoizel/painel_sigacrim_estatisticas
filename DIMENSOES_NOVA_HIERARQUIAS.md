No excel de modelo atualmente, os campos [Unidade Central],[Unidade Central Investigativa],[Unidade Central Não Investigativa],[Unidade Regional],[Unidade Regional Investigativa],[Unidade Regional Não Investigativa],[Unidade Base],[Unidade Descentralizada],[Unidade Descentralizada Investigativa] e [Unidade Descentralizada Não Investigativa] contem somente uma cópia do campo [Unidade Sigla Raiz], que só fazia sentido na lógica anterior pela qual a planilha HIERARQUIA_TECNICA_V8 era carregada.
Contudo, pela lógica atual, o correto é que esses campos contenham o a unidade sigla da unidade completa e não somente a [Unidade Sigla Raiz].

 




 Unidade Central, Unidade Central Investigativa, Unidade Central Não Investigativa, Unidade Regional, Unidade Regional Investigativa, Unidade Regional Não Investigativa, Base, Unidade Descentralizada, Unidade Descentralizada Investigativa Unidade Descentralizada Não Investigativa, contém uma cópia da [Unidade Sigla Raiz]





[DIM_HIERARQUIA_TECNICA]:
LOAD DISTINCT
    [%UNIDADE_KEY]
    ,[Tipo da Unidade]
    ,[É Unidade Central] deve indicar se é uma unidade ou subunidade central
    ,[É Unidade Regional] deve indicar se é uma unidade ou subunidade regional
    ,[É Unidade Base] deve indicar se é uma unidade ou subunidade base 
    ,[É Unidade Descentralizada] deve indicar se é uma unidade ou subunidade de delegacia descentralizada
    ,[Unidade Sigla Raiz]
    ,[Unidade Sigla Unificada]
    ,[Unidade Central] deve conter todas as unidade ou subunidade central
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
    ,[É Unidade Delegacia Especializada PJ] - vira [É Unidade Delegacia Especializada] deve indica ser quaisquer unidades e subunidades das delegacias Especializadas
    ,[Unidade Delegacia Especializada PJ] - vira [Unidade Delegacia Especializada] deve indicar 

nova: [Delegacia Especializada PJ] deve conter a Unidade da Delegacia Especializada em todas as linhas que representam tanto a unidade quanto a subunidade da delegacia especializada

nova:

    ,[É Unidade DELECIBER]
    ,[É Unidade DELECOR]
    ,[É Unidade DELEFAZ]
    ,[É Unidade DELEPAT]
    ,[É Unidade DELEPREV]
    ,[É Unidade DRE]
    ,[É Unidade DELINST]
    ,[É Unidade DMA]
    ,[É Unidade DELEINQUE]
    ,[É Unidade FICCO]
    ,[É Unidade GISE]
    ,[É Unidade BEMIG]
    ,[Unidades Especializadas e Bases]
FROM [$(vCaminhoTransformadosV3)DIM_HIERARQUIA_TECNICA.qvd]
(qvd);

[DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO]:
LOAD
    [%UNIDADE_KEY]
    ,[Tipo da Unidade do Caso]
    ,[É Unidade Central do Caso]
    ,[Unidade Central do Caso]
    ,[É Unidade Regional do Caso]
    ,[Unidade Regional do Caso]
    ,[É Unidade da Delegacia Descentralizada do Caso]
    ,[Unidade da Delegacia Descentralizada do Caso]
    ,[É Unidade da Base do Caso]
    ,[Unidade da Base do Caso]
    ,[Base do Caso]
    ,[É Delegacia Especializada PJ do Caso]
    ,[Unidade da Especializada PJ do Caso]
    ,[Delegacia Especializada PJ do Caso]
    ,[É DELECIBER do Caso]
    ,[É DELECOR do Caso]
    ,[É DELEFAZ do Caso]
    ,[É DELEPAT do Caso]
    ,[É DELEPREV do Caso]
    ,[É DRE do Caso]
    ,[É DELINST do Caso]
    ,[É DMA do Caso]
    ,[É DELEINQUE do Caso]
    ,[É FICCO do Caso]
    ,[É GISE do Caso]
    ,[É BEMIG do Caso]
    ,[Especializadas e Bases do Caso]
FROM [$(vCaminhoTransformadosV3)DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO.qvd]
(qvd);
