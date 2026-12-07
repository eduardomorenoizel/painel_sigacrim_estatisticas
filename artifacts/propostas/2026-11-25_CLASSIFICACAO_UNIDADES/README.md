# Proposta 2026-11-25 — Classificação automática das unidades e campos "do Caso"

Revista em 2026-12-06 conforme [docs/DIMENSOES_NOVA_HIERARQUIAS.md](../../../docs/DIMENSOES_NOVA_HIERARQUIAS.md) e conferida com o gabarito `HIERARQUIA_TECNICA_PF_v11.csv`.

## O que muda

1. **A classificação das unidades sai da planilha `HIERARQUIA_TECNICA_PF` e passa a ser calculada no tra 0720.** Ela vale para todas as unidades ativas da `DIM_UNIDADE`, em toda carga.
   - A tabela muda de nome: `DIM_HIERARQUIA_TECNICA` → **`DIM_HIERARQUIA_UNIDADE_CORP`**.
   - **Tipo da Unidade**, sem sobreposição: `Bases`, `Descentralizadas`, `Superintendências com Descentralizadas`, `Superintendências sem Descentralizadas` (SR sem nenhuma DPF: DF, AL e SE no v11), `Centrais` e, se nada casar, `Sem classificação`.
   - Também são calculados o PJ/NPJ, a Sigla Unificada, as âncoras (`[SR]`, `[DPF]`, `[Base]`, `[Especializada]`), os nomes (`[Tipo da Base]`, `[Tipo da Especializada]`) e as flags de especializadas e bases.
   - Os campos de unidade (`[Unidade Central]`, `[Unidade da SR]`, `[Unidade da DPF]`, `[Unidade da Base]`, `[Unidade da Especializada]` e as variantes Investigativa/Não Investigativa) trazem a **Unidade Sigla completa**. A `[Unidade Sigla Raiz]` sai.
   - Unidades novas entram sozinhas: não há mais a comparação manual por `XLOOKUP` nem o PJ/NPJ digitado.
2. **A `DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO` (tra 0721) segue as mesmas regras**, com o sufixo "do Caso". Ela lê o texto da sigla, porque a unidade do caso pode estar extinta.
3. **Listas parametrizadas no 0720**, usadas também pelo 0721:
   - `vListaEspecializadas`: DELECIBER, DELECOR, DELEFAZ, DELEINQUE, DELEPAT, DELEPREV, DELINST, DMA, DRE;
   - `vListaBases`: FICCO, GISE, GIASE, GISECONT, BABC, BAC, BEMIG, BASEPLATANOS, BASELACOR, LAFIN*;
   - `vListaBasesComAvancadas`: FICCO.
4. **O efetivo (app 023) passa a filtrar pelas flags da unidade do servidor.** Hoje ele usa `[É Base]`, que não existe, e `[É Delegacia Especializada PJ]`, que é da unidade do caso.

As regras completas estão no cabeçalho do [0720_DIM_HIERARQUIA_TECNICA.qvs](0720_DIM_HIERARQUIA_TECNICA.qvs).

## Regras de destaque

- **[SR]** traz a sigla da SR para a própria SR e as subunidades dela, e fica vazia nas DPF e nas bases. Assim dá para medir só a SR.
- **[DPF]** traz a sigla da DPF para a própria DPF e as subunidades dela, e fica vazia nas bases. Assim dá para medir só a DPF.
- Para juntar SR, DPF e bases de um estado, usar a UF.
- **Bases avançadas da FICCO** (`*/FICCO/*`) são bases independentes, com Tipo da Base = FICCO. As subunidades delas (`*/*/FICCO/*`) ficam com elas. A BAVAG e a BACAS ficam, na hierarquia, sob a DPF/VAG/MG e a DPF/CAS/SP, e mesmo assim são reconhecidas como bases.
- **Especializadas**: as unidades das bases ficam de fora (ex.: GIASE/DMA/DRPJ/SR/PF/AM é base, não DMA). DRE/SCV/DRPJ/SR/PF/RJ e DELEPAT/SCV/DRPJ/SR/PF/RJ são especializadas normais.
- **PJ/NPJ**:
  - Bases são PJ.
  - Nas Superintendências, só o ramo da DRPJ é PJ.
  - Nas Descentralizadas: DELEX é NPJ; nas delegacias com DPJ, só o ramo da DPJ é PJ; nas delegacias sem DPJ, tudo é PJ (inclusive o GCAP).
  - Nas Centrais, só os ramos CINQ/CGINQ, CGCINT e CGAIN são PJ.

