# RFC 001 — Sistema de Webhooks de Notificação de Pedidos

**Autor:** Diego (Engenheiro Sênior)
**Status:** Em Revisão
**Data:** 29 de Novembro de 2026
**Revisores:** Larissa (Tech Lead), Marcos (Product Manager), Sofia (Engenheira de Segurança)

---


## 1. Resumo Executivo (TL;DR)
Propomos a implementação de um sistema de Webhooks Outbound para notificar clientes B2B sobre alterações no status de seus pedidos. A solução utiliza o padrão **Transactional Outbox** integrado ao banco MySQL existente, garantindo consistência atômica entre o estado do pedido e a notificação. O envio será processado de forma assíncrona por um **Worker isolado**, com garantia de entrega **at-least-once**, segurança via **HMAC-SHA256** e gestão de falhas através de **Retry Policy** e **Dead Letter Queue (DLQ)**.

## 2. Contexto e Problema
Atualmente, clientes B2B realizam polling constante no endpoint `GET /orders` para identificar mudanças de status. Este comportamento:
1.  Gera carga desnecessária na infraestrutura da API.
2.  Aumenta a latência na percepção do status pelo cliente.
3.  Impacta a experiência de integração, sendo um fator de risco de churn para grandes contas (ex: Atlas Comercial).

O objetivo é transformar esse modelo passivo em um modelo reativo (push), onde a plataforma notifica o cliente proativamente.

## 3. Proposta Técnica
### 3.1. Arquitetura Outbox (ADR-001)
Em vez de disparar chamadas HTTP síncronas durante a transação de pedido, utilizaremos uma tabela de `webhook_outbox` no banco MySQL existente. Isso isola a disponibilidade do cliente da estabilidade do nosso core business sem introduzir nova infraestrutura.
- **Atomicidade:** A inserção na outbox ocorre dentro do `$transaction` do Prisma no `OrderService`, na mesma transação da mudança de status do pedido.
- **Snapshot Renderizado:** O payload é armazenado como um snapshot renderizado no exato momento do registro na outbox, garantindo que a notificação reflita o estado daquela transição e ignore alterações posteriores.

### 3.2. Processamento Assíncrono (ADR-002)
O consumo e disparo dos eventos serão executados por um Worker totalmente independente da API principal.
- **Isolamento de Processo:** O worker possuirá entry-point próprio (`src/worker.ts`), script dedicado (`npm run worker`) e instância exclusiva do `PrismaClient`.
- **Polling e Concorrência:** O polling inicial será a cada **2 segundos**, rodando inicialmente em modo **single-worker** (sem paralelismo) para preservar a ordenação natural por `created_at` e atender à latência alvo de entrega inferior a 10 segundos.

### 3.3. Política de Retry e Dead Letter Queue (ADR-003)
Para lidar com indisponibilidades temporárias nos servidores dos clientes sem perder eventos:
- **Retry com Backoff:** Máximo de **5 tentativas** com intervalos progressivos de `1m`, `5m`, `30m`, `2h` e `12h`.
- **Dead Letter Queue (DLQ):** Após esgotar as 5 tentativas, o evento é movido para a DLQ.
- **Replay Administrativo:** Disponibilização do endpoint `POST /admin/webhooks/dead-letter/:id/replay`, protegido por autenticação com role `ADMIN` e registro de auditoria do executor.
- **Retenção:** Eventos entregues com sucesso têm previsão de arquivamento após ~30 dias (detalhamento técnico pendente).

### 3.4. Segurança, Contrato e Integridade (ADR-004)
Todas as requisições de saída seguirão padrões rígidos de segurança e transporte:
- **Autenticação e Rotação:** Payloads assinados com **HMAC-SHA256** utilizando um *secret* exclusivo por endpoint, com suporte a rotação de chaves e janela de **24 horas de coexistência** entre o secret antigo e o novo.
- **Restrições de Rede e Payload:** Uso obrigatório de **HTTPS**, timeout HTTP de **10 segundos** por tentativa e limite máximo de **64KB** por payload (eventos que excederem o limite serão rejeitados).
- **Headers Padronizados:** Toda requisição incluirá `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`.

### 3.5. Garantia de Entrega e Idempotência (ADR-005)
- **At-least-once:** O sistema garante que todo evento será entregue ao menos uma vez, podendo ocorrer duplicidades em cenários de falha de rede ou timeout.
- **Deduplicação no Cliente:** Cada evento recebe um identificador único (UUID) enviado no header `X-Event-Id` (e no corpo como `event_id`), permitindo que o consumidor identifique e descarte mensagens duplicadas.

