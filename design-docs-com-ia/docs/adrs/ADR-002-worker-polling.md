## ADR-002 — Worker independente com polling

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:08–09:11
- **Responsável:** Larissa (Tech Lead)
- **Participantes:** Diego (Engenheiro Sênior), Bruno (Engenheiro Pleno) e Marcos (Product Manager); Larissa conduziu e confirmou a decisão.

### Contexto
Os eventos de webhook precisam ser processados sem comprometer a operação principal da API. O processamento deverá ser desacoplado e capaz de continuar tratando eventos persistidos independentemente do ciclo de vida da aplicação principal.

A solução deverá atender ao requisito de entrega em menos de 10 segundos.
Decisão
Implementar um worker em processo separado da API, utilizando polling na tabela webhook_outbox, com intervalo de 2 segundos.

O worker será implementado em uma nova entry-point:

src/worker.ts

Será disponibilizado um script de execução independente, como npm run worker.

O worker utilizará a mesma base de dados e a mesma stack tecnológica do projeto, porém executará em processo Node.js separado e com instância própria do PrismaClient.

Inicialmente, será adotado o modelo single-worker.
Consequências
- Desacoplamento entre API e processamento de notificações.
- Possibilidade de reiniciar a API sem interromper diretamente o processo do worker.
- Polling periódico de eventos pendentes.
- Latência de processamento compatível com o requisito de negócio.
- A arquitetura inicial não contempla processamento paralelo por múltiplos workers.
- O modelo single-worker simplifica o processamento e a ordenação dos eventos.
Alternativas consideradas
Alternativa	Motivo da rejeição
Worker dentro da API	Acoplamento entre os processos e ciclo de vida
Trigger no banco	Não oferece mecanismo adequado de notificação externa do worker
Redis Streams	Infraestrutura adicional desnecessária para a fase inicial
