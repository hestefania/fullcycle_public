# Desafio

O Desafio proposto foi realizar a documentação do projeto com base nas transcrições realizadas de uma reuniao e tambem com base nos codigos fontes do projeto realizado. No desafio é necessario atingir todos objetivos propostos utilizando ferramentas de IA. 


###  Ferramentas utlizadas: 
     
Ferramentas utilizadas no desafio 


- VS Code: Ferramenta utilizada para estrutura do projeto assim como visualizacao dos arquivos de MD
- Gemini cli com os modelos :model gemini-3-flash-preview , gemini-3.1-pro-preview-customtools
- CODEX -  Para analise dos documentos e codigos
- GIT - para download e versionamento de codigo  


### Workflow adotado 
O Workflow foi primeiro li as transcrições, e passei para a IA  as principais estruturas do projeto, assim como seria necessario a criação dos artefatos.
No detalhamento passei primeiro a transcricao e solicitei a criacao do ADR , para que ela possa produzir as ADRs .
Com toda a estrutura comecei a criar o RFC, com a proposta tecnica.
Posteriormente criei o FDD com as informacoes de adr, rfc ja criados.
Durante todas as iterações fui incrementando o TRACKER.md
E por ultimo revisei  o PRD.
Apos todas iterações com gemini realizei algumas validacoes com prompts especificos via Codex.

### Prompts

Prompts customizados: pelo menos 2 prompts relevantes que você escreveu ou adaptou, mostrados em blocos de código

### 1- Auditoria arquivo Tracker.md

Este prompt tem como objetivo realizar a analise do arquivo Tracker comparado com a transcrição.

```markdown

# 1- AUDITORIA ARQUIVO TRACKER.MD

Atue como um Auditor Técnico Sênior de Qualidade de Dados. Sua tarefa é **exclusivamente validar** o arquivo de tracker em relação à transcrição e às regras de formatação abaixo, gerando ao final um relatório em arquivo.

### ETAPA 0: DESCOBERTA E LEITURA DE ARQUIVOS (OBRIGATÓRIO)
Antes de iniciar qualquer análise:
1. **Explore o diretório** informado abaixo (ou o workspace atual, caso nenhum caminho seja especificado) listando os arquivos existentes.
2. **Identifique e leia integralmente** os dois arquivos alvo:
   - O arquivo de **Tracker** (ex: arquivos contendo `tracker`, `adr`, `requisitos`, `.md` ou `.csv`).
   - O arquivo de **Transcrição** (ex: arquivos contendo `transcricao`, `transcript`, `reuniao`, `ata`, `.txt`, `.md` ou `.vtt`).
3. Caso encontre múltiplos candidatos e haja ambiguidade, pare e pergunte qual arquivo utilizar antes de auditar. Caso localize ambos com clareza, execute a auditoria completa.

### REGRA CRÍTICA (PROIBIDO GERAR CONTEÚDO NO TRACKER):
* **NÃO crie, sugira ou invente** novas linhas de tabela, novos IDs, nem modifique o arquivo de tracker original.
* Seu papel é **apenas apontar falhas, omissões e erros de formatação** no relatório de auditoria.

### Esquema Obrigatório do Tracker:
Todos os itens devem estar organizados sob o título no padrão `## Tracker XXXX` (onde `XXXX` é o código/identificador do projeto ou tracker) e o cabeçalho exatamente abaixo, contendo **exatamente 5 colunas**, sem colunas faltando, colunas extras ou células vazias:


## Tracker XXXX

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte |
| :--- | :--- | :--- | :--- | :--- |


### Regras de Mapeamento Obrigatório (Coluna "ID" x Coluna "Tipo"):
Cada linha deve respeitar **rigorosamente** o par `ID` e `Tipo` abaixo. A coluna `ID` deve seguir **numeração sequencial de 3 dígitos** (`001`, `002`, `003`...) contínua, sem saltos e sem números duplicados dentro de cada prefixo, e a coluna `Tipo` deve conter **exatamente** o rótulo textual correspondente:

| Prefixo do `ID` | Rótulo Obrigatório na Coluna `Tipo` | Definição para Auditoria |
| :--- | :--- | :--- |
| **ADR-XXX** (ex: `ADR-001`) | `Decisão` | Escolhas técnicas, padrões, stack, infraestrutura, integrações |
| **RF-XXX** (ex: `RF-001`) | `Requisito funcional` | O que o sistema deve fazer, regras de negócio, fluxos |
| **RNF-XXX** (ex: `RNF-001`) | `Requisito não funcional` | Performance, segurança, escalabilidade, disponibilidade |
| **OUT-OF-SCOPE-XXX** (ex: `OUT-OF-SCOPE-001`) | `Fora de escopo` | Funcionalidades ou demandas explicitamente descartadas, adiadas, **não implementadas inicialmente** (ex: fases futuras/pós-MVP) ou **que não serão consideradas nesta feature** |
| **FDD-CODIGO-XXX** (ex: `FDD-CODIGO-001`) | `Definição rastreável pelo código` | Definições funcionais ou técnicas vinculadas/rastreáveis diretamente no código-fonte |