### 3.6. Padrões de Projeto e Gestão de Endpoints (ADR-006)
A implementação seguirá integralmente a arquitetura e as bibliotecas já consolidadas no projeto:
- **Stack e Convenções:** Reutilização de `AppError` (com prefixo `WEBHOOK_` para códigos de erro), logger estruturado **Pino**, middlewares existentes, **Prisma** e validação de schemas com **Zod**.
- **APIs de Gestão:** CRUD autenticado para configuração de webhooks (exigindo `customer_id` na requisição), além de endpoints para consulta do histórico de *deliveries* com filtros por status.


### 3.7. Requisitos Funcionais  e nao Funcionais

Todos requisitos funcionais estao descritos no PRD.


## 4. Alternativas Consideradas

### 4.1. Redis Streams / Message Broker Externo
*   **Descrição:** Utilizar Redis ou RabbitMQ para gerenciar a fila de envios.
*   **Trade-off:** Embora ofereça maior vazão, exigiria a gestão de uma nova peça de infraestrutura. Dado que somos um time pequeno, a solução de Outbox no MySQL aproveita o backup, monitoramento e transacionalidade já existentes sem custo operacional incremental.

### 4.2. Envio HTTP Síncrono no Service
*   **Descrição:** Realizar a chamada HTTP diretamente no `OrderService.changeStatus`.
*   **Trade-off:** Rejeitado pois a lentidão ou queda do servidor do cliente impediria a conclusão do pedido na nossa plataforma, degradando a experiência do usuário final e aumentando o tempo de lock nas tabelas do banco.

## 5. Questões em Aberto

1.  **Rate Limiting de Saída:** Não definimos um limite de requisições por segundo para um mesmo cliente. Optamos por observar o tráfego inicial e implementar essa restrição apenas se houver risco de saturação do worker ou abusos.
2.  **Política de Retenção de Dados:** Foi discutido o arquivamento de registros entregues após 30 dias, mas a rotina técnica de limpeza (cleanup) não foi detalhada e será tratada como uma tarefa de manutenção futura.
3.  **Notificações por Email em Falhas:** O disparo de alertas por email ao cliente em caso de falhas consecutivas de entrega ficou fora desta fase e será reavaliado futuramente após medirmos o impacto operacional.
4.  **Dashboard Visual para o Cliente:** A interface gráfica de gestão de webhooks e acompanhamento de entregas será tratada como um projeto separado pelo time de frontend, ficando a entrega atual restrita aos endpoints de API.
5.  **Escala com Múltiplos Workers:** A operação iniciará em modo single-worker. A estratégia para paralelização futura (como particionamento por `order_id` ou uso de lock pessimista) permanece em aberto para fases posteriores.






## 6. Impacto e Riscos
- **Crescimento do Banco:** A tabela de outbox pode crescer rapidamente. **Mitigação:** Índices otimizados e planejamento de rotina de arquivamento.
- **Ordenação Global:** Com um único worker, a ordenação por `created_at` é preservada. Se escalarmos para múltiplos workers no futuro, a ordenação por pedido só será garantida se implementarmos particionamento por `order_id`.

## 7. Decisões Relacionadas

1. **ADR-001 — Utilização do padrão Transactional Outbox** [ADR-001: Transactional Outbox](docs/adrs/ADR-001-transactional-outbox.md)

2. **ADR-002 — Worker independente com polling** [ADR-002: Worker Polling Strategy ](docs/adrs/ADR-002-worker-polling.md)


3. **ADR-003 — Política de Retry e Dead Letter Queue**   [ADR-003: Retry and DLQ Policy](docs/adrs/ADR-003-retry-dlq.md)  
 
4. **ADR-004 — Segurança e assinatura dos Webhooks**[ADR-004: Webhook Security Standards](docs/adrs/ADR-004-webhook-security.md) 


5. **ADR-005 — Garantia de entrega At-least-once e Idempotência** [ADR-005: At-least-once Delivery](docs/adrs/ADR-005-at-least-once-idempotency.md)
 
6. **ADR-006 — Reutilização dos padrões existentes e organização do módulo Webhooks**[ADR-006: Project Patterns](docs/adrs/ADR-006-project-patterns.md) 