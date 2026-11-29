## ADR-005 — Garantia de entrega At-least-once e Idempotência

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:24–09:26
- **Responsável:** Larissa (Tech Lead)
- **Participantes:** Diego (Engenheiro Sênior), Bruno (Engenheiro Pleno), Sofia (Engenheira de Segurança) e Marcos (Product Manager); Larissa conduziu e confirmou a decisão.

### Contexto
O processamento de eventos pode resultar em entregas duplicadas, principalmente quando o cliente recebe o evento, mas a resposta HTTP não chega ao worker, levando o sistema a realizar uma nova tentativa.

Garantir exactly-once exigiria mecanismos adicionais de coordenação entre a plataforma e os sistemas externos.
Decisão
Adotar a garantia de entrega at-least-once.

Cada evento deverá possuir um identificador único event_id, gerado no momento da inserção na outbox e utilizado no header X-Event-Id.

Os clientes deverão utilizar esse identificador para deduplicação das notificações recebidas.

O identificador será único por evento e deverá permanecer consistente entre as tentativas de entrega.
Consequências
- Eventos poderão ser entregues mais de uma vez.
- Os clientes deverão implementar deduplicação.
- A plataforma não garantirá exactly-once.
- O identificador único permitirá identificar eventos repetidos.
- O modelo simplifica a arquitetura de entrega e retry.
Alternativas consideradas
Alternativa	Motivo da rejeição
Exactly-once	Exigiria coordenação entre sistemas e maior complexidade
At-most-once	Poderia resultar em perda de eventos
At-least-once sem identificador	Dificultaria a deduplicação pelo cliente