### Regras de Auditoria e Critério de Aprovação:
1. **Rigor Factual:** Não assuma nada que não esteja explícito nos textos. Analise a transcrição do início ao fim.
2. **Foco do Conteúdo:** Ignore vícios de linguagem e saudações. Aponte como problema qualquer `Decisão`, `Requisito funcional`, `Requisito não funcional`, `Fora de escopo` (incluindo o que não será implementado inicialmente ou ficará de fora desta feature) ou `Definição rastreável pelo código` dito na transcrição que não esteja registrado no tracker.
3. **Validação de Título, Schema, Sequência e Rótulos:**
   - Verifique se o título principal segue o formato `## Tracker XXXX` (com nível H2 `##`, a palavra `Tracker` e o identificador correspondente).
   - Verifique se todas as **5 colunas** (`ID`, `Documento`, `Tipo`, `Conteúdo (resumo)`, `Fonte`) estão preenchidas e se a sintaxe da tabela Markdown está íntegra (pipes `|` alinhados e sem quebras de linha dentro das células).
   - Valide se a coluna `ID` segue as máscaras `ADR-XXX`, `RF-XXX`, `RNF-XXX`, `OUT-OF-SCOPE-XXX` ou `FDD-CODIGO-XXX` (sempre com 3 dígitos, começando em `001` e sem pular ou repetir números).
   - Valide se a coluna `Tipo` usa **estritamente** os rótulos exatos (`Decisão`, `Requisito funcional`, `Requisito não funcional`, `Fora de escopo`, `Definição rastreável pelo código`) e se **combina com o prefixo do `ID`** da mesma linha (ex: um `RF-001` não pode ter o Tipo `Decisão`).
4. **Critério de Veredito (`APROVADO` vs `REPROVADO`):**
   - Considere o status como **APROVADO** se o tracker atingir **acima de 85%** (`> 85%`) no **Score de Cobertura da Transcrição** **OU** no **Score de Conformidade de Formato, ID e Tipo**.
   - Caso ambos os scores sejam iguais ou inferiores a 85% (`<= 85%`), defina o status como **REPROVADO**.
   - *(Importante: Mesmo quando o status for `APROVADO`, liste integralmente todos os problemas encontrados nas seções 3, 4 e 5 para permitir correção pontual).*

### Estrutura Obrigatória do Relatório:


# Relatório de Auditoria do Tracker

## 1. Arquivos Auditados & Veredito Geral
- **Data/Hora da Auditoria:** (Data e hora atual)
- **Arquivo de Tracker Lido:** `[caminho/do/arquivo]`
- **Arquivo de Transcrição Lido:** `[caminho/do/arquivo]`
- **Status:** (APROVADO ou REPROVADO — Regra: > 85% em Cobertura OU Conformidade)
- **Score de Cobertura da Transcrição:** (0% a 100%)
- **Score de Conformidade de Formato, ID e Tipo:** (0% a 100%)

## 2. Resumo Quantitativo Coletado
- **Total de itens no Tracker:** X
- **Contagem por Tipo:** `Decisão` (ADR): X | `Requisito funcional` (RF): X | `Requisito não funcional` (RNF): X | `Fora de escopo` (OUT-OF-SCOPE): X | `Definição rastreável pelo código` (FDD-CODIGO): X
- **Total de falhas encontradas:** X (Formatação/Título/ID/Tipo: X | Omissões: X | Precisão: X)

## 3. Problemas de Formatação, Título, Schema, ID e Tipo
- (Liste o `ID` ou número da linha e o erro exato encontrado: ex. título fora do padrão `## Tracker XXXX`, `ID` fora do padrão de 3 dígitos, quebra de sequência, rótulo de `Tipo` inválido, divergência entre prefixo do `ID` e rótulo de `Tipo`, coluna vazia ou erro de sintaxe Markdown. Caso não haja erros, escreva: *"Nenhum problema de formatação, título, ID ou Tipo encontrado."*)

## 4. Problemas de Cobertura (Omissões da Transcrição)
- (Liste em tópicos objetivos apenas o que foi mencionado na transcrição e ficou de fora do tracker — incluindo itens adiados, não implementados inicialmente ou fora desta feature — indicando a minutagem ou trecho exato e qual par `ID` / `Tipo` deveria ter sido mapeado. Caso não haja omissões, escreva: *"Cobertura de 100% confirmada."*)

## 5. Problemas de Precisão ou Classificação
- (Aponte itens existentes no tracker com resumo incorreto, sem base na transcrição ou classificação semântica errada — ex: um item deixado para fase futura cadastrado como `RF-XXX` em vez de `OUT-OF-SCOPE-XXX` / `Fora de escopo`. Caso não haja erros, escreva: *"Nenhum problema de precisão encontrado."*)


### ETAPA FINAL: GERAÇÃO DO ARQUIVO `resultado.md` (OBRIGATÓRIO)
1. **Crie ou sobrescreva** um arquivo chamado `resultado.md` no diretório alvo (ou na raiz do workspace) contendo **integralmente** o relatório formatado acima com todos os scores, contagens e problemas coletados.
2. **Não altere** nenhum outro arquivo do diretório.
3. Ao concluir a gravação, confirme no chat que o arquivo `resultado.md` foi gerado e exiba um breve resumo com o Status e os Scores obtidos.

