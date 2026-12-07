# Hierarquia Técnica

## Mudar o nome da tabela [DIM_HIERARQUIA_TECNICA] para [DIM_HIERARQUIA_UNIDADE_CORP].

Mudar o nome da tabela [DIM_HIERARQUIA_TECNICA] para [DIM_HIERARQUIA_UNIDADE_CORP] alterando os trechos que forem necessários dos códigos EXT_, TRA_ e APP_

## Eliminar o texto 'PJ' dos nomes dos campos 

Todos os campos onde houver [\*Especializada PJ\*] eliminar o 'PJ' alterando os trechos que forem necessários sdos códigos EXT_, TRA_ e APP_

## Padronização com [Unidade Sigla] e não [Unidade Sigla Raiz]

No excel anterior, os campos [Unidade Central],[Unidade Central Investigativa],[Unidade Central Não Investigativa],[Unidade Regional],[Unidade Regional Investigativa],[Unidade Regional Não Investigativa],[Unidade Base],[Unidade Descentralizada],[Unidade Descentralizada Investigativa] e [Unidade Descentralizada Não Investigativa] continham somente uma cópia do campo [Unidade Sigla Raiz], que só fazia sentido na lógica anterior pela qual a planilha.

Pela lógica atual, o correto é que esses campos [Unidade Central],[Unidade Central Investigativa],[Unidade Central Não Investigativa],[Unidade Regional],[Unidade Regional Investigativa],[Unidade Regional Não Investigativa],[Unidade Base],[Unidade Descentralizada],[Unidade Descentralizada Investigativa] e [Unidade Descentralizada Não Investigativa] contenham a [Unidade Sigla] ou seja a unidade sigla completa:


## Padronização e parametrização dos campos das tabelas [DIM_HIERARQUIA_UNIDADE_CORP] e [DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO]:

### [DIM_HIERARQUIA_UNIDADE_CORP]:

#### Alterar:

