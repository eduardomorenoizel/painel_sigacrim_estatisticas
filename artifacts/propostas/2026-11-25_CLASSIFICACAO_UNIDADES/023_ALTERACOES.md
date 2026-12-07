# Alterações no app 023 (`app/02_subrotinas_variaveis_de_ambiente_e_efetivo/023_VARIAVEIS_DE_EFETIVO.qvs`)

Proposta de 2026-11-25, revista em 2026-12-06 conforme [docs/DIMENSOES_NOVA_HIERARQUIAS.md](../../../docs/DIMENSOES_NOVA_HIERARQUIAS.md).
São só dois tipos de mudança, listados abaixo. O restante do arquivo fica igual.

## 1. Trocas nos conjuntos `vConjServidores*` (substituir todas as ocorrências)

| Hoje | Passa a ser | Ocorrências | Motivo |
|---|---|---|---|
| `,[É Unidade Regional] = {'Sim'}` | `,[É Unidade da SR] = {'Sim'}` | 23 (L315 … L1628) | Campo renomeado. Vale para as Superintendências com e sem Descentralizadas, sem as DPF e as bases. |
| `,[É Unidade Descentralizada] = {'Sim'}` | `,[É Unidade da DPF] = {'Sim'}` | 23 (L322 … L1637) | Campo renomeado. Vale para a DPF e as subunidades dela, sem as bases. |
| `,[É Base] = {'Sim'}` | `,[É Unidade da Base] = {'Sim'}` | 23 (L329 … L1646) | `[É Base]` não existe no modelo, então esses filtros nunca funcionaram. |
| `,[É Delegacia Especializada PJ] = {'Sim'}` | `,[É Unidade da Especializada] = {'Sim'}` | 23 (L336 … L1655) | O campo antigo vinha da unidade **do caso** (0721). O efetivo precisa da unidade da DIM_UNIDADE (0720). |

Ficam como estão: `[É Unidade Central]` (48 ocorrências) e `[PJ/NPJ]`. Os nomes são os mesmos, e os valores agora vêm da classificação automática.

Para não errar na substituição, use a busca exata com `[` e `]`. Assim, `[É Unidade Regional]` não pega `[É Unidade Regional do Caso]`, que não aparece no 023.

Os nomes das variáveis (ex.: `vConjServidoresPFDelegaciasEspecializadasPJ`) ficam como estão, para não quebrar quem as usa.

## 2. Bloco `vConjTotalComRelUnidades` (L210-286): substituir inteiro

Mudanças em relação ao bloco atual:
- Saem `[Hierarquia Administrativa]`, `[Hierarquia Técnica]`, `[Unidade Abrangência]` e `[Unidade Sigla Raiz]`, que não existem mais.
- Saem `[É Base]` (nunca existiu) e o `[Unidade PJ/NPJ]` duplicado. Ele volta uma vez só, abaixo.
- Entram os campos da `DIM_HIERARQUIA_UNIDADE_CORP` (tra 0720) e da `DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO` (tra 0721) com os nomes novos.