## Arquivos desta proposta

| Arquivo | Onde aplicar |
|---|---|
| [0720_DIM_HIERARQUIA_TECNICA.qvs](0720_DIM_HIERARQUIA_TECNICA.qvs) | substitui `qlik/tra/07_dimensoes/0720_DIM_HIERARQUIA_TECNICA.qvs`. **Renomear para `0720_DIM_HIERARQUIA_UNIDADE_CORP.qvs`.** |
| [0721_DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO.qvs](0721_DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO.qvs) | substitui `qlik/tra/07_dimensoes/0721_DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO.qvs` |
| [052_DIMENSOES_BLOCOS_UNIDADE.qvs](052_DIMENSOES_BLOCOS_UNIDADE.qvs) | substitui as linhas 445-508 de `qlik/app/05_dimensoes/052_DIMENSOES.qvs` |
| [023_ALTERACOES.md](023_ALTERACOES.md) | trocas em `qlik/app/02_.../023_VARIAVEIS_DE_EFETIVO.qvs` |

## Ordem de aplicação

### Camada ext

Os passos 1 a 3 apagam a carga da planilha. Podem ficar para depois: se o ext continuar gerando o QVD da planilha, nada quebra, porque o tra deixa de ler esse QVD.

1. Apagar `qlik/ext/14_unidade/142_TEMP_DIM_HIERARQUIA_TECNICA.qvs` e tirá-lo da ordem de carga do ext.
2. `qlik/ext/15_output/151_GRAVA_QVD.qvs`: apagar as linhas 35-36 (`TRACE` e `CALL StoreAndDrop('TEMP_DIM_HIERARQUIA_TECNICA', ...)`).
3. `qlik/ext/02_subrotinas_e_variaveis/021_VARIAVEIS_EXTRACAO.qvs`: apagar `vCarregaHIERARQUIA_TECNICA_PF` e `vFormatoHIERARQUIA_TECNICA_PF` nos três ambientes (L59-60, L93-94, L126-127).

### Camada tra

4. Apagar `qlik/tra/03_carregamento_qvds/0314_TEMP_DIM_HIERARQUIA_TECNICA.qvs` e tirá-lo da ordem de carga do tra.
5. Substituir o 0720 (renomeado) e o 0721 pelos desta pasta.
   - **Ordem obrigatória: 0719 → 0720 → 0721 → 0722.**
     - O 0720 lê a `DIM_UNIDADE` em memória, e o 0722 faz o `StoreAndDrop` dela.
     - O 0721 usa as listas e o `MAP_SR_TEM_DPF` criados no 0720.
   - O 0720 continua fazendo `DROP` de `TEMP_DIM_SERVIDOR_ATIVO` e `TEMP_DIM_UNIDADE`, como antes.
   - O 0720 lê o gabarito em `$(vCaminhoTabelasCorpDicorNge)HIERARQUIA_TECNICA_PF_v11.csv` (`vAuditarClassificacaoUnidades = 1`). **Copie o CSV para essa pasta.** Depois da validação, a variável pode passar a 0.

### Camada app

6. 052: substituir os dois blocos. O QVD passa a ser `DIM_HIERARQUIA_UNIDADE_CORP.qvd`.
7. 023: aplicar as trocas do [023_ALTERACOES.md](023_ALTERACOES.md).

### Front-end

8. Ajustar à mão os objetos que usem nomes antigos (tabelas abaixo).

## Nomes antigos → novos

### Unidade da DIM_UNIDADE (DIM_HIERARQUIA_TECNICA → DIM_HIERARQUIA_UNIDADE_CORP, tra 0720)