- [Tipo da Unidade] deve conter 'Bases', 'Descentralizadas', 'Superintendências', 'Superintendências sem Descentralizadas' e 'Centrais'
- [É Unidade Regional] alterar para [É Unidade da SR]
- [É Unidade Base] alterar para [É Unidade da Base]
- [É Unidade Descentralizada] alterar para [É Unidade da DPF]
- [Unidade Central] deve conter a unidade sigla completa de quaisquer das Unidades Centrais
- [Unidade Central Investigativa] derivada da [Unidade Central]
- [Unidade Central Não Investigativa] derivada da [Unidade da Central]
- [Unidade Regional] alterar para [Unidade da SR] deve conter a unidade sigla completa de quaisquer das Unidades Regionais tanto das próprias unidades 'SR/PF/\*' quanto das suas subunidades '\*/SR/PF/\*', excluindo as Unidades das Bases
- [Unidade Regional Investigativa] alterar para [Unidade da SR Investigativa] derivada da [Unidade da SR] 
- [Unidade Regional Não Investigativa] alterar para [Unidade da SR Não Investigativa] derivada da [Unidade da SR] 
- [Unidade Base] alterar para [Unidade da Base] deve conter a unidade sigla completa de quaisquer das Unidades Base tanto as 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*' quanto de quaisquer das suas subunidades '\*/BEMIG/\*', '\*/GISE/\*', '\*/BABC/\*', '\*/BAC/\*', '\*/BASEPLATANOS/\*', '\*/FICCO/\*', '\*/GIASE/\*', '\*/LAFIN\*/\*', '\*/GISECONT/\*', '\*/BASELACOR/\*', '\*/\*/FICCO/\*'
- [Unidade Descentralizada] alterar para [Unidade da DPF] deve conter a sigla completa de quaisquer das Unidades Descentralizadas tanto as 'DPF/\*/\*' quanto de quaisquer das suas subunidades '\*/DPF/\*/\*', excluindo as Unidades das Bases
- [Unidade Descentralizada Investigativa] alterar para [Unidade da DPF Investigativa] derivada da [Unidade da DPF]
- [Unidade Descentralizada Não Investigativa] alterar para [Unidade da DPF Não Investigativa] derivada da [Unidade da DPF]
- [É Unidade Delegacia Especializada PJ] alterar para [É Unidade da Especializada]
- [Unidade Delegacia Especializada PJ] alterar para [Unidade da Especializada] deve conter a unidade sigla completa de quaisquer das Unidades das Delegacias Especializadas, tanto as 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' quanto de quaisquer das suas subunidades '\*/DELECIBER/\*','\*/DELECOR/\*','\*/DELEFAZ/\*','\*/DELEINQUE/\*','\*/DELEPAT/\*','\*/DELEPREV/\*','\*/DELINST/\*','\*/DMA/\*','\*/DRE/\*'.
- [É Unidade DELECIBER] alterar para [É Unidade da DELECIBER] deve conter 'Sim' quando a unidade for quaisquer 'DELECIBER/\*' ou quaisquer das suas subunidades '\*/DELECIBER/\*', excluindo as Unidades das Bases.
- [É Unidade DELECOR] alterar para [É Unidade da DELECOR] deve conter 'Sim' quando a unidade for quaisquer 'DELECOR/\*' ou quaisquer das suas subunidades '\*/DELECOR/\*', excluindo as Unidades das Bases.
- [É Unidade DELEFAZ] alterar para [É Unidade da DELEFAZ] deve conter 'Sim' quando a unidade for quaisquer 'DELEFAZ/\*' ou quaisquer das suas subunidades '\*/DELEFAZ/\*', excluindo as Unidades das Bases.
- [É Unidade DELEPAT] alterar para [É Unidade da DELEPAT] deve conter 'Sim' quando a unidade for quaisquer 'DELEPAT/\*' ou quaisquer das suas subunidades '\*/DELEPAT/\*', excluindo as Unidades das Bases.
- [É Unidade DELEPREV] alterar para [É Unidade da DELEPREV] deve conter 'Sim' quando a unidade for quaisquer 'DELEPREV/\*' ou quaisquer das suas subunidades '\*/DELEPREV/\*', excluindo as Unidades das Bases.
- [É Unidade DRE] alterar para [É Unidade da DRE] deve conter 'Sim' quando a unidade for quaisquer 'DRE/\*' ou quaisquer das suas subunidades '\*/DRE/\*', excluindo as Unidades das Bases.
- [É Unidade DELINST] alterar para [É Unidade da DELINST] deve conter 'Sim' quando a unidade for quaisquer 'DELINST/\*' ou quaisquer das suas subunidades '\*/DELINST/\*', excluindo as Unidades das Bases.
- [É Unidade DMA] alterar para [É Unidade da DMA] deve conter 'Sim' quando a unidade for quaisquer 'DMA/\*' ou quaisquer das suas subunidades '\*/DMA/\*', excluindo as Unidades das Bases.
- [É Unidade DELEINQUE] alterar para [É Unidade da DELEINQUE] deve conter 'Sim' quando a unidade for quaisquer 'DELEINQUE/\*' ou quaisquer das suas subunidades '\*/DELEINQUE/\*', excluindo as Unidades das Bases.
- [É Unidade FICCO] alterar para [É Unidade da FICCO] deve conter 'Sim' quando a unidade for quaisquer 'FICCO/\*' ou quaisquer das suas subunidades '\*/FICCO/\*'.
- [É Unidade GISE] alterar para [É Unidade da GISE] deve conter 'Sim' quando a unidade for quaisquer 'GISE/\*' ou quaisquer das suas subunidades '\*/GISE/\*'.
- [É Unidade BEMIG] alterar para [É Unidade da BEMIG] deve conter 'Sim' quando a unidade for quaisquer 'BEMIG/\*' ou quaisquer das suas subunidades '\*/BEMIG/\*'.
- [Unidades Especializadas e Bases] alterar para [Tipo da Especializada e da Base] deve conter:
    - as siglas 'DELECIBER','DELECOR','DELEFAZ','DELEINQUE','DELEPAT','DELEPREV','DELINST','DMA','DRE' para quaisquer das 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' e quaisquer de suas subunidades (Unidades das Especializadas), e
    - as siglas 'BEMIG', 'GISE', 'BABC', 'BAC', 'BASEPLATANOS', 'FICCO', 'GIASE', 'LAFIN', 'GISECONT', 'BASELACOR' para quaisquer das 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', e quaisquer de suas subunidades (Unidades das Bases)

