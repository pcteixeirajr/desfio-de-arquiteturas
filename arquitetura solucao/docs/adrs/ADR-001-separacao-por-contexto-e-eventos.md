# ADR-001 - Separação por Contexto com Integração Assíncrona

## Status

Aceita

## Contexto

O desafio exige dois serviços distintos:

- controle de lançamentos;
- consolidado diário.

Também exige que a indisponibilidade do consolidado não torne o serviço de lançamentos indisponível.

## Decisão

Separar a solução em dois contextos delimitados e integrá-los de forma assíncrona por fila, usando saída transacional no domínio de escrita.

## Consequências

### Positivas

- isolamento de falhas entre escrita e leitura;
- escalabilidade independente;
- reprocessamento viável;
- aderência clara ao requisito não funcional do desafio.

### Negativas

- aumento de complexidade operacional em relação a uma solução síncrona simples;
- necessidade de idempotência e observabilidade melhores.

## Alternativas consideradas

### Monólito com cálculo online

Descartado porque acopla o consolidado à disponibilidade e ao desempenho da escrita.

### Chamada síncrona do lançamentos para o consolidado

Descartada porque falhas no consolidado degradariam ou impediriam o fluxo principal.
