# PRD --- Sistema de Webhooks de Notificação de Pedidos

**Caminho:** `docs/PRD.md`\
**Status:** Proposta baseada na reunião técnica\
**Feature:** Webhooks outbound para notificações de alteração de status
de pedidos\
**Participantes da definição:** Larissa (Tech Lead), Marcos (Product
Manager), Bruno (Engenheiro Pleno), Diego (Engenheiro Sênior) e Sofia
(Engenheira de Segurança)

------------------------------------------------------------------------

## 1. Resumo e contexto da feature

Implementar um sistema de webhooks outbound para que clientes B2B
recebam notificações quando o status de seus pedidos mudar na
plataforma.

A solução permitirá que cada cliente cadastre endpoints HTTPS, selecione
os status de pedido sobre os quais deseja receber notificações e
consulte o histórico de entregas. O envio será assíncrono, por meio do
padrão Transactional Outbox no MySQL existente e de um worker executado
em processo separado da API.

A entrega será do tipo **at-least-once**. Cada evento terá um
identificador UUID enviado no header `X-Event-Id`, permitindo que o
cliente faça deduplicação.

A feature foi solicitada formalmente por três clientes B2B: Atlas
Comercial, MaxDistribuição e Nova Cargo. (Reunião técnica, 09:00--09:03)

## 2. Problema e motivação

Atualmente, os clientes consultam repetidamente o endpoint `GET /orders`
para descobrir se houve alteração no status de seus pedidos. Esse
polling frequente torna as integrações mais lentas e caras para os
clientes e não oferece uma notificação proativa.

Os clientes consideram aceitável um atraso inferior a 10 segundos para
caracterizar a notificação como "tempo real". A Atlas Comercial também
sinalizou risco de migração para um concorrente caso a capacidade não
seja entregue até o fim do trimestre. (09:00--09:02)

A feature busca reduzir a dependência de consultas repetitivas, melhorar
a experiência de integração B2B e disponibilizar notificações confiáveis
sem tornar a atualização de pedidos dependente da disponibilidade dos
sistemas dos clientes.

## 3. Público-alvo e cenários de uso

### Público-alvo

-   Clientes B2B que integram seus sistemas à plataforma.
-   Inicialmente, Atlas Comercial, MaxDistribuição e Nova Cargo.
-   Usuários autenticados que administram configurações de webhook para
    um `customer_id`.
-   Administradores com role `ADMIN`, responsáveis por operações de
    replay da DLQ.

### Cenários de uso

1.  **Cadastrar um webhook:** o cliente informa a URL HTTPS e os status
    de pedido que deseja acompanhar. A plataforma gera uma secret e a
    devolve na criação.
2.  **Atualizar uma configuração:** o cliente altera a URL, os filtros
    de status ou outros dados permitidos da configuração.
3.  **Remover uma configuração:** o cliente exclui um webhook que não
    deseja mais utilizar.
4.  **Consultar configurações:** o cliente lista os webhooks associados
    a um `customer_id`.
5.  **Receber uma notificação:** quando o status de um pedido muda para
    um status inscrito, a plataforma registra um evento e o worker envia
    uma requisição HTTP ao endpoint configurado.
6.  **Validar a origem da notificação:** o cliente verifica a assinatura
    HMAC-SHA256 usando a secret daquele endpoint.
7.  **Deduplicar notificações:** se receber o mesmo evento mais de uma
    vez, o cliente usa `X-Event-Id` para identificar a duplicidade.
8.  **Consultar entregas:** o cliente consulta o histórico de entregas,
    incluindo sucesso ou falha, payload, resposta e tempo de resposta.
9.  **Reprocessar uma falha permanente:** um usuário com role `ADMIN`
    solicita o replay de um registro da dead-letter queue; a operação
    deve ser auditada.

## 4. Objetivos e métricas de sucesso

### Objetivos

-   Notificar os clientes sobre mudanças de status de pedidos com atraso
    inferior a 10 segundos, conforme requisito informado pelos clientes.
-   Evitar que a disponibilidade ou lentidão do endpoint do cliente
    bloqueie a transação de alteração do pedido.
-   Garantir que a alteração do pedido e o registro do evento sejam
    atômicos.
-   Oferecer mecanismo de retry e recuperação de eventos que não puderam
    ser entregues.
