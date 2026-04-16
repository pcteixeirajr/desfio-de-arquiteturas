# Domínios Funcionais e Capacidades

## Capacidade central do negócio

A capacidade central é `Gerir o Caixa Diário`. Ela é composta por duas capacidades de negócio principais e uma camada de capacidades de suporte.

## Mapa de capacidades

| Tipo | Capacidade | Descrição |
| --- | --- | --- |
| Core | Registrar lançamentos | Receber, validar, persistir e auditar créditos e débitos |
| Core | Consolidar saldo diário | Materializar saldo por data para consulta rápida |
| Core | Consultar posição diária | Expor saldo consolidado para uso operacional |
| Suporte | Garantir idempotência | Evitar duplicidade de efeito financeiro |
| Suporte | Reprocessar projeções | Refazer consolidado em caso de correção ou falha |
| Suporte | Monitorar operação | Medir volume acumulado, falhas, latência e saúde da solução |
| Suporte | Proteger integrações | Autenticar, autorizar, limitar e auditar consumo |

## Contextos delimitados

### 1. Controle de Lançamentos

Responsável por:

- validar requisição;
- aplicar regras de aceite;
- gravar o lançamento como fato imutável;
- registrar evento de integração;
- garantir idempotência na entrada.

Entidades principais:

- `Lancamento`
- `ChaveDeIdempotencia`
- `EventoDeSaidaTransacional`

### 2. Consolidado Diário

Responsável por:

- consumir eventos de lançamento;
- manter saldo diário materializado;
- expor API de consulta;
- permitir reprocessamento controlado.

Entidades principais:

- `SaldoDiario`
- `EventoProcessado`
- `SolicitacaoDeReprocessamento`

### 3. Plataforma Operacional

Contexto transversal, não de negócio:

- autenticação e autorização;
- logs, métricas e traces;
- segurança de segredos;
- alertas e dashboards;
- esteiras de entrega.

## Mapa de contexto

```mermaid
flowchart LR
    C[Cliente / Canal] --> L[Contexto: Controle de Lançamentos]
    L -->|evento de domínio| I[Fila de integração]
    I --> D[Contexto: Consolidado Diário]
    C --> Q[Consulta do saldo]
    Q --> D
```

## Linguagem ubíqua

| Termo | Significado |
| --- | --- |
| Lançamento | Registro financeiro unitário de débito ou crédito |
| Razão imutável | Fonte de verdade dos lançamentos recebidos |
| Saldo diário | Resultado consolidado de uma data de negócio |
| Data de negócio | Data usada para consolidação do caixa, independente do horário de processamento |
| Idempotência | Garantia de que a mesma requisição não gera dois efeitos |
| Reprocessamento | Reaplicação de eventos para recompor a projeção |

## Fronteiras e responsabilidades

| Contexto | É dono de | Não é dono de |
| --- | --- | --- |
| Controle de Lançamentos | aceite, persistência, auditoria e emissão de eventos | cálculo do saldo consolidado |
| Consolidado Diário | projeção de leitura, consulta e reprocessamento | criação do fato financeiro original |
| Plataforma Operacional | políticas técnicas e operação | regras funcionais do caixa |

## Por que essa decomposição

- Evita que uma leitura analítica afete o fluxo transacional.
- Separa claramente a fonte de verdade do modelo otimizado para consulta.
- Facilita reprocessamento sem tocar na razão imutável.
- Permite escala independente entre gravação e leitura.
