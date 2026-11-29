## ADR-001 — Utilização do padrão Transactional Outbox

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:03–09:08 (padrão e transação); 09:51–09:52 (UUID e snapshot do payload)
- **Responsável:** Larissa (Tech Lead)
- **Participantes:** Bruno (Engenheiro Pleno) e Diego (Engenheiro Sênior); Larissa conduziu e confirmou a decisão.

### Contexto
A mudança de status do pedido envolve operações no banco de dados, como atualização do pedido, registro no histórico de status e atualização de estoque. A inclusão de chamadas HTTP síncronas nesse fluxo poderia comprometer o desempenho e a disponibilidade da operação, especialmente quando os clientes estiverem indisponíveis.

Também é necessário garantir que a mudança de status do pedido não ocorra sem o registro do evento que deverá ser enviado ao cliente.
Decisão
Adotar o padrão Transactional Outbox utilizando o MySQL existente.

O registro do evento na tabela webhook_outbox será realizado dentro da mesma transação SQL que efetua a mudança de status do pedido.

A transação deverá contemplar:
- Atualização do pedido.
- Inserção na order_status_history.
- Atualização de estoque.
- Inserção do evento na webhook_outbox.
O evento será armazenado como snapshot, já com o payload renderizado no momento da mudança de status.
Consequências
- Garantia de consistência entre a alteração do pedido e o registro do evento.
- Caso a transação falhe, o evento também não será registrado.
- Caso a transação seja concluída, o evento estará persistido para processamento.
- O envio de notificações não impactará diretamente a transação de negócio.
- Será necessário manter e monitorar a tabela de outbox.
Alternativas consideradas
Alternativa	Motivo da rejeição
HTTP síncrono no Order Service	Pode bloquear a operação e comprometer o desempenho
Redis Streams	Exigiria infraestrutura adicional
Registro do evento fora da transação	Risco de inconsistência entre pedido e evento

