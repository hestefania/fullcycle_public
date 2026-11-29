## Tracker — Sistema de Webhooks de Notificação de Pedidos

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte |
| :--- | :--- | :--- | :--- | :--- |
| ADR-001 | `docs/adrs/ADR-001-transactional-outbox.md` | Decisão | Transactional Outbox no MySQL, evento na mesma transação da mudança de status e payload armazenado como snapshot. Redis Streams descartado por exigir infraestrutura adicional. | [09:03] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-polling.md` | Decisão | Worker em processo separado, polling a cada 2 segundos e modelo inicial single-worker. Ordenação sequencial inicial, sem garantia global com múltiplos workers. | [09:08] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-dlq.md` | Decisão | Cinco tentativas com backoff de 1m/5m/30m/2h/12h; depois, mover para DLQ separada com replay administrativo. Replay exige ADMIN e auditoria. | [09:14] Larissa |
| ADR-004 | `docs/adrs/ADR-004-webhook-security.md` | Decisão | HMAC-SHA256, secret por endpoint com rotação e coexistência de 24h, HTTPS obrigatório, payload até 64KB e timeout HTTP de 10s. | [09:19] Sofia |
| ADR-005 | `docs/adrs/ADR-005-at-least-once-idempotency.md` | Decisão | Entrega at-least-once com `event_id` no header `X-Event-Id` para deduplicação pelo cliente; exactly-once descartado pela complexidade. | [09:24] Larissa |
| ADR-006 | `docs/adrs/ADR-006-project-patterns.md` | Decisão | Reutilizar padrões de módulo, AppError, Pino, middleware, Prisma e Zod; erros com prefixo `WEBHOOK_`. | [09:27] Larissa |
| OUT-OF-SCOPE-001 | — | Fora de escopo | Notificações por email poderão ser consideradas em fase futura, após medir o impacto. | [09:37] Larissa |
| OUT-OF-SCOPE-002 | — | Fora de escopo | Não implementar inicialmente rate limiting de saída por cliente; observar o comportamento e decidir depois. | [09:38] Larissa |
| OUT-OF-SCOPE-003 | — | Fora de escopo | Dashboard visual não será incluído; nesta fase a entrega será por endpoints/API. | [09:39] Larissa |
| OUT-OF-SCOPE-004 | — | Fora de escopo | Arquivamento de eventos entregues após aproximadamente 30 dias foi mencionado, sem detalhamento nesta feature. | [09:08] Diego |
| OUT-OF-SCOPE-005 | — | Fora de escopo | Redis Streams/Redis Cluster adicionaria infraestrutura; será usado MySQL com Transactional Outbox. | [09:06] Larissa |
| OUT-OF-SCOPE-006 | — | Fora de escopo | Exactly-once não será garantido; clientes deduplicam com `X-Event-Id` sob semântica at-least-once. | [09:24] Larissa |
| OUT-OF-SCOPE-007 | — | Fora de escopo | Iniciar com single-worker. Escala para múltiplos workers, particionamento por `order_id` ou lock pessimista fica para o futuro. | [09:12] Larissa |
| RF-001 | — | Requisito funcional | Cadastrar webhook via POST com URL HTTPS, customer_id, status inscritos e secret gerada pela plataforma. | [09:31] Marcos |
| RF-002 | — | Requisito funcional | Permitir edição do webhook por PATCH. | [09:33] Bruno |
| RF-003 | — | Requisito funcional | Permitir remoção do webhook por DELETE. | [09:33] Bruno |
| RF-004 | — | Requisito funcional | Disponibilizar GET para listar webhooks por customer_id. | [09:33] Bruno |
| RF-005 | — | Requisito funcional | Aplicar filtros de status por endpoint ao inserir o evento na outbox. | [09:33] Bruno |
| RF-006 | — | Requisito funcional | Registrar evento na webhook_outbox dentro da mesma transação SQL da mudança de pedido, histórico e estoque; falha deve causar rollback. | [09:40] Bruno |
| RF-007 | — | Requisito funcional | Renderizar e armazenar snapshot do payload ao inserir na outbox. | [09:51] Larissa |
| RF-008 | — | Requisito funcional | Worker separado da API, polling de 2s, batches pequenos, `src/worker.ts`, script `npm run worker` e PrismaClient próprio no mesmo banco. | [09:08] Larissa |
| RF-009 | — | Requisito funcional | Payload JSON com event_id, event_type, timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id e total_cents; sem items. | [09:43] Diego |
| RF-010 | — | Requisito funcional | Enviar `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`. | [09:44] Diego |
| RF-011 | — | Requisito funcional | Até 5 tentativas com intervalos de 1m, 5m, 30m, 2h e 12h; depois encaminhar para DLQ. | [09:14] Larissa |
| RF-012 | — | Requisito funcional | Guardar na webhook_dead_letter payload, motivo e timestamp dos eventos que esgotarem as tentativas. | [09:17] Diego |
| RF-013 | — | Requisito funcional | Endpoint `POST /admin/webhooks/dead-letter/:id/replay`, restrito a ADMIN, com auditoria e retorno do evento à outbox como pendente. | [09:18] Larissa |
| RF-014 | — | Requisito funcional | Disponibilizar `GET /webhooks/:id/deliveries` com histórico, resultado, payload, resposta e tempo de resposta; limite/paginação pendentes. | [09:34] Marcos |
| RF-015 | — | Requisito funcional | Permitir rotação da secret por endpoint; a antiga permanece válida por 24h. Contrato e autorização do endpoint pendentes. | [09:21] Sofia |
| RF-016 | — | Requisito funcional | CRUD autenticado; customer_id informado na requisição. Replay exige ADMIN e auditoria; validar escopo de acesso entre clientes. | [09:31] Larissa |
| RNF-001 | — | Requisito não funcional | Meta de entrega inferior a 10 segundos, com polling do worker a cada 2s; validar sob carga. | [09:02] Marcos |
| RNF-002 | — | Requisito não funcional | Envio HTTP assíncrono, sem bloquear a transação ou mudanças de status de outros pedidos. | [09:03] Larissa |
| RNF-003 | — | Requisito não funcional | Mudança do pedido e gravação do evento na outbox ocorrem na mesma transação SQL. | [09:06] Larissa |
| RNF-004 | — | Requisito não funcional | HMAC-SHA256, secret individual com rotação de 24h, HTTPS, rejeição acima de 64KB e timeout HTTP de 10s. | [09:19] Sofia |
| RNF-005 | — | Requisito não funcional | Semântica at-least-once; duplicidades possíveis e deduplicadas pelo consumidor via `X-Event-Id`. | [09:24] Larissa |
| RNF-006 | — | Requisito não funcional | Ordenação por created_at com worker único; sem garantia global com múltiplos workers. | [09:12] Larissa |
| RNF-007 | — | Requisito não funcional | Índices para status e created_at; worker lê eventos pendentes em batches pequenos. | [09:07] Diego |
| RNF-008 | — | Requisito não funcional | Reutilizar AppError, códigos `WEBHOOK_`, Pino, middleware centralizado, Prisma, Zod, estrutura modular e requireRole. | [09:27] Larissa |
| RNF-009 | — | Requisito não funcional | Manter payload enxuto, sem items, e respeitar limite máximo de 64KB. | [09:23] Larissa |