| Antigo | Novo | Observação |
|---|---|---|
| Tipo da Unidade | (igual) | Valores novos: Bases, Descentralizadas, Superintendências com/sem Descentralizadas, Centrais |
| É Unidade Central | (igual) | |
| É Unidade Regional | É Unidade da SR | |
| É Unidade Base | É Unidade da Base | |
| É Unidade Descentralizada | É Unidade da DPF | |
| Unidade Sigla Raiz | — | sai |
| Unidade Sigla Unificada | (igual) | 1º segmento da sigla |
| Unidade Central (+ Investigativa / Não Investigativa) | (igual) | agora com a sigla completa |
| Unidade Regional (+ Investigativa / Não Investigativa) | Unidade da SR (+ Investigativa / Não Investigativa) | sigla completa |
| Unidade Base | Unidade da Base | sigla completa |
| Unidade Descentralizada (+ Investigativa / Não Investigativa) | Unidade da DPF (+ Investigativa / Não Investigativa) | sigla completa |
| PJ/NPJ | (igual) | |
| Unidade PJ/NPJ | (igual) | valores: Centrais / Superintendências / Descentralizadas + Investigativas ou Não Investigativas; Bases |
| É Unidade Delegacia Especializada PJ | É Unidade da Especializada | |
| Unidade Delegacia Especializada PJ | Unidade da Especializada | antes o nome (DRE), agora a sigla completa |
| — | Tipo da Especializada | novo: o nome (DRE) |
| — | Especializada | novo: sigla da especializada (DRE/DRPJ/SR/PF/PA) |
| É Unidade DELECIBER … É Unidade DELEINQUE | É Unidade da DELECIBER … É Unidade da DELEINQUE | |
| É Unidade FICCO / GISE / BEMIG | É Unidade da FICCO / da GISE / da BEMIG | |
| — | É Unidade da BABC / BAC / BASEPLATANOS / GIASE / LAFIN / GISECONT / BASELACOR | novos |
| Unidades Especializadas e Bases | Tipo da Especializada e da Base | |
| — | SR, DPF, Base, Tipo da Base | novos |

**Saem também** (já tinham saído na versão anterior): Unidade com Subunidades e as variantes Central/Regional/Base/Descentralizada com Subunidades, Unidade Sigla Abrangência Unificada, Hierarquia Administrativa, Hierarquia Técnica e Unidade Abrangência.

### Unidade do caso (DIM_HIERARQUIA_UNIDADE_SIGLA_DO_CASO, tra 0721)

| Nome atual no `qlik/` | Novo | Observação |
|---|---|---|
| Tipo da Unidade do Caso | (igual) | valores: Bases / Descentralizadas / Superintendências com Descentralizadas / Superintendências sem Descentralizadas / Centrais / Sem classificação, todos com " do Caso" |
| É Órgão Central | É Unidade Central do Caso | |
| Órgão Central | Unidade Central do Caso | |
| É Órgão Regional | É Unidade da SR do Caso | |
| Órgão Regional | Unidade da SR do Caso | |
| É Órgão Delegacia Descentralizada | É Unidade da DPF do Caso | |
| Órgão Delegacia Descentralizada | Unidade da DPF do Caso | |
| É Órgão Base | É Unidade da Base do Caso | |
| Órgão Base | Unidade da Base do Caso | |
| Base | Tipo da Base do Caso | o nome (FICCO, LAFIN) |
| — | Base do Caso | **novo significado**: a sigla da base |
| É Delegacia Especializada PJ | É Especializada do Caso | |
| Órgão Especializada PJ | Unidade da Especializada do Caso | |
| Delegacia Especializada PJ | Tipo da Especializada do Caso | o nome (DRE) |
| — | Especializada do Caso, SR do Caso, DPF do Caso | novos |
| É DELECIBER … É DELEINQUE | É DELECIBER do Caso … É DELEINQUE do Caso | |
| É FICCO / É GISE / É BEMIG | É FICCO do Caso / É GISE do Caso / É BEMIG do Caso | |
| — | É BABC / BAC / BASEPLATANOS / GIASE / LAFIN / GISECONT / BASELACOR do Caso | novos |
| Especializadas e Bases | Tipo da Especializada e da Base do Caso | |

