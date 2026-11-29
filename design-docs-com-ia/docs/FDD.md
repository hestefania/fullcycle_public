# FDD — Feature Design Document: Sistema de Webhooks Outbound

## 1. Contexto e Motivação Técnica
Implementação de um sistema de notificações proativas via Webhooks para clientes B2B. Atualmente, os clientes realizam polling excessivo no endpoint `GET /orders`, o que gera carga desnecessária e latência na percepção de mudanças de status. O sistema deve garantir que toda mudança de status de pedido seja notificada de forma confiável e segura, utilizando o padrão **Transactional Outbox**.

## 2. Objetivos Técnicos
- **Consistência Atômica:** Garantir que o pedido só mude de status se o evento de notificação for registrado com sucesso na mesma transação SQL.
- **Baixa Latência:** Objetivo de entrega da notificação em menos de 10 segundos após a mudança de status.
- **Segurança:** Autenticidade garantida por assinaturas HMAC-SHA256 e obrigatoriedade de URLs HTTPS.
- **Resiliência:** Mecanismo de retry com backoff exponencial/definido e Dead Letter Queue (DLQ) para falhas persistentes.

## 3. Escopo e Exclusões
- **Escopo:**
  - CRUD de configurações de webhook por `customer_id`.
  - Registro de eventos na tabela `webhook_outbox`.
  - Worker assíncrono para processamento e envio HTTP.
  - Histórico de entregas (`webhook_deliveries`).
  - Gestão de DLQ e Replay administrativo para usuários `ADMIN`.
- **Exclusões:**
  - Dashboards visuais para clientes (gerenciado pelo time de frontend).
  - Notificações via e-mail ou SMS.
  - Rate limiting de saída (ponto a observar em fases futuras).

## 4. Fluxos Detalhados

### 4.1. Registro do Evento (Transactional Outbox)
Dentro do método `OrderService.changeStatus` , a transação do Prisma deve ser estendida:
1. O serviço de pedidos executa as validações de status e estoque.
2. Atualiza o status do pedido e insere o registro em `OrderStatusHistory`.
3. Busca webhooks ativos do `customer_id` que possuam filtro para o status de destino (`toStatus`).
4. Para cada webhook qualificado:
   - Renderiza o snapshot do payload (JSON enxuto sem itens).
   - Insere na tabela `webhook_outbox` com status `PENDING`.
5. Se a inserção na outbox falhar, a transação do banco sofre rollback total (garante atomicidade).

### 4.2. Processamento pelo Worker
O worker principal é um processo Node.js independente que executa `npm run worker`:
1. Realiza polling a cada 2 segundos no banco de dados.
2. Busca um batch de registros `PENDING` ou `RETRY_PENDING`.
3. Para cada registro:
   - Marca como `PROCESSING`.
   - Recupera a `secret` do webhook para gerar a assinatura `HMAC-SHA256` do corpo.
   - Realiza o POST HTTP com timeout de 10s.
   - **Sucesso (2xx):** Marca como `DELIVERED` e registra a entrega no histórico.
   - **Falha:** Incrementa contador de tentativas e agenda o próximo retry.
   - **DLQ:** Após 5 tentativas falhas, move o registro para `webhook_dead_letter`.



## 7. Contratos Públicos (Endpoints)

### 7.1. Gerenciamento de Webhooks
- **POST /api/v1/customers/:customerId/webhooks**
  - **Request Body:**
    ```json
    {
      "url": "https://api.atlascomercial.com.br/webhooks/orders",
      "events": ["order.status_changed"],
      "active": true
    }
    ```
  - **Response (201 Created):**
    ```json
    {
      "id": "789e4567-e89b-12d3-a456-426614174000",
      "secret": "whsec_b3V0Ym94X3NlY3JldF9leGFtcGxlXzEyMzQ1Ng==",
      "url": "https://api.atlascomercial.com.br/webhooks/orders",
      "active": true
    }
    ```

### 7.2. Histórico e Operações
- **GET /api/v1/webhooks/:id/deliveries**
  - **Response (200 OK):**
    ```json
    {
      "data": [
        {
          "id": "uuid-entrega-1",
          "eventId": "uuid-evento-1",
          "statusCode": 200,
          "responseTimeMs": 145,
          "status": "DELIVERED",
          "payload": {
            "event_id": "uuid-evento-1",
            "event_type": "order.status_changed",
            "order_id": "uuid-pedido-1",
            "from_status": "PENDING",
            "to_status": "PAID"
          },
          "createdAt": "2026-11-29T10:00:00Z"
        }
      ],
      "pagination": { "page": 1, "pageSize": 10, "total": 1 }
    }
    ```

- **POST /api/v1/admin/webhooks/dead-letter/:id/replay**
  - **Response (200 OK):**
    ```json
    { "message": "Event successfully returned to outbox for retry", "new_event_id": "uuid-novo-evento" }
    ```