#### Excluir:
- [Unidade Sigla Raiz]

#### Criar:

- [SR] deve conter somente as siglas 'SR/PF/\*' tanto para as próprias unidades 'SR/PF/\*' quanto para suas subunidades (Unidades das SR), excluindo as Unidades das Bases
- [DPF] deve conter somente as siglas 'DPF/\*/\*' tanto para as próprias unidades 'DPF/\*/\*' quanto para suas subunidades (Unidades das DPF), excluindo as Unidades das Bases
- [Especializada] deve conter somente as siglas 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' tanto para as próprias 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*', quanto para suas subunidades (Unidades das Especializadas), excluindo as Unidades das Bases
- [Tipo da Especializada] deve conter somente as siglas 'DELECIBER','DELECOR','DELEFAZ','DELEINQUE','DELEPAT','DELEPREV','DELINST','DMA','DRE' para quaisquer das 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' e suas subunidades (Unidades das Especializadas)
- [Base] deve conter somente as siglas 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*' tanto para as próprias 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', quanto para suas subunidades (Unidades das Bases)
- [Tipo da Base] deve conter somente as siglas 'BEMIG', 'GISE', 'BABC', 'BAC', 'BASEPLATANOS', 'FICCO', 'GIASE', 'LAFIN', 'GISECONT', 'BASELACOR' para quaisquer das 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', e suas subunidades (Unidades das Bases)
- [É unidade da BABC] deve conter 'Sim' quando a unidade for quaisquer 'BABC/\*' ou quaisquer das suas subunidades '\*/BABC/\*', excluindo as Unidades das Bases.
- [É unidade da BAC] deve conter 'Sim' quando a unidade for quaisquer 'BAC/\*' ou quaisquer das suas subunidades '\*/BAC/\*', excluindo as Unidades das Bases.
- [É unidade da BASEPLATANOS]  deve conter 'Sim' quando a unidade for quaisquer 'BASEPLATANOS/\*' ou quaisquer das suas subunidades '\*/BASEPLATANOS/\*', excluindo as Unidades das Bases.
- [É unidade da GIASE] deve conter 'Sim' quando a unidade for quaisquer 'GIASE/\*' ou quaisquer das suas subunidades '\*/GIASE/\*', excluindo as Unidades das Bases.
- [É unidade da LAFIN] deve conter 'Sim' quando a unidade for quaisquer 'LAFIN\*/\* ou quaisquer das suas subunidades '\*/FICCO/\*', excluindo as Unidades das Bases.
- [É unidade da GISECONT] deve conter 'Sim' quando a unidade for quaisquer 'GISECONT/\*' ou quaisquer das suas subunidades '\*/GISECONT/\*', excluindo as Unidades das Bases.
- [É unidade da BASELACOR] deve conter 'Sim' quando a unidade for quaisquer 'BASELACOR/\*' ou quaisquer das suas subunidades '\*/BASELACOR/\*', excluindo as Unidades das Bases.



### [DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO]:

#### Alterar:

