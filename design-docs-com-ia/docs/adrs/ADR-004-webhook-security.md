## ADR-004 — Segurança e assinatura dos Webhooks

### Status: 
ACEITO

### Registro da decisão
- **Período da conversa:** 09:19–09:24
- **Responsável:** Sofia (Engenheira de Segurança)
- **Participantes:** Bruno (Engenheiro Pleno), Diego (Engenheiro Sênior) e Larissa (Tech Lead); Sofia conduziu e confirmou a decisão.

### Contexto
Os eventos de pedidos serão enviados para endpoints externos à plataforma. É necessário garantir que os clientes possam validar a autenticidade da origem e a integridade do payload recebido.

Também é necessário reduzir o impacto de eventual comprometimento de uma secret.
Decisão
Adotar HMAC-SHA256 para assinatura do payload.

Cada endpoint webhook deverá possuir uma secret individual, com suporte à rotação.

A assinatura será enviada no header X-Signature.

A rotação de secrets deverá manter a secret anterior válida durante um período de coexistência de 24 horas, permitindo a atualização dos sistemas dos clientes.

URLs cadastradas deverão obrigatoriamente utilizar HTTPS.

O endpoint de cadastro deverá validar a URL e rejeitar endereços HTTP.

O tamanho máximo do payload será de 64 KB, com rejeição de payloads que excedam o limite.
Consequências
- Integridade e autenticidade dos payloads.
- Isolamento de secrets por endpoint.
- Redução do impacto de vazamento de uma secret.
- Necessidade de armazenamento e gestão segura das secrets.
- Implementação de processo de rotação.
- Necessidade de validações de segurança no cadastro de endpoints.
Alternativas consideradas
Alternativa	Motivo da rejeição
Secret global	Comprometimento afetaria todos os clientes
HTTP sem assinatura	Não garante validação da origem e integridade
HTTPS sem HMAC	TLS não substitui a validação de autenticidade do evento pelo cliente