## 6. Matriz de Erros (WEBHOOK_*)

| Código | Mensagem de Exemplo | Status |
| :--- | :--- | :--- |
| `WEBHOOK_INVALID_URL` | A URL deve utilizar o protocolo HTTPS. | 400 |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | O payload gerado excede o limite de 64 KB. | 413 |
| `WEBHOOK_NOT_FOUND` | Configuração de webhook não encontrada. | 404 |
| `WEBHOOK_FORBIDDEN` | Usuário não tem permissão para gerenciar webhooks deste cliente. | 403 |

## 8. Estratégias de Resiliência
- **Retry Policy:** 5 tentativas com intervalos crescentes (1m, 5m, 30m, 2h, 12h).
- **Idempotência:** Cabeçalho `X-Event-Id` (UUID) enviado em todas as requisições para que o cliente possa deduplicar.
- **Timeouts:** Limite rigoroso de 10 segundos para evitar que o worker fique preso em endpoints lentos.

## 9. Observabilidade
- **Logs:** Utilização do `Pino` (já presente no projeto) para logar sucessos e falhas de envio.
- **Métricas Sugeridas:**
  - Contagem de eventos na DLQ.
  - Latência média entre `created_at` (outbox) e `delivered_at` (log).

## 10. Integração com o Sistema Existente

### 10.1. schema-prisma`
Adição dos modelos `WebhookConfig`, `WebhookOutbox`, `WebhookDeadLetter` e `WebhookDeliveryLog`.

### 10.2. order
Modificação do método `changeStatus` para integrar a lógica de publicação na outbox de forma transacional.

### 10.3. errors
Implementação de classes de erro específicas herdando de `AppError` com os códigos `WEBHOOK_*`.

### 10.4. routes
Injeção do novo arquivo de rotas `webhook.routes.ts`.












## 12. Estratégia de testes e validação

### Testes unitários

-   Validar schemas Zod para URLs HTTPS, filtros de status e tamanho
    máximo de payload.
-   Validar geração de UUID e montagem do payload snapshot.
-   Validar assinatura HMAC-SHA256 e rotação de secret.
-   Validar cálculo e progressão dos intervalos de retry.
-   Validar mapeamento de erros com `AppError` e códigos `WEBHOOK_`.
-   Validar aplicação dos filtros de status por endpoint.

### Testes de integração

-   Verificar que a alteração de status e a inserção na outbox ocorrem
    na mesma transação.
-   Simular falha na inserção da outbox e verificar rollback da
    transação.
-   Verificar que o worker acessa o mesmo banco usando seu próprio
    `PrismaClient`.
-   Verificar polling, seleção de pendentes, envio HTTP e atualização de
    estado.
-   Simular respostas de sucesso, erros HTTP, timeout e endpoint
    indisponível.
-   Verificar persistência dos registros na DLQ após cinco tentativas.
-   Verificar replay administrativo, autorização `ADMIN` e auditoria.
-   Verificar CRUD e consulta do histórico de deliveries.

### Testes ponta a ponta

-   Alterar o status de um pedido e confirmar o recebimento da
    notificação em endpoint de teste.
-   Verificar o conteúdo do payload e os headers.
-   Confirmar a validação da assinatura com a secret correspondente.
-   Verificar que o payload representa o estado do pedido no momento da
    mudança, mesmo que o pedido seja alterado posteriormente.
-   Simular duplicidade e confirmar a estabilidade do `X-Event-Id`.
-   Medir a latência entre a alteração do status e o recebimento da
    notificação, validando o objetivo inferior a 10 segundos em
    condições de teste representativas.

### Validação de segurança

-   Revisão de código por Sofia antes do deploy, com pelo menos dois
    dias úteis reservados.
-   Verificar rejeição de URLs que não utilizem HTTPS.
-   Verificar geração, armazenamento, uso e rotação das secrets.
-   Verificar assinatura HMAC-SHA256 e headers de timestamp.
-   Verificar limite de payload e timeout HTTP.
-   Verificar proteção do endpoint de replay por role `ADMIN` e registro
    de auditoria.

### Validação operacional

-   Observar latência de entrega, volume de eventos pendentes, falhas,
    retries e registros na DLQ.
-   Observar o comportamento em rajadas de eventos por cliente para
    avaliar futuramente a necessidade de rate limiting.
-   Acompanhar o crescimento da outbox e definir posteriormente a
    política de arquivamento/retenção, que não foi fechada na reunião.





## 11. Critérios de Aceite Técnicos
- [ ] Transação atômica garantida no Prisma.
- [ ] Assinatura HMAC válida enviada no header `X-Signature`.
- [ ] Bloqueio de URLs não-HTTPS.
- [ ] Worker executando como processo isolado da API.
- [ ] Suporte a rotação de secrets com 24h de carência.
