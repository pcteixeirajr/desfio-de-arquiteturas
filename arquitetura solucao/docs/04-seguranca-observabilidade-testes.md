# Segurança, Observabilidade e Testes

## Segurança para consumo dos serviços

### Autenticação e autorização

- `OAuth 2.0` com fluxo de credenciais do cliente para integrações sistema a sistema.
- `JWT` com escopos distintos para escrita e leitura.
- segregação de perfis administrativos para reprocessamento e consulta operacional.

### Proteção de perímetro

- `AWS WAF` para filtragem básica de ataques comuns.
- limitação de taxa por cliente para evitar abuso e degradação.
- validação estrita de payload e tamanho de mensagem.

### Segurança dos dados

- criptografia em trânsito com `TLS 1.2+`.
- criptografia em repouso em DynamoDB, SQS e logs com `KMS`.
- mascaramento de dados sensíveis em logs.
- retenção de logs e trilhas conforme política corporativa.

### Segurança operacional

- segredos em `Secrets Manager`.
- menor privilégio para roles de execução.
- trilha de auditoria para chamadas administrativas.
- separação entre ambientes e contas por estágio.

## Observabilidade

### Logs

- logs estruturados em JSON.
- `correlacaoId`, `solicitacaoId`, `comercianteId`, `dataNegocio` e `eventoId` em todos os pontos críticos.
- logs de negócio separados de logs técnicos para facilitar suporte.

### Métricas

Indicadores mínimos:

- quantidade de lançamentos recebidos;
- taxa de rejeição por validação;
- volume de duplicidade por idempotência;
- profundidade da fila;
- idade do evento mais antigo na fila;
- tempo entre lançamento aceito e saldo atualizado;
- latência p95 das APIs;
- taxa de erro por endpoint;
- quantidade de reprocessamentos.

### Alertas

- fila acima do limiar esperado por mais de `5 min`;
- falha contínua do consumidor;
- erro 5xx acima do percentual definido;
- aumento anormal de duplicidade;
- projeção sem atualização dentro da janela de frescor.

### Painéis

Um painel operacional deve consolidar:

- disponibilidade por serviço;
- volume acumulado na fila;
- latência das APIs;
- volume de lançamentos por hora;
- saldo consolidado atualizado por estabelecimento;
- reprocessamentos em andamento e concluídos.

## Estratégia de testes

### Testes unitários

- validação de payload;
- regras de idempotência;
- cálculo de impacto financeiro;
- políticas de autorização.

### Testes de integração

- persistência da razão imutável;
- gravação e publicação da saída transacional;
- consumo da fila e atualização da projeção;
- recuperação após reentrega de evento.

### Testes de contrato

- contrato da API de lançamentos;
- contrato da API de consolidado;
- compatibilidade do evento `EventoLancamentoRegistrado`.

### Testes de carga

Objetivo mínimo:

- validar `50 req/s` na consulta do consolidado;
- medir latência p95 e taxa de erro;
- simular crescimento do volume acumulado e recuperação controlada.

### Testes de resiliência

Cenários prioritários:

- indisponibilizar o consumidor do consolidado e comprovar que a API de lançamentos segue operando;
- reativar o consumidor e confirmar processamento do volume acumulado;
- forçar duplicidade de evento e validar idempotência;
- interromper temporariamente o publicador e validar escoamento posterior da saída transacional.

## Critérios objetivos de aprovação técnica

- lançamento aceito não pode ser perdido;
- duplicidade não pode alterar o saldo duas vezes;
- o volume acumulado precisa convergir após recuperação;
- consulta do saldo deve se manter rápida sob carga prevista;
- trilha de diagnóstico deve ser suficiente para auditoria e suporte.
