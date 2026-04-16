# Visão de Negócio e Requisitos

## Problema de negócio

O comerciante precisa registrar débitos e créditos ao longo do dia e consultar, com rapidez, o saldo consolidado diário. O sistema deve suportar crescimento sem perda relevante de desempenho e sem acoplar a disponibilidade do registro de lançamentos ao processamento do consolidado.

## Objetivos de negócio

- Dar visibilidade do caixa diário com baixa latência.
- Garantir rastreabilidade de todos os lançamentos.
- Permitir crescimento do volume sem reescrever a solução.
- Reduzir risco operacional em picos ou falhas parciais.
- Viabilizar evolução futura para múltiplos estabelecimentos, integrações e relatórios.

## Premissas funcionais

- Um lançamento possui tipo (`Debito` ou `Credito`), valor, data de negócio, descrição e origem.
- O serviço deve aceitar repetição acidental de requisição sem duplicar lançamento.
- O saldo diário é a soma de créditos menos débitos de uma determinada data.
- Reprocessamento do consolidado deve existir para cenários de correção operacional.
- O sistema deve preservar histórico para auditoria.

## Requisitos funcionais refinados

1. Registrar lançamento de débito.
2. Registrar lançamento de crédito.
3. Consultar lançamentos por data.
4. Consultar saldo diário consolidado por data.
5. Reprocessar o consolidado de uma data específica.
6. Identificar e bloquear duplicidade por chave de idempotência.
7. Registrar trilha mínima de auditoria de entrada e processamento.

## Requisitos não funcionais refinados

| Item | Meta proposta |
| --- | --- |
| Disponibilidade do serviço de lançamentos | `>= 99,9%` |
| Disponibilidade do serviço de consulta do consolidado | `>= 99,5%` |
| Independência entre serviços | queda do consolidado não impede novos lançamentos |
| Pico de consulta do consolidado | `50 req/s` sem degradação perceptível |
| Perda máxima em pico | objetivo arquitetural de `0%` de perda lógica; tolerância do desafio de até `5%` |
| Latência p95 do lançamento | `<= 200 ms` |
| Latência p95 da consulta consolidada | `<= 150 ms` |
| Frescor do saldo diário | `<= 5 s` na maior parte do tempo; `<= 60 s` sob volume acumulado controlado |
| RPO | `0` para lançamentos persistidos |
| RTO do consolidado | `<= 30 min` |
| Segurança de dados | criptografia em trânsito e em repouso |
| Auditabilidade | histórico imutável de lançamentos e eventos processados |

## Restrições arquiteturais relevantes

- A solução não deve cair em overengineering; o domínio é pequeno e o custo operacional importa.
- O consolidado precisa responder rápido, então calcular saldo em tempo real a partir da razão imutável não é a melhor estratégia de leitura.
- O domínio financeiro exige rastreabilidade, idempotência e trilha de auditoria.

## Critérios de aceite sugeridos

- Um lançamento válido gera persistência na razão imutável e evento publicável.
- Duplicidade com mesma chave de idempotência não duplica efeito financeiro.
- Se o consumidor do consolidado ficar indisponível, o recebimento de lançamentos continua.
- Ao restabelecer o consumidor, o volume acumulado é processado e o saldo converge.
- A API de saldo diário retorna o resultado em tempo compatível com uso operacional.

## Riscos de negócio considerados

- Duplicidade de requisição por falha de rede ou retentativa do cliente.
- Inconsistência entre origem transacional e relatório consolidado.
- Perda de mensagens em integração assíncrona.
- Crescimento de leitura sem estratégia de materialização.
- Dificuldade de suporte sem métricas e correlação entre chamadas.
