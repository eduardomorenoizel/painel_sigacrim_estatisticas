# Proposta 2026-12-07 — Siglas incompletas da unidade do caso

> **SUBSTITUÍDA em 2026-12-07.** O desenvolvedor optou por corrigir a `"Proc. Unidade Exercício"` direto na carga
> da `TEMP_DIM_CASOS` (`qlik/tra/03_carregamento_qvds/0310_TEMP_DIM_CASOS.qvs`), sem mapa no 041 e sem mudar o
> 021 e o 068. Motivo: são 25 casos antigos (TC de 2010 a 2023) migrados do SISCART com a sigla errada, e o erro
> não se repete com a desativação do SISCART. `ALTERACOES.qvs` fica só como histórico.

Regra aplicada no 0310 (UF do caso = `"Unidade UF"`):

| Sigla na origem                  | Sigla corrigida            |
|----------------------------------|----------------------------|
| DELEFAZ, DELEPAT, DELEPREV       | `<sigla>/DRPJ/SR/PF/<UF>`  |
| DELEMAPH (antiga DMA)            | `DMA/DRPJ/SR/PF/<UF>`      |
| DELDIA (Crimes Fazendários)      | `DELEFAZ/DRPJ/SR/PF/<UF>`  |
| NUCART, SINQ/CGRC/DICOR          | `DRE/DRPJ/SR/PF/<UF>`      |