## Definições do FDD rastreáveis pelo código

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte |
| :--- | :--- | :--- | :--- | :--- |
| FDD-CODIGO-001 | `docs/FDD.md` § 4.1 | Definição rastreável pelo código | Criar pedido com ao menos um item, agregar itens repetidos por produto, validar cliente e produtos ativos, calcular subtotal/desconto/total e gravar pedido e histórico inicial em transação. | CODIGO `src/modules/orders/order.service.ts` |
| FDD-CODIGO-002 | `docs/FDD.md` § 4.1 | Definição rastreável pelo código | Alterar status do pedido somente em transições permitidas; bloquear status repetido ou inválido e persistir a mudança e o histórico na mesma transação. | CODIGO `src/modules/orders/order.service.ts`; `src/modules/orders/order.status.ts` |
| FDD-CODIGO-003 | `docs/FDD.md` § 4.1 | Definição rastreável pelo código | Debitar estoque ao avançar para status que exige baixa, validar disponibilidade e repor estoque ao cancelar, dentro da transação de alteração de status. | CODIGO `src/modules/orders/order.service.ts`; `src/modules/orders/order.status.ts` |
| FDD-CODIGO-004 | `docs/FDD.md` § 7 | Definição rastreável pelo código | Disponibilizar rotas autenticadas para listar, consultar, criar, alterar status e excluir pedidos, com validação de parâmetros, query e body. | CODIGO `src/modules/orders/order.routes.ts`; `src/modules/orders/order.schemas.ts` |
| FDD-CODIGO-005 | `docs/FDD.md` § 7 | Definição rastreável pelo código | Validar entrada de pedidos com UUIDs, quantidade positiva, itens obrigatórios, desconto não negativo e motivo limitado; validar paginação e filtros da listagem. | CODIGO `src/modules/orders/order.schemas.ts` |
| FDD-CODIGO-006 | `docs/FDD.md` § 10 | Definição rastreável pelo código | Manter persistência relacional de clientes, produtos, pedidos, itens, histórico de status e sequência de numeração, incluindo índices e restrições do domínio. | CODIGO `prisma/schema.prisma` |
| FDD-CODIGO-007 | `docs/FDD.md` § 7 | Definição rastreável pelo código | Exigir autenticação Bearer nas rotas de pedidos e mapear falhas de autenticação e autorização para erros HTTP. | CODIGO `src/middlewares/auth.middleware.ts`; `src/modules/orders/order.routes.ts` |
