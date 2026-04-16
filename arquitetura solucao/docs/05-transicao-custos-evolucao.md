# Arquitetura de Transição, Custos e Evolução

## Arquitetura de transição

Se existir um legado baseado em planilha, ERP local ou fechamento manual, a migração mais segura é incremental.

### Fase 0. Mapeamento e saneamento

- identificar origem atual dos lançamentos;
- padronizar o conceito de `data de negócio`;
- definir chave de idempotência por origem;
- mapear divergências entre caixa operacional e fechamento manual.

### Fase 1. Modo sombra

- continuar operando o processo atual;
- enviar os lançamentos também para o novo serviço;
- gerar o consolidado novo sem expor ao usuário final;
- comparar saldo do legado e da nova solução diariamente.

### Fase 2. Virada controlada

- manter a nova razão imutável como fonte primária;
- direcionar a consulta operacional para o novo consolidado;
- preservar reconciliação paralela por período acordado.

### Fase 3. Desativação do legado

- congelar rotinas manuais substituídas;
- manter acesso de consulta ao histórico legado por janela limitada;
- consolidar rotinas operacionais e procedimentos na nova arquitetura.

## Diagrama de transição

```mermaid
flowchart LR
    LEG[Planilha / ERP legado] --> ADP[Adaptador de Ingestao]
    ADP --> REL[Relatorio atual]
    ADP --> API[API de Lancamentos]
    API --> CONS[Consolidado novo]
    REL --> COMP[Reconciliacao diaria]
    CONS --> COMP
```

## Estimativa de custos

### Premissas da estimativa

Estimativa baseada em preços públicos consultados em `16/04/2026` para `us-east-1`, com a seguinte carga de referência:

- `300 mil` lançamentos por mês;
- `2 milhões` de consultas ao consolidado por mês;
- `300 mil` eventos processados pelo fluxo assíncrono;
- armazenamento inicial de `5 GB`;
- sem ambiente de recuperação de desastre entre regiões.

### Composição estimada

| Componente | Critério | Estimativa mensal |
| --- | --- | --- |
| API Gateway HTTP | ~2,3 milhões de chamadas | `US$ 2,30` |
| AWS Lambda | requests acima do free tier e baixo consumo de GB-s | `US$ 0,38` |
| DynamoDB sob demanda | razão imutável, saída transacional, projeção e eventos processados | `US$ 0,81` |
| Armazenamento DynamoDB | ~5 GB | `US$ 1,25` |
| SQS | volume dentro ou próximo do free tier | `~US$ 0,00` a `US$ 0,40` |
| Logs, métricas e alarmes | dependente de retenção e granularidade | `US$ 5,00` a `US$ 12,00` |
| WAF e chaves gerenciadas | variação por política | `US$ 5,00` a `US$ 8,00` |

### Faixa recomendada para orçamento

- `MVP produtivo`: entre `US$ 15` e `US$ 25` por mês.
- `Produção com maior governança e retenção de logs`: entre `US$ 25` e `US$ 45` por mês.

O principal ponto aqui é que o custo cresce quase linearmente com uso e parte de uma base pequena, o que combina com o cenário do desafio.

## Fontes públicas usadas como base

- `API Gateway`: https://aws.amazon.com/es/api-gateway/pricing/
- `Lambda`: https://aws.amazon.com/lambda/pricing/
- `DynamoDB`: https://aws.amazon.com/dynamodb/pricing/
- `SQS`: https://aws.amazon.com/sqs/pricing/

## Evolução recomendada

### Curto prazo

- histórico detalhado de lançamentos por filtros;
- estorno e ajuste operacional;
- trilha de auditoria consultável;
- painel operacional do caixa.

### Médio prazo

- múltiplos estabelecimentos por comerciante;
- categorização de lançamentos;
- exportação para contabilidade e ERP;
- acordo de nível de serviço para reprocessamento automatizado.

### Longo prazo

- visão analítica mensal e intradiária;
- múltiplas moedas;
- notificações proativas de inconsistência;
- réplica entre regiões para continuidade de negócio.