-   Proteger a autenticidade e a integridade das notificações.
-   Permitir que clientes configurem os status que desejam receber e
    consultem o histórico de entregas.

### Métricas de sucesso

  -----------------------------------------------------------------------
  Métrica                             Critério / objetivo
  ----------------------------------- -----------------------------------
  Latência de notificação             Entrega em menos de 10 segundos
                                      como objetivo de produto. O polling
                                      do worker será realizado a cada 2
                                      segundos.

  Consistência entre pedido e evento  Toda alteração de status confirmada
                                      deve registrar o evento
                                      correspondente na mesma transação;
                                      falha no registro deve provocar
                                      rollback.

  Processamento de falhas             Eventos com falha devem seguir a
                                      política definida de cinco
                                      tentativas e, após esgotá-las, ser
                                      persistidos na DLQ.

  Rastreabilidade                     Deve ser possível consultar o
                                      histórico de entregas e identificar
                                      eventos por UUID.

  Segurança                           Requisições enviadas devem conter
                                      assinatura HMAC-SHA256 e ser
                                      destinadas somente a URLs HTTPS.
  -----------------------------------------------------------------------

A reunião definiu os requisitos e mecanismos, mas não estabeleceu metas
quantitativas para taxa de sucesso, disponibilidade, volume ou
capacidade. Esses indicadores poderão ser definidos após a obtenção de
métricas reais de operação.

## 5. Escopo

### 5.1 Incluído

-   Webhooks exclusivamente outbound: a plataforma envia notificações
    aos clientes.
-   Tabela `webhook_outbox` no MySQL existente.
-   Registro do evento na mesma transação SQL que atualiza o pedido, o
    histórico de status e o estoque.
-   Armazenamento do payload como snapshot renderizado no momento da
    inserção na outbox.
-   Worker em processo separado da API, com entry-point `src/worker.ts`
    e execução por `npm run worker`.
-   Polling a cada 2 segundos, inicialmente com um único worker.
-   Índices na outbox para status e `created_at`; leitura de eventos
    pendentes em pequenos batches.
-   Configuração de webhooks por cliente, com URL, secret, estado ativo
    e filtros de status.
-   Endpoints de criação, edição, remoção e listagem de configurações.
-   Geração de secret por endpoint e suporte à rotação com período de
    coexistência de 24 horas.
-   Envio de payload JSON enxuto com os dados definidos neste documento.
-   Assinatura HMAC-SHA256 e headers de identificação e validação.
-   Timeout HTTP de 10 segundos.
-   Limite de payload de 64 KB; payload acima do limite deve ser
    rejeitado, não truncado.
-   Política de retry de cinco tentativas e transferência para tabela
    separada de dead-letter.
-   Endpoint administrativo para replay de eventos da DLQ, protegido por
    role `ADMIN` e com auditoria.
-   Endpoint para consulta do histórico de deliveries.
-   Entrega at-least-once com identificação de evento por UUID.
-   Reutilização dos padrões e componentes já existentes no projeto.

### 5.2 Fora de escopo — evidências da transcrição

Os itens abaixo foram descartados, adiados ou deixados para avaliação futura durante a reunião. Para manter a rastreabilidade, cada item é apresentado com a fala correspondente, o participante e o horário registrados na transcrição.

- **OUT-OF-SCOPE-001 — Notificações por e-mail:** Envio de e-mails ao cliente em caso de falhas consecutivas, podendo ser avaliado em fase futura.
- **OUT-OF-SCOPE-002 — Rate limiting por cliente:** Limitação de saída por cliente, cuja necessidade será avaliada após monitoramento do comportamento.
- **OUT-OF-SCOPE-003 — Dashboard visual:** Disponibilização de painel visual para clientes, mantendo a entrega exclusivamente por endpoints/API.
- **OUT-OF-SCOPE-004 — Arquivamento de eventos:** Arquivamento de eventos entregues após aproximadamente 30 dias, previsto para evolução futura.
- **OUT-OF-SCOPE-005 — Redis Streams / Redis Cluster:** Utilização dessas tecnologias, descartadas em favor do MySQL existente com Transactional Outbox.
- **OUT-OF-SCOPE-006 — Exactly-once:** Garantia de entrega exactly-once, adotando o modelo at-least-once com deduplicação por meio do `X-Event-Id`.
- **OUT-OF-SCOPE-007 — Múltiplos workers:** Processamento paralelo com múltiplos workers, iniciando a solução com single-worker.


 
## 6. Requisitos funcionais

