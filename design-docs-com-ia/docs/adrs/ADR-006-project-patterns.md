## ADR-006 — Reutilização dos padrões existentes e organização do módulo Webhooks

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:27–09:30
- **Responsável:** Larissa (Tech Lead)
- **Participantes:** Bruno (Engenheiro Pleno) e Diego (Engenheiro Sênior); Larissa conduziu e confirmou a decisão.

### Contexto
O projeto possui padrões estabelecidos para organização dos módulos de negócio, tratamento de erros, validação de dados, logging e acesso ao banco de dados.

A implementação dos Webhooks deverá manter consistência com a arquitetura existente, evitando a introdução de novos padrões ou tecnologias sem necessidade.
Decisão
Implementar o módulo de Webhooks seguindo a estrutura existente em src/modules, reutilizando os padrões e componentes já disponíveis na aplicação.

O módulo deverá seguir a organização:
- Controller.
- Service.
- Repository.
- Routes.
- Schemas.
Deverão ser reutilizados:
- AppError.
- Pino.
- Middleware centralizado de erros.
- Prisma.
- Schemas Zod.
- Padrão de códigos de erro com prefixo WEBHOOK_.
- Middleware de autorização requireRole para o endpoint de replay, exigindo role ADMIN.
A integração com o Order Service deverá utilizar uma função de publicação de evento que receba o contexto da transação atual, permitindo que o registro na outbox ocorra dentro da transação de mudança de status.
Consequências
- Consistência com a arquitetura existente.
- Redução da curva de aprendizado e manutenção.
- Reutilização de mecanismos de logging, validação e tratamento de erros.
- Menor necessidade de dependências adicionais.
- O módulo de Webhooks seguirá o padrão de organização utilizado pelos demais módulos.
- A integração com o Order Service deverá respeitar o contexto transacional.
Alternativas consideradas
Alternativa	Motivo da rejeição
Criar arquitetura independente	Aumentaria complexidade e divergência do padrão existente
Introduzir novo framework de erros	Desnecessário, já existe AppError
Criar infraestrutura adicional de logging	Pino já está disponível
Integrar via chamada fora da transação	Comprometeria a garantia do padrão Outbox

