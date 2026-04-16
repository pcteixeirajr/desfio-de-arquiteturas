# Desafio Técnico - Arquitetura de Solução

## Objetivo

Propor uma arquitetura para controle de fluxo de caixa diário de um comerciante, cobrindo o registro de lançamentos de débito e crédito e a disponibilização do saldo diário consolidado, com foco em desacoplamento entre serviços, resiliência, segurança, observabilidade e baixo custo operacional.

## Direcionador da proposta

A solução foi desenhada com dois contextos principais:

- `Controle de Lançamentos`: recebe, valida e persiste os lançamentos.
- `Consolidado Diário`: materializa e expõe o saldo diário a partir dos eventos gerados pelo domínio de lançamentos.

A integração entre eles é assíncrona. Com isso, o serviço de lançamentos continua disponível mesmo que o consolidado fique indisponível temporariamente, atendendo ao requisito não funcional do desafio.

## Pilha tecnológica alvo

- `API Gateway` para exposição segura das APIs.
- `AWS Lambda` para os serviços de aplicação.
- `Amazon DynamoDB` para razão imutável, saída transacional e projeções.
- `Amazon SQS` para desacoplamento e amortecimento entre os domínios.
- `CloudWatch` para logs, métricas e alertas.
- `AWS WAF`, `KMS` e `Secrets Manager` para segurança operacional.

## Como navegar nesta entrega

- `docs/01-visao-negocio-e-requisitos.md`: contexto, objetivos, requisitos e premissas.
- `docs/02-dominios-e-capacidades.md`: capacidades de negócio, domínios funcionais e mapa de contexto.
- `docs/03-arquitetura-alvo.md`: arquitetura-alvo, fluxos, decisões e componentes.
- `docs/04-seguranca-observabilidade-testes.md`: segurança, operação, observabilidade e estratégia de testes.
- `docs/05-transicao-custos-evolucao.md`: arquitetura de transição, estimativa de custos e evolução.
- `docs/adrs/`: decisões arquiteturais registradas.
- `contracts/`: contratos de API e evento.

## Cobertura dos critérios do desafio

| Critério | Onde está coberto |
| --- | --- |
| Mapeamento de domínios funcionais e capacidades | `docs/02-dominios-e-capacidades.md` |
| Refinamento de requisitos funcionais e não funcionais | `docs/01-visao-negocio-e-requisitos.md` |
| Desenho completo da solução | `docs/03-arquitetura-alvo.md` |
| Justificativa de arquitetura, ferramentas e tecnologias | `docs/03-arquitetura-alvo.md` e `docs/adrs/` |
| Testes | `docs/04-seguranca-observabilidade-testes.md` |
| README com instruções claras | este arquivo |
| Arquitetura de transição | `docs/05-transicao-custos-evolucao.md` |
| Estimativa de custos | `docs/05-transicao-custos-evolucao.md` |
| Monitoramento e observabilidade | `docs/04-seguranca-observabilidade-testes.md` |
| Critérios de segurança para integração | `docs/04-seguranca-observabilidade-testes.md` |

## Como a solução funciona

1. O cliente envia um lançamento de crédito ou débito para a API de lançamentos.
2. O serviço valida o payload, aplica idempotência e grava o lançamento na razão imutável.
3. No mesmo fluxo transacional, um evento é registrado na saída transacional.
4. Um publicador assíncrono envia o evento para a fila.
5. O serviço de consolidado consome o evento, atualiza a projeção do saldo diário e mantém a consulta pronta para leitura.
6. A API de consolidado responde rapidamente ao cliente usando o saldo já materializado.

## Motivos da escolha arquitetural

- O problema é simples do ponto de vista funcional, mas exige separação clara entre escrita e consolidação.
- O pico informado de `50 req/s` no consolidado é baixo para uma arquitetura distribuída, porém suficiente para justificar projeção pré-calculada em vez de cálculo em tempo real.
- O uso de serviços gerenciados reduz esforço operacional, facilita escala automática e mantém o custo aderente ao cenário de um comerciante.
- A combinação `razão imutável + projeção assíncrona` favorece rastreabilidade, auditoria e reprocessamento.

## Estrutura sugerida para a implementação

Caso a implementação seja produzida a partir desta arquitetura, a estrutura abaixo é a mais aderente:

```text
aplicacoes/
  api-lancamentos/
  api-consolidado/
  publicador-saida-transacional/
  consumidor-consolidado/
contratos/
documentacao/
infraestrutura/
  terraform/
testes/
  unitarios/
  integracao/
  contrato/
  carga/
```

## Referência para execução local da futura implementação

Esta pasta contém a proposta arquitetural e os contratos. Para a implementação de referência, a sugestão é usar `TypeScript + Node.js 22`, `LocalStack` e `DynamoDB Local`.

Fluxo sugerido para desenvolvimento local:

1. Subir dependências locais com `docker compose up -d`.
2. Criar filas e tabelas com um script de preparação.
3. Executar `api-lancamentos`, `publicador-saida-transacional`, `consumidor-consolidado` e `api-consolidado`.
4. Rodar testes unitários, de integração, de contrato e de carga.

Exemplo de comandos esperados para a futura implementação:

```bash
docker compose up -d
npm ci
npm run preparar:local
npm run dev:api-lancamentos
npm run dev:publicador
npm run dev:consumidor
npm run dev:api-consolidado
npm run test
```

## Premissas assumidas

- O comerciante pode começar com um único estabelecimento, mas a modelagem preserva `comercianteId` para permitir expansão futura.
- Lançamentos são imutáveis do ponto de vista contábil; correções devem ocorrer por estorno ou ajuste, não por alteração destrutiva.
- O consolidado diário aceita consistência eventual curta, com meta de atualização em segundos.
- A consulta de saldo diário é o principal caso de leitura on-line; relatórios analíticos mais complexos podem ser adicionados em uma fase posterior.
