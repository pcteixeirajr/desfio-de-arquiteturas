# Arquitetura-Alvo

## Visão geral

A arquitetura proposta segue um estilo orientado a eventos com separação entre escrita e leitura. O serviço de lançamentos persiste o fato financeiro e publica um evento de domínio. O serviço de consolidado consome esse evento e atualiza uma projeção otimizada para consulta.

## Arquitetura lógica

```mermaid
flowchart LR
    U[Cliente / Retaguarda / Aplicativo] --> WAF[AWS WAF]
    WAF --> APIGW[API Gateway]

    APIGW --> LA[Lambda - API de Lancamentos]
    APIGW --> CA[Lambda - API de Consolidado]

    LA --> RAZAO[(DynamoDB - Razao Imutavel)]
    LA --> SAIDA[(DynamoDB - Saida Transacional)]
    SAIDA --> PUB[Lambda - Publicador]
    PUB --> Q[SQS - Fila de Eventos]
    Q --> CONSUMIDOR[Lambda - Consumidor do Consolidado]
    CONSUMIDOR --> SALDO[(DynamoDB - Saldo Diario)]
    CONSUMIDOR --> PROC[(DynamoDB - Eventos Processados)]
    CA --> SALDO

    subgraph Observabilidade
      CW[CloudWatch Logs / Metrics / Alarms]
    end

    LA --> CW
    PUB --> CW
    CONSUMIDOR --> CW
    CA --> CW
```

## Decisões principais

### 1. Escrita síncrona, consolidação assíncrona

O recebimento do lançamento precisa ser rápido e confiável. Por isso, o serviço de lançamentos termina seu trabalho após persistir a razão imutável e registrar a saída transacional. O consolidado é atualizado depois, sem bloquear a operação principal.

### 2. Razão imutável

Lançamentos não são alterados destrutivamente. Ajustes devem ocorrer por estorno ou novo lançamento compensatório. Isso melhora rastreabilidade, auditoria e reprocessamento.

### 3. Projeção materializada para leitura

O saldo diário não é calculado em tempo real a cada consulta. Ele é pré-computado e armazenado em uma projeção, reduzindo latência e custo de leitura.

### 4. Fila padrão com consumidor idempotente

Foi escolhida `SQS Standard` por throughput alto, custo baixo e simplicidade operacional. Como a fila entrega pelo menos uma vez, a idempotência fica no consumidor do consolidado.

## Fluxo de lançamento

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant API as API de Lancamentos
    participant R as Razao Imutavel
    participant S as Saida Transacional
    participant P as Publicador
    participant Q as SQS
    participant CC as Consumidor do Consolidado
    participant D as Saldo Diario

    C->>API: POST /v1/lancamentos
    API->>API: valida payload + idempotencia
    API->>R: grava lancamento
    API->>S: grava evento
    API-->>C: 201 Criado
    P->>S: le eventos pendentes
    P->>Q: publica EventoLancamentoRegistrado
    Q->>CC: entrega mensagem
    CC->>CC: verifica evento processado
    CC->>D: atualiza saldo da data
```

## Fluxo de consulta do consolidado

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant API as API de Consolidado
    participant D as Saldo Diario

    C->>API: GET /v1/consolidado/diario?dataNegocio=2026-04-16
    API->>D: consulta saldo materializado
    D-->>API: totais e saldo
    API-->>C: 200 OK
```

## Modelo de dados de alto nível

### Razão imutável

Campos principais:

- `lancamentoId`
- `comercianteId`
- `dataNegocio`
- `tipo`
- `valor`
- `descricao`
- `origem`
- `chaveIdempotencia`
- `criadoEm`

### Saída transacional

Campos principais:

- `eventoId`
- `agregadoId`
- `tipoEvento`
- `payload`
- `ocorridoEm`
- `situacaoPublicacao`
- `quantidadeTentativas`

### Saldo diário

Campos principais:

- `comercianteId`
- `dataNegocio`
- `totalCreditos`
- `totalDebitos`
- `saldo`
- `atualizadoEm`
- `ultimoEventoProcessadoId`

## Garantias de confiabilidade

### Idempotência na entrada

O cliente envia `Chave-Idempotencia` no cabeçalho. Se a mesma chave for reenviada com a mesma intenção, o serviço devolve a resposta original sem duplicar o lançamento.

### Idempotência no consumidor

Cada evento recebido é registrado em `Eventos Processados`. A atualização do saldo diário e a marcação do evento processado ocorrem de forma atômica. Se houver reentrega, o efeito financeiro não é repetido.

### Reprocessamento

Uma requisição administrativa pode recompor o saldo de uma data a partir da razão imutável, útil para suporte, auditoria e contingência.

### Recuperação de falhas

- Se o consolidado parar, a fila absorve o volume acumulado.
- Se o publicador falhar, os eventos permanecem na saída transacional até nova tentativa.
- Se houver duplicidade de mensagem, o consumidor ignora o evento já processado.
- Se a consulta do consolidado estiver indisponível, o domínio transacional continua aceitando lançamentos.

## Escalabilidade

- `API de Lancamentos` escala horizontalmente por concorrência do Lambda.
- `API de Consolidado` responde com leitura direta na projeção, suportando picos com baixa latência.
- `Consumidor do Consolidado` escala conforme profundidade da fila.
- O particionamento por `comercianteId` e `dataNegocio` favorece distribuição equilibrada.

## Segurança aplicada ao desenho

- APIs protegidas por `JWT` com escopos por operação.
- `TLS 1.2+` em todo o tráfego externo e interno.
- criptografia em repouso com `KMS`;
- segredos fora do código com `Secrets Manager`;
- `WAF` e limitação de taxa no perímetro.

## Trade-offs assumidos

| Decisão | Ganho | Custo |
| --- | --- | --- |
| Serverless com serviços gerenciados | baixa operação, escala elástica e custo aderente | maior dependência do provedor |
| Consistência eventual no consolidado | desacoplamento e resiliência | saldo pode levar segundos para refletir o último lançamento |
| SQS Standard em vez de FIFO | maior throughput e menor custo | necessidade de idempotência no consumidor |
| Projeção separada da razão imutável | leitura rápida e reprocessável | maior complexidade do que consulta direta |
