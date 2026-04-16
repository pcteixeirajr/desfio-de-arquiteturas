# ADR-002 - Razão Imutável com Projeção Materializada

## Status

Aceita

## Contexto

O domínio exige rastreabilidade e um relatório diário de baixa latência. Calcular o saldo diariamente a partir do histórico completo em toda consulta simplificaria a arquitetura, mas pioraria a performance e limitaria evolução futura.

## Decisão

Persistir o lançamento como fato imutável na razão de lançamentos e manter o saldo diário em uma projeção separada atualizada por eventos.

## Consequências

### Positivas

- rastreabilidade forte;
- leitura rápida e previsível;
- facilidade para auditoria e reprocessamento;
- base preparada para novos relatórios.

### Negativas

- consistência eventual entre a razão imutável e a projeção;
- maior cuidado com reentrega e reprocessamento.

## Alternativas consideradas

### Atualizar apenas um saldo acumulado

Descartada por perda de detalhamento e fragilidade de auditoria.

### Consultar a razão imutável bruta a cada leitura

Descartada por custo e latência em cenários de crescimento.