```
SET vConjTotalComRelUnidades= 
    [Base]
    ,[Base do Caso]
    ,[Caminho Unidade Sigla]
    ,[Descrição Unidade Sigla]
    ,[DPF]
    ,[DPF do Caso]
    ,[É BABC do Caso]
    ,[É BAC do Caso]
    ,[É BASELACOR do Caso]
    ,[É BASEPLATANOS do Caso]
    ,[É BEMIG do Caso]
    ,[É DELECIBER do Caso]
    ,[É DELECOR do Caso]
    ,[É DELEFAZ do Caso]
    ,[É DELEINQUE do Caso]
    ,[É DELEPAT do Caso]
    ,[É DELEPREV do Caso]
    ,[É DELINST do Caso]
    ,[É DMA do Caso]
    ,[É DRE do Caso]
    ,[É Especializada do Caso]
    ,[É FICCO do Caso]
    ,[É GIASE do Caso]
    ,[É GISE do Caso]
    ,[É GISECONT do Caso]
    ,[É LAFIN do Caso]
    ,[É Unidade Central]
    ,[É Unidade Central do Caso]
    ,[É Unidade da BABC]
    ,[É Unidade da BAC]
    ,[É Unidade da Base]
    ,[É Unidade da Base do Caso]
    ,[É Unidade da BASELACOR]
    ,[É Unidade da BASEPLATANOS]
    ,[É Unidade da BEMIG]
    ,[É Unidade da DELECIBER]
    ,[É Unidade da DELECOR]
    ,[É Unidade da DELEFAZ]
    ,[É Unidade da DELEINQUE]
    ,[É Unidade da DELEPAT]
    ,[É Unidade da DELEPREV]
    ,[É Unidade da DELINST]
    ,[É Unidade da DMA]
    ,[É Unidade da DPF]
    ,[É Unidade da DPF do Caso]
    ,[É Unidade da DRE]
    ,[É Unidade da Especializada]
    ,[É Unidade da FICCO]
    ,[É Unidade da GIASE]
    ,[É Unidade da GISE]
    ,[É Unidade da GISECONT]
    ,[É Unidade da LAFIN]
    ,[É Unidade da SR]
    ,[É Unidade da SR do Caso]
    ,[Especializada]
    ,[Especializada do Caso]
    ,[GestãoBens Apreensão Unidade Cidade]
    ,[GestãoBens Apreensão Unidade Sigla]
    ,[GestãoBens Apreensão Unidade UF]
    ,[ID_UNIDADE]
    ,[Nível]
    ,[Pertence a Unidade ID]
    ,[Pertence a Unidade Sigla]
    ,[PJ/NPJ]
    ,[Proc. Unidade Exercício]
    ,[Proc. Unidade UF]
    ,[Servidor Unidade Exercício]
    ,[Servidor Unidade Lotação]
    ,[SR]
    ,[SR do Caso]
    ,[Tipo da Base]
    ,[Tipo da Base do Caso]
    ,[Tipo da Especializada]
    ,[Tipo da Especializada do Caso]
    ,[Tipo da Especializada e da Base]
    ,[Tipo da Especializada e da Base do Caso]
    ,[Tipo da Unidade]
    ,[Tipo da Unidade do Caso]
    ,[Unidade Adicional Fronteira]
    ,[Unidade Central]
    ,[Unidade Central do Caso]
    ,[Unidade Central Investigativa]
    ,[Unidade Central Não Investigativa]
    ,[Unidade Circunscrição]
    ,[Unidade Circunscrição Município Sede]
    ,[Unidade Circunscrição UF Sede]
    ,[Unidade Conduz IPL]
    ,[Unidade da Base]
    ,[Unidade da Base do Caso]
    ,[Unidade da DPF]
    ,[Unidade da DPF do Caso]
    ,[Unidade da DPF Investigativa]
    ,[Unidade da DPF Não Investigativa]
    ,[Unidade da Especializada]
    ,[Unidade da Especializada do Caso]
    ,[Unidade da SR]
    ,[Unidade da SR do Caso]
    ,[Unidade da SR Investigativa]
    ,[Unidade da SR Não Investigativa]
    ,[Unidade de Fronteira do Caso]
    ,[Unidade Dotação]
    ,[Unidade Email]
    ,[Unidade Endereço]
    ,[Unidade Endereço CEP]
    ,[Unidade Endereço UF]
    ,[Unidade Estado Nome]
    ,[Unidade Estado UF]
    ,[Unidade ID]
    ,[Unidade Lotação Sigla]
    ,[Unidade Município IBGE]
    ,[Unidade Município Nome]
    ,[Unidade Organizacional]
    ,[Unidade PF Área]
    ,[Unidade PJ/NPJ]
    ,[Unidade Região]
    ,[Unidade Responsável ID]
    ,[Unidade Responsável Sigla]
    ,[Unidade Responsável UF]
    ,[Unidade Sigla]
    ,[Unidade Sigla da Operação]
    ,[Unidade Sigla do Caso]
    ,[Unidade Sigla Superior]
    ,[Unidade Sigla Unificada]
    ,[Unidade Sigla1]
    ,[Unidade Sigla2]
    ,[Unidade Sigla3]
    ,[Unidade Sigla4]
    ,[Unidade Sigla5]
    ,[Unidade Sigla6]
    ,[Unidade SIORG]
    ,[Unidade Tipo]
    ,[Unidade UF]
    ,[Unidade UF da Operação]
    ,[Unidade UF do Caso]
    ,[UNIDADE_OPERACAO]
;
```

Observação: hoje a `vConjTotalComRelUnidades` só é definida; nenhum script do `app` a usa. A atualização serve para não deixar nomes que não existem mais.

## 3. Busca feita no restante do `app`

Em 2026-12-06, só o 023 e o 052 usam os campos renomeados ou removidos. Nenhum script de `app/07_variaveis_de_metricas` nem de `app/08_variaveis_de_medidas_mestras` os usa.

**Fora do repositório:** os objetos do front-end (pastas, gráficos, filtros, dimensões mestras criadas à mão) que usem os nomes antigos têm de ser ajustados à mão no Qlik.
Veja a tabela de nomes no [README](README.md) desta proposta.
