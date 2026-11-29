## ADR-003 — Política de Retry e Dead Letter Queue

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:14–09:19
- **Responsável:** Larissa (Tech Lead)
- **Participantes:** Diego (Engenheiro Sênior) e Bruno (Engenheiro Pleno); Larissa conduziu e confirmou as decisões.

### Contexto
Os endpoints externos dos clientes podem apresentar indisponibilidade temporária, timeout ou falhas HTTP. O sistema deverá realizar novas tentativas sem comprometer o processamento dos demais eventos e deverá permitir o tratamento posterior de falhas persistentes.
Decisão
Adotar uma política de retry com backoff exponencial, limitada a cinco tentativas, com os intervalos definidos na reunião:
Tentativa	Intervalo
1	1 minuto
2	5 minutos
3	30 minutos
4	2 horas
5	12 horas

Após o esgotamento das tentativas, o evento deverá ser transferido para uma tabela específica webhook_dead_letter, contendo payload, motivo da falha e timestamp.

Será disponibilizado um endpoint administrativo para reprocessamento manual:

POST /admin/webhooks/dead-letter/:id/replay

O replay deverá recolocar o evento na outbox para processamento.
Consequências
- Tratamento de falhas temporárias de clientes.
- Evita retry indefinido.
- Eventos com falha persistente permanecem disponíveis para análise e reprocessamento.
- Será necessário implementar controle de tentativas e agendamento de retry.
- Será necessário manter a DLQ e os mecanismos de replay.
Alternativas consideradas
Alternativa	Motivo da rejeição
Retry indefinido	Eventos podem permanecer pendentes indefinidamente
Três tentativas	Insuficiente para indisponibilidades prolongadas
Marcar falhas somente na outbox	Preferência por separar falhas persistentes da fila principal