- [Tipo da Unidade do Caso] deve conter 'Bases do Caso', 'Descentralizadas do Caso', 'Superintendências do Caso', 'Superintendências sem Descentralizadas do Caso', 'Centrais do Caso'
- [É Unidade Central do Caso]
- [Unidade Central do Caso] deve conter a unidade sigla completa de quaisquer das Unidades Centrais
- [É Unidade Regional do Caso] alterar para [É Unidade da SR do Caso]
- [Unidade Regional do Caso] alterar para [Unidade da SR do Caso] deve conter a unidade sigla completa de quaisquer das Unidades Regionais tanto das próprias unidades 'SR/PF/\*' quanto das suas subunidades '\*/SR/PF/\*', excluindo as Unidades das Bases
- [É Unidade da Delegacia Descentralizada do Caso] alterar para [É Unidade da DPF do Caso]
- [Unidade da Delegacia Descentralizada do Caso] alterar para [Unidade da DPF do Caso] deve conter a sigla completa de quaisquer das Unidades Descentralizadas tanto as 'DPF/\*/\*' quanto de quaisquer das suas subunidades '\*/DPF/\*/\*', excluindo as Unidades das Bases
- [Unidade da Base do Caso] deve conter a unidade sigla completa de quaisquer das Unidades Base tanto as 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*' quanto de quaisquer das suas subunidades '\*/BEMIG/\*', '\*/GISE/\*', '\*/BABC/\*', '\*/BAC/\*', '\*/BASEPLATANOS/\*', '\*/FICCO/\*', '\*/GIASE/\*', '\*/LAFIN\*/\*', '\*/GISECONT/\*', '\*/BASELACOR/\*', '\*/\*/FICCO/\*'
- [Base do Caso] alterar para [Tipo da Base do Caso] deve conter somente as siglas 'BEMIG', 'GISE', 'BABC', 'BAC', 'BASEPLATANOS', 'FICCO', 'GIASE', 'LAFIN', 'GISECONT', 'BASELACOR' para todas as 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', e suas subunidades (Bases do Caso)
- [É Delegacia Especializada PJ do Caso] alterar para [É Especializada do Caso]
- [Unidade da Especializada PJ do Caso] alterar para [Unidade da Especializada do Caso] deve conter a unidade sigla completa de quaisquer das Unidades das Delegacias Especializadas, tanto as 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' quanto de quaisquer das suas subunidades '\*/DELECIBER/\*','\*/DELECOR/\*','\*/DELEFAZ/\*','\*/DELEINQUE/\*','\*/DELEPAT/\*','\*/DELEPREV/\*','\*/DELINST/\*','\*/DMA/\*','\*/DRE/\*'.
- [Delegacia Especializada PJ do Caso] alterar para [Tipo da Especializada do Caso] deve conter somente as siglas 'DELECIBER','DELECOR','DELEFAZ','DELEINQUE','DELEPAT','DELEPREV','DELINST','DMA','DRE' para quaisquer das 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' e suas subunidades (Especializadas do Caso)
- [É DELECIBER do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELECIBER/\*' ou quaisquer das suas subunidades '\*/DELECIBER/\*', excluindo as Unidades das Bases.
- [É DELECOR do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELECOR/\*' ou quaisquer das suas - subunidades '\*/DELECOR/\*', excluindo as Unidades das Bases.
- [É DELEFAZ do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELEFAZ/\*' ou quaisquer das suas - subunidades '\*/DELEFAZ/\*', excluindo as Unidades das Bases.
- [É DELEPAT do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELEPAT/\*' ou quaisquer das suas - subunidades '\*/DELEPAT/\*', excluindo as Unidades das Bases.
- [É DELEPREV do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELEPREV/\*' ou quaisquer das suas - subunidades '\*/DELEPREV/\*', excluindo as Unidades das Bases.
- [É DRE do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DRE/\*' ou quaisquer das suas subunidades '\*/DRE/\*', excluindo as Unidades das Bases.
- [É DELINST do Caso] - [É Unidade DELINST] alterar para [É Unidade da DELINST] deve conter 'Sim' quando a - unidade for quaisquer 'DELINST/\*' ou quaisquer das suas subunidades '\*/DELINST/\*', excluindo as Unidades - das Bases.
- [É DMA do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DMA/\*' ou quaisquer das suas subunidades '\*/DMA/\*', excluindo as Unidades das Bases.
- [É DELEINQUE do Caso] deve conter 'Sim' quando a unidade for quaisquer 'DELEINQUE/\*' ou quaisquer das suas subunidades '\*/DELEINQUE/\*', excluindo as Unidades das Bases.
- [É FICCO do Caso] deve conter 'Sim' quando a unidade for quaisquer 'FICCO/\*' ou quaisquer das suas - subunidades '\*/FICCO/\*'.
- [É GISE do Caso] deve conter 'Sim' quando a unidade for quaisquer 'GISE/\*' ou quaisquer das suas subunidades - '\*/GISE/\*'.
- [É BEMIG do Caso] deve conter 'Sim' quando a unidade for quaisquer 'BEMIG/\*' ou quaisquer das suas subunidades '\*/BEMIG/\*'.
- [Especializadas e Bases do Caso] alterar para [Tipo da Especializada e da Base do Caso] deve conter:
    - as siglas 'DELECIBER','DELECOR','DELEFAZ','DELEINQUE','DELEPAT','DELEPREV','DELINST','DMA','DRE' para quaisquer das 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' e quaisquer de suas subunidades (Unidades das Especializadas), e
    - as siglas 'BEMIG', 'GISE', 'BABC', 'BAC', 'BASEPLATANOS', 'FICCO', 'GIASE', 'LAFIN', 'GISECONT', 'BASELACOR' para quaisquer das 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', e quaisquer de suas subunidades (Unidades das Bases)


#### Criar:

- [SR do Caso] deve conter somente as siglas 'SR/PF/\*' tanto para as próprias unidades 'SR/PF/\*' quanto para suas subunidades (SR do Caso)
- [DPF do Caso] deve conter somente as siglas 'DPF/\*/\*' tanto para as próprias unidades 'DPF/\*/\*' quanto para suas subunidades (DPF do Caso)
- [Especializada do Caso] deve conter somente as siglas 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*' tanto para as próprias 'DELECIBER/\*','DELECOR/\*','DELEFAZ/\*','DELEINQUE/\*','DELEPAT/\*','DELEPREV/\*','DELINST/\*','DMA/\*','DRE/\*', quanto para suas subunidades (Unidades das Especializadas do Caso)
- [Base do Caso] deve conter somente as siglas 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*' tanto para as próprias 'BEMIG/\*', 'GISE/\*', 'BABC/\*', 'BAC/\*', 'BASEPLATANOS/\*', 'FICCO/\*', 'GIASE/\*', 'LAFIN\*/\*', 'GISECONT/\*', 'BASELACOR/\*', '\*/FICCO/\*', quanto para suas subunidades (Unidades das Bases do Caso)
- [É BABC do Caso] deve conter 'Sim' quando a unidade for quaisquer 'BABC/\*' ou quaisquer das suas subunidades '\*/BABC/\*', excluindo as Unidades das Bases.
- [É BAC do Caso] deve conter 'Sim' quando a unidade for quaisquer 'BAC/\*' ou quaisquer das suas subunidades '\*/BAC/\*', excluindo as Unidades das Bases.
- [É BASEPLATANOS do Caso] deve conter 'Sim' quando a unidade for quaisquer 'BASEPLATANOS/\*' ou quaisquer das suas subunidades '\*/BASEPLATANOS/\*', excluindo as Unidades das Bases.
- [É GIASE do Caso] deve conter 'Sim' quando a unidade for quaisquer 'GIASE/\*' ou quaisquer das suas subunidades '\*/GIASE/\*', excluindo as Unidades das Bases.
- [É LAFIN do Caso] deve conter 'Sim' quando a unidade for quaisquer 'LAFIN\*/\* ou quaisquer das suas subunidades '\*/FICCO/\*', excluindo as Unidades das Bases.
- [É GISECONT do Caso] deve conter 'Sim' quando a unidade for quaisquer 'GISECONT/\*' ou quaisquer das suas subunidades '\*/GISECONT/\*', excluindo as Unidades das Bases.
- [É BASELACOR do Caso] deve conter 'Sim' quando a unidade for quaisquer 'BASELACOR/\*' ou quaisquer das suas subunidades '\*/BASELACOR/\*', excluindo as Unidades das Bases.


### Criar variável para as Especializadas

Criar uma variável para listar as especializadas caso haja alteração nos nomes, exclusão ou criação de novas, levando em consideração que a DRE e a DELEPAT na SR/PF/RJ faz parte da SCV ou seja DRE/SCV/DRPJ/SR/PF/RJ e DELEPAT/SCV/DRPJ/SR/PF/RJ


### Criar variável para as Bases

Criar uma variável para listar as bases caso haja alteração nos nomes, exclusão ou criação de novas, levando em consideração exceções como o caso das FICCO que tem tanto 'FICCO/\*' quanto \*/FICCO/\*' que tiveram subunidades na forma de 'Bases Avançadas' criadas em cidades do interior dos estados que são consideradas como Unidades independentes para efeitos da hierarquia, apesar de serem 'subunidades' das FICCO situadas nas capitais.