### RF-01 --- Cadastro de webhook

A API deve permitir cadastrar um webhook por meio de endpoint `POST`.

Dados previstos: - `url`: URL de destino, obrigatoriamente HTTPS. -
`customer_id`: informado no body ou no path; não deve ser inferido do
JWT atual. - Lista de status/eventos que o cliente deseja receber. -
Estado ativo da configuração, conforme modelagem.

A secret deve ser gerada pela plataforma e devolvida na criação. Cada
endpoint deve possuir uma secret única.

### RF-02 --- Edição de webhook

A API deve disponibilizar `PATCH` para atualizar uma configuração de
webhook.

### RF-03 --- Remoção de webhook

A API deve disponibilizar `DELETE` para remover uma configuração de
webhook.

### RF-04 --- Listagem de webhooks

A API deve disponibilizar `GET` para listar os webhooks associados a um
`customer_id`.

### RF-05 --- Filtro de eventos por endpoint

Cada endpoint deve permitir a seleção dos status de pedido que deseja
receber. O filtro deve ser aplicado no momento da inserção na outbox. Se
nenhum webhook do cliente estiver inscrito para determinado status, o
evento não deve ser inserido para esse destino.

### RF-06 --- Registro atômico do evento

Quando o status do pedido mudar, a aplicação deve inserir o evento na
`webhook_outbox` dentro da mesma transação SQL que atualiza `orders`,
insere em `order_status_history` e atualiza o estoque.

Se a inserção na outbox falhar, a transação deve sofrer rollback. A
publicação deve receber o cliente transacional (`tx`) da transação
atual, conforme proposta discutida na reunião.

### RF-07 --- Snapshot do payload

O payload deve ser renderizado e armazenado no momento em que o evento é
inserido na outbox. Alterações posteriores no pedido não devem modificar
o conteúdo do evento já registrado.

### RF-08 --- Processamento assíncrono

Um worker independente da API deve consultar a outbox a cada 2 segundos,
buscar eventos pendentes mais antigos em pequenos batches, realizar o
envio e atualizar o estado do registro.

O worker deve executar como processo separado, com entry-point
`src/worker.ts`, script `npm run worker` e instância própria de
`PrismaClient`, conectada ao mesmo banco e usando a mesma
`DATABASE_URL`.

### RF-09 --- Payload da notificação

O worker deve enviar JSON contendo, no mínimo:

-   `event_id`
-   `event_type`, com valor como `order.status_changed`
-   `timestamp` em ISO 8601
-   `order_id`
-   `order_number`
-   `from_status`
-   `to_status`
-   `customer_id`
-   `total_cents`

O payload não deve incluir `items`. Para obter detalhes adicionais, o
cliente poderá consultar `GET /orders/:id`.

### RF-10 --- Headers da requisição

A requisição deve conter:

-   `X-Event-Id`: UUID único do evento.
-   `X-Signature`: assinatura HMAC-SHA256 do corpo.
-   `X-Timestamp`: timestamp do envio.
-   `X-Webhook-Id`: identificador da configuração do webhook.
-   `Content-Type: application/json`.

### RF-11 --- Retry

Em caso de falha no envio, o sistema deve executar até cinco tentativas,
com os intervalos definidos na reunião:

1.  1 minuto
2.  5 minutos
3.  30 minutos
4.  2 horas
5.  12 horas

Após esgotar as tentativas, o evento deve ser tratado como falha
permanente e movido para a DLQ.

### RF-12 --- Dead-letter queue

As falhas permanentes devem ser armazenadas em tabela separada,
denominada na reunião `webhook_dead_letter`, contendo: - Payload. -
Motivo da falha. - Timestamp.

A tabela deve preservar evidências para diagnóstico e reprocessamento.

### RF-13 --- Replay administrativo

A API deve disponibilizar:

`POST /admin/webhooks/dead-letter/:id/replay`

O endpoint deve: - Exigir role `ADMIN`. - Registrar em log/auditoria
quem executou o replay. - Recolocar o evento na outbox como pendente.

### RF-14 --- Histórico de entregas

A API deve disponibilizar `GET /webhooks/:id/deliveries` para o cliente
consultar o histórico de entregas, incluindo os últimos registros e,
conforme solicitado na reunião: - Resultado (sucesso/falha). -
Payload. - Resposta recebida. - Tempo de resposta.