## Diferenças de valor em relação ao 0721 anterior (unidade do caso)

- O tipo deixa de ter "Delegacias Especializadas" como valor próprio. A especializada passa a ser um atributo à parte (`[É Especializada do Caso]`).
- As flags são sempre 'Sim' ou 'Não'. Antes ficavam nulas em alguns casos.
- Os campos de sigla ficam nulos quando não se aplicam. Antes ficavam com texto vazio (`''`).
- "Especializada" e "Base" são reconhecidas por segmento inteiro: DRE não casa com DREX, FICCO não casa com NCFICCO.

## Conferência com o gabarito v11

A regra reproduz o v11 em categorias e PJ/NPJ:

| Grupo | Unidades | PJ |
|---|---|---|
| Centrais | 821 | 35 (ramos CINQ, CGCINT, CGAIN) |
| Superintendências (com + sem Descentralizadas) | 2.188 | 644 (ramo da DRPJ) |
| Bases | 74 | 74 |
| Descentralizadas | 1.626 | 1.533 (as 93 NPJ estão nas 4 delegacias com DPJ: FIG, STS, GRU, CAS) |
| **Total** | **4.709** | |

Casos que o v11 confirmou:
- **Não são bases:**
  - BASEQUADRANTE/DPF/CRA/MS e BPLAN/DPF/PFO/RS são Descentralizadas PJ.
  - BABJ/DREX/SR/PF/PI é Superintendência NPJ.
- **BRBA** não existe mais. Ela e a BASEQUADRANTE saíram da `vListaBases`.
- **BAVAG e BACAS** (sob DPF na hierarquia) são bases.

**Divergências esperadas na auditoria:** `UNIFICADA` nas unidades em que o v11 tem `#N/D` (CTCG, CRI, CGPF, CGOVGP, CGIT, CDTIC). O código usa o 1º segmento da sigla.

## O que reportar depois do reload

1. **TRACE** `DIM_HIERARQUIA_UNIDADE_CORP: N linhas, N siglas distintas`. Os dois números devem ser iguais, cerca de 4.709.
2. **`RESUMO_CLASSIFICACAO_UNIDADES.csv`**, comparado com a tabela acima. As Superintendências aparecem divididas em "com" e "sem Descentralizadas". `Sem classificação` deve dar 0, ou só casos que você aceitar.
3. **TRACE** `AUDIT_CLASSIFICACAO_UNIDADES: N linhas com divergência`, e as linhas do CSV que não estejam entre as divergências esperadas.
   - Se as siglas com acento aparecerem ao mesmo tempo como "SÓ NA DIM" e "SÓ NO GABARITO", o CSV não está em UTF-8: trocar `utf8` por `codepage is 1252` no 0720.
4. **`RESUMO_CLASSIFICACAO_UNIDADES_DO_CASO.csv`** (0721): totais por tipo da unidade do caso. `Sem classificação do Caso` deve ser pequeno (siglas antigas fora do padrão).
5. **Teste de sobreposição, numa UF.** Somar o efetivo de `[É Unidade da SR]={'Sim'}`, `[É Unidade da DPF]={'Sim'}` e `[É Unidade da Base]={'Sim'}`. O total deve ser igual ao efetivo de `[Pertence a Unidade Sigla]={'SR/PF/UF'}`.
6. **Efetivo no app:** os conjuntos de Bases e de Especializadas do 023 devem passar a dar valores (hoje provavelmente dão o total ou zero). Também não deve haver chave sintética.

Depois da validação:
- atualizar `docs/regras_classificacao_unidades.md` e `docs/modelo_dimensional.md`;
- marcar `docs/spec_regras.md` como obsoleto;
- registrar a decisão no `CLAUDE.md` (seção 8) e no `.pipeline-state.json`.