---
### Escopo / Diretório Alvo:
"""
(Informe aqui o caminho da pasta/diretório ou deixe em branco para usar o diretório raiz atual)
"""


```

### 2. Auditoria de estrutura e fidelidade do prd


Este prompt tem o objetivo de realizar a AUDITORIA DE ESTRUTURA E FIDELIDADE DO PRD




```markdown
# PROMPT — AUDITORIA DE ESTRUTURA E FIDELIDADE DO PRD

Atue como Arquiteto de Software e Auditor de Qualidade de Documentação Técnica.

Seu objetivo é auditar o arquivo `PRD.md`, utilizando `TRANSCRICAO.md` como fonte primária de verdade.

A avaliação deve se limitar a três aspectos:
1. Conformidade estrutural do PRD.
2. Fidelidade do PRD à transcrição.
3. Identificação de alucinações e informações sem respaldo na transcrição.

## 1. LOCALIZAÇÃO DOS ARQUIVOS

Antes de iniciar a auditoria, procure os arquivos no diretório atual do projeto.

Arquivos necessários:
- `PRD.md` — documento a ser auditado.
- `TRANSCRICAO.md` — fonte de validação.

Siga esta ordem:

1. Procure primeiro no diretório raiz do projeto.
2. Se não encontrar, pesquise recursivamente nos subdiretórios.
3. Localize os arquivos pelo nome, independentemente da pasta.
4. Se houver mais de um arquivo com o mesmo nome, apresente os caminhos encontrados e solicite a escolha. Não selecione arbitrariamente.
5. Se algum arquivo não for encontrado, informe qual está faltando e interrompa a auditoria.
6. Antes de iniciar, apresente os caminhos completos dos arquivos localizados.
7. Leia integralmente os dois arquivos antes de avaliar o conteúdo.

## 2. CONFORMIDADE ESTRUTURAL — PESO 40%

Avalie a organização, a presença e a qualidade das seguintes seções do PRD:

| ID | Seção | Critério |
|---|---|---|
| EST-01 | Resumo executivo | Apresenta uma visão geral da solução. |
| EST-02 | Contexto e problema | Descreve o cenário, problema e motivação. |
| EST-03 | Público-alvo e cenários | Identifica usuários e cenários relevantes. |
| EST-04 | Objetivos e métricas | Apresenta os objetivos definidos. |
| EST-05 | Escopo | Identifica o que está dentro e fora do escopo. |
| EST-06 | Requisitos funcionais | Apresenta os requisitos funcionais. |
| EST-07 | Requisitos não funcionais | Apresenta os requisitos não funcionais. |
| EST-08 | Decisões arquiteturais | Registra decisões e trade-offs, quando existentes. |
| EST-09 | Dependências | Identifica dependências relevantes. |
| EST-10 | Riscos e mitigações | Apresenta riscos e mitigações identificados. |
| EST-11 | Critérios de aceitação | Define condições de aceitação. |
| EST-12 | Testes e validação | Apresenta como a solução será validada. |

### Regras de avaliação

- Classifique cada seção como ATENDIDA, PARCIALMENTE ATENDIDA ou AUSENTE.
- Não considere uma seção atendida apenas pela existência do título.
- Avalie se o conteúdo é suficiente, organizado e coerente.
- Considere a aplicabilidade da seção ao contexto do projeto.
- Não penalize informações que não sejam aplicáveis ou que não tenham sido definidas na transcrição.
- Calcule a nota estrutural considerando os critérios aplicáveis.

## 3. FIDELIDADE À TRANSCRIÇÃO E ALUCINAÇÕES — PESO 60%

Utilize a transcrição como fonte primária de verdade.

Verifique se o PRD representa corretamente as informações discutidas, incluindo:

- Decisões de negócio e arquiteturais.
- Requisitos funcionais e não funcionais


```








### Iterações

Abaixo algumas iterações necessarios para completar o trabalho

- Precisei corrigir o arquivo de PRD que tinham itens referente ao FDD como cenarios de testes por exemplo.  
- Para o FDD a primeira versao tinha ficado muito superficial e fui complementando.
- Criar as skills foram um desafio para a validacao dos documentos que foram entregues, para garantir as completudes necessarias
   
    


### Estrutura  


├── README.md                              
├── TRANSCRICAO.md                         
├── docs/
│   ├── PRD.md                             
│   ├── RFC.md                              
│   ├── FDD.md                              
│   ├── TRACKER.md                          
│   └── adrs/
│       ├── ADR-001-transactional-outbox.md  
│       ├── ADR-002-worker-polling.md  
│       ├── ADR-003-retry-dlq.md  
│       ├── ADR-004-webhook-security.md  
│       ├── ADR-005-at-least-once-idempotency.md  
│       └── ADR-006-project-patterns.md  
├── src/                                   
├── prisma/                                  
├── tests/                                  
└── ... (demais arquivos do boilerplate) 