A reunião citou como exemplo a consulta dos últimos 100 registros; o
limite exato e a paginação não foram formalmente definidos.

### RF-15 --- Rotação de secret

Deve existir suporte à rotação da secret de cada endpoint. Após a
rotação, a secret anterior deve permanecer válida em paralelo por 24
horas e deixar de ser válida ao fim desse período.
 
## 7. Requisitos não funcionais

### RNF-01 --- Latência

O objetivo de produto é que as notificações sejam entregues em menos de
10 segundos. O worker fará polling a cada 2 segundos. A reunião aceitou
essa frequência como adequada ao requisito.

### RNF-02 --- Isolamento do envio

O envio HTTP não pode ocorrer de forma síncrona dentro da transação de
alteração de status. A lentidão ou indisponibilidade do endpoint do
cliente não deve bloquear alterações de outros pedidos.

### RNF-03 --- Consistência transacional

A alteração de status e a inclusão do evento na outbox devem ocorrer na
mesma transação SQL.

### RNF-04 --- Segurança e integridade

-   Assinar o corpo da requisição com HMAC-SHA256.
-   Utilizar uma secret única por endpoint.
-   Permitir rotação de secret com coexistência de 24 horas.
-   Aceitar somente URLs HTTPS.
-   Rejeitar payloads acima de 64 KB.
-   Aplicar timeout de 10 segundos às chamadas HTTP.

### RNF-05 --- Entrega e idempotência

A garantia será at-least-once. O mesmo evento poderá ser entregue mais
de uma vez. O UUID em `X-Event-Id` deve permitir deduplicação pelo
cliente.

### RNF-06 --- Ordenação

Na implementação inicial, um único worker processará eventos em ordem de
`created_at`. A reunião registrou uma limitação: não há garantia de
ordenação global caso sejam introduzidos múltiplos workers. A ordenação
inicial é uma propriedade do processamento single-worker, não uma
garantia global permanente.

### RNF-07 --- Desempenho da outbox

A tabela deve possuir índices nos campos de status e `created_at`. O
worker deve buscar eventos pendentes em pequenos batches.

### RNF-08 --- Padrões técnicos

A implementação deve reutilizar: - `AppError` e o padrão existente de
erros. - Prefixo `WEBHOOK_` para códigos de erro do módulo. - Pino para
logging. - Middleware centralizado de erros. - Prisma. - Zod para
schemas e validações. - Estrutura modular em `src/modules/webhooks`,
seguindo o padrão de controller, service, repository, routes e
schemas. - `requireRole` existente para validar role `ADMIN`.

### RNF-09 --- Payload enxuto

O payload não deve incluir os itens do pedido. O limite máximo é 64 KB.







## 8. Decisões e trade-offs principais Decisões arquiteturais e trade-offs
A solução de Webhooks adotará uma arquitetura assíncrona, priorizando consistência dos dados, confiabilidade na entrega, segurança e baixo acoplamento com os processos de negócio existentes.


| ADR | Decisão arquitetural | Justificativa e limitações |
|---|---|---|
| **ADR-001** | Transactional Outbox | Garante a persistência atômica dos eventos junto à alteração do pedido, utilizando o MySQL existente. Exige monitoramento e manutenção da tabela de eventos. |
| **ADR-002** | Worker independente com polling de 2 segundos | Desacopla o processamento da API e atende ao objetivo de entrega em menos de 10 segundos. O modelo inicial single-worker simplifica a operação, mas limita o processamento paralelo. |
| **ADR-003** | Retry e Dead Letter Queue (DLQ) | Define até cinco tentativas com backoff exponencial. Falhas persistentes são direcionadas à DLQ, permitindo análise e reprocessamento manual. |
| **ADR-004** | Segurança com HMAC-SHA256 | Utiliza assinatura individual por endpoint, HTTPS e rotação de secrets, garantindo autenticidade e integridade dos eventos. |
| **ADR-005** | Entrega At-least-once e idempotência | Utiliza identificador único `X-Event-Id` para permitir deduplicação. Os clientes devem implementar mecanismos para evitar processamento duplicado. |
| **ADR-006** | Reutilização de padrões e organização modular | Mantém os padrões, componentes e tecnologias existentes na aplicação, reduzindo complexidade e dependências adicionais. |--

## 9. Dependências

-   Banco MySQL existente e possibilidade de criar as tabelas
    `webhook_outbox` e `webhook_dead_letter`.
-   Prisma e `DATABASE_URL` disponíveis também para o processo do
    worker.
-   Serviço de pedidos (`OrderService`), especialmente o método
    `changeStatus`.
-   Transação atual que atualiza `orders`, `order_status_history` e
    estoque.
-   Módulo de autenticação e JWT existentes.
-   Mecanismo `requireRole` para autorização de administradores.
-   Pino e middleware centralizado de erros.
-   Padrões de `AppError` e schemas Zod.
-   Clientes B2B capazes de receber HTTPS, validar HMAC-SHA256 e
    deduplicar eventos.
-   Revisão de segurança por Sofia antes do deploy, com reserva de pelo
    menos dois dias úteis.
-   Documentação de integração no portal de desenvolvedores, a ser
    atualizada pelo Product Manager.

## 10. Riscos e mitigação

  -----------------------------------------------------------------------
  Risco                   Impacto                 Mitigação definida ou
                                                  necessária
  ----------------------- ----------------------- -----------------------
  Endpoint do cliente     Falha ou atraso na      Timeout de 10 segundos,
  indisponível ou lento   entrega.                cinco tentativas com
                                                  backoff e DLQ após
                                                  esgotar as tentativas.

  Evento não registrado   Inconsistência entre o  Inserir na outbox
  junto à mudança do      estado do pedido e a    dentro da mesma
  pedido                  notificação.            transação; falha na
                                                  outbox deve causar
                                                  rollback.

  Duplicidade de          Cliente pode processar  Enviar UUID em
  notificações            o mesmo evento mais de  `X-Event-Id` e
                          uma vez.                documentar a
                                                  deduplicação no
                                                  consumidor.

  Exposição ou vazamento  Terceiros podem tentar  Secret única por
  de secret               forjar notificações.    endpoint, HMAC-SHA256 e
                                                  rotação com período de
                                                  coexistência de 24
                                                  horas.

  Payload excessivamente  Aumento de custo ou     Limite de 64 KB e
  grande                  comportamento           rejeição, sem
                          inesperado no           truncamento.
                          consumidor.             

  Perda de ordenação com  Cliente pode receber    Iniciar com
  múltiplos workers       mudanças de um pedido   single-worker e
                          fora de ordem.          documentar a limitação;
                                                  avaliar particionamento
                                                  por `order_id` ou lock
                                                  pessimista antes de
                                                  paralelizar.

  Crescimento da tabela   Consultas e             Índices em status e
  de outbox               processamento podem     `created_at`, batches
                          ficar mais lentos.      pequenos. Arquivamento
                                                  após cerca de 30 dias
                                                  foi mencionado, mas sua
                                                  política ficou fora do
                                                  escopo e precisa ser
                                                  definida.

  Rajadas de notificações Um cliente pode receber Monitorar o
  para um cliente         muitas chamadas em      comportamento
                          curto período.          inicialmente; rate
                                                  limiting de saída
                                                  permanece como ponto a
                                                  reavaliar.

  Erros na implementação  Risco de segurança na   Revisão de segurança
  de assinatura ou        integração.             obrigatória antes do
  geração de secret                               deploy, com pelo menos
                                                  dois dias úteis
                                                  reservados.
  -----------------------------------------------------------------------

## 11. Critérios de aceitação

1.  Dada uma mudança válida de status de pedido, quando a transação for
    confirmada, então o evento correspondente deve estar registrado na
    outbox.
2.  Dada uma falha ao inserir o evento na outbox, quando a transação for
    executada, então a alteração de status, o histórico e as demais
    atualizações da transação devem sofrer rollback.
3.  Dado um webhook configurado para determinados status, quando um
    pedido mudar para um status não selecionado, então não deve ser
    criado evento para aquele endpoint.
4.  Dado um webhook configurado para o status de destino, quando o
    pedido mudar para esse status, então o evento deve ser
    disponibilizado para o worker.
5.  Dado um evento na outbox, quando o worker executar seu ciclo de
    polling, então deve tentar entregá-lo ao endpoint configurado sem
    executar a chamada HTTP dentro da transação de alteração do pedido.
6.  Dada uma notificação enviada, então o corpo deve conter os campos
    definidos neste PRD e não deve conter `items`.
7.  Dada uma notificação enviada, então os headers `X-Event-Id`,
    `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e
    `Content-Type: application/json` devem estar presentes.
8.  Dado um endpoint configurado com secret, então a assinatura enviada
    deve ser HMAC-SHA256 calculada sobre o corpo da requisição.
9.  Dada uma URL HTTP ou um payload acima de 64 KB, quando a
    configuração ou o envio for validado, então a operação deve ser
    rejeitada.
10. Dado um endpoint que não responda em até 10 segundos, então a
    tentativa deve ser considerada falha e seguir a política de retry.
11. Dada uma falha de entrega, então o sistema deve aplicar os
    intervalos de retry definidos e limitar o processo a cinco
    tentativas.
12. Dado um evento que esgotou as tentativas, então ele deve ser
    armazenado na tabela de dead-letter com payload, motivo da falha e
    timestamp.
13. Dado um usuário sem role `ADMIN`, quando tentar executar replay da
    DLQ, então a API deve negar a operação.
14. Dado um usuário com role `ADMIN`, quando executar replay, então o
    evento deve voltar à outbox como pendente e a identidade do executor
    deve ser registrada para auditoria.
15. Dada uma secret rotacionada, então a secret anterior deve continuar
    válida durante 24 horas e deixar de ser válida após esse período.
16. Dado um cliente autenticado, então deve conseguir cadastrar, editar,
    remover e listar configurações de webhook, informando o
    `customer_id` na requisição.
17. Dado um webhook existente, então deve ser possível consultar o
    histórico de deliveries com resultado, payload, resposta e tempo de
    resposta.
18. Dado o processamento inicial com um único worker, então os eventos
    devem ser buscados em ordem de `created_at`; a documentação deve
    deixar explícita a limitação de ordenação se houver múltiplos
    workers.
19. Dado o mesmo evento enviado mais de uma vez, então o identificador
    UUID em `X-Event-Id` deve ser o mesmo para permitir que o cliente
    deduplique o evento.

## 13. Premissas e pontos em aberto

Os itens a seguir não foram completamente especificados na reunião e
precisam ser detalhados durante o design técnico ou implementação:

-   Contrato definitivo de paginação e limite do endpoint de histórico
    de deliveries; a reunião citou os últimos 100 registros como
    exemplo.
-   Modelo completo de estados da outbox e regras de transição entre
    pendente, processando, falhou e entregue.
-   Política formal de retenção e arquivamento dos eventos entregues.
-   Métricas operacionais e metas quantitativas de taxa de sucesso,
    disponibilidade e capacidade.
-   Regras detalhadas de autorização por `customer_id` para as operações
    de CRUD, além da exigência geral de autenticação registrada na
    reunião.
-   Contrato de resposta e códigos HTTP de cada endpoint.
-   Estratégia futura de paralelização do worker e preservação da
    ordenação por pedido.

## 14. Prazo e planejamento inicial

A estimativa registrada na reunião foi de **três sprints**, incluindo a
revisão de segurança antes do deploy.

Divisão indicativa discutida: - Modelagem da outbox e DLQ: uma sprint. -
Worker e retry: uma sprint. - CRUD de configuração e deliveries: meio
sprint. - Integração no `order.service` e testes ponta a ponta: meio
sprint. - HMAC, schemas e validações: incluídos no planejamento
estimado. - Revisão de segurança: reservar pelo menos dois dias úteis
antes do deploy.

A estimativa é preliminar e deve ser confirmada no planejamento do time.

## 15. Referência da definição

Este PRD foi elaborado com base na transcrição da **Reunião Técnica ---
Sistema de Webhooks de Notificação de Pedidos**, com duração aproximada
de 55 minutos.

Principais referências: - Contexto, clientes e latência esperada:
09:00--09:03. - Transactional Outbox e MySQL: 09:03--09:08. - Worker,
polling e ordenação: 09:08--09:14. - Retry e DLQ: 09:14--09:19. -
Segurança, assinatura e secrets: 09:19--09:24. - At-least-once e
idempotência: 09:24--09:26. - Padrões técnicos e estrutura do módulo:
09:27--09:30. - CRUD, filtros e histórico: 09:31--09:37. - Fora de
escopo e pontos a observar: 09:37--09:40. - Integração transacional,
payload e timeout: 09:40--09:45. - Estimativa e revisão de segurança:
09:45--09:49. - UUID e snapshot do payload: 09:51--09:52.
