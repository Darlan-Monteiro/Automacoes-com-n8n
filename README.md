# Automações com n8n

Coleção dos meus projetos de automação e agentes de IA construídos no [n8n](https://n8n.io). Cada projeto tem o **workflow (JSON)** para importar, a **documentação técnica em PDF** e o print do fluxo.

![n8n](https://img.shields.io/badge/n8n-automação-EA4B71?logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-IA-4285F4?logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-dados-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-e--mail-EA4335?logo=gmail&logoColor=white)
![Trello](https://img.shields.io/badge/Trello-gestão%20de%20tickets-0052CC?logo=trello&logoColor=white)

## Projetos

| # | Projeto | O que faz | Tecnologias | Arquivos |
|---|---------|-----------|-------------|----------|
| 1 | [Análise de Estoque Crítico](#1-análise-de-estoque-crítico) | Avisa por e-mail, todo dia às 09h, quando itens ficam abaixo do estoque mínimo | Schedule, Google Sheets, Gmail | [PDF](projetos/01-estoque-critico/documentacao.pdf) · [JSON](projetos/01-estoque-critico/workflow.json) |
| 2 | [Agente de IA Comercial](#2-agente-de-ia-comercial) | Responde leads por e-mail com agente de IA e memória de conversa | Gmail, Gemini | [PDF](projetos/02-agente-ia-comercial/documentacao.pdf) · [JSON](projetos/02-agente-ia-comercial/workflow.json) |
| 3 | [Agente Comercial Imobiliária](#3-agente-comercial-imobiliária) | Recomenda imóveis de uma planilha e registra leads em um CRM | Gmail, Gemini, Google Sheets | [PDF](projetos/03-agente-imobiliaria/documentacao.pdf) · [JSON](projetos/03-agente-imobiliaria/workflow.json) |
| 4 | [Feedback para Consultoria de Marketing](#4-feedback-para-consultoria-de-marketing) | Analisa avaliações diárias e envia feedback gerado por IA aos consultores | Schedule, Sheets, Gemini, Gmail | [PDF](projetos/04-feedback-consultoria/documentacao.pdf) · [JSON](projetos/04-feedback-consultoria/workflow.json) |
| 5 | [Triagem de Tickets com IA e Aprovação Humana](#5-triagem-de-tickets-com-ia-e-aprovação-humana) | Classifica tickets de suporte com IA, cria cartões no Trello e exige aprovação humana antes de responder | Form, Guardrails, Gemini, Sheets, Trello, Gmail | [PDF](projetos/05-triagem-tickets-ia/documentacao.pdf) · [JSON](projetos/05-triagem-tickets-ia/workflow.json) |

---

## 1. Análise de Estoque Crítico

![Workflow de estoque](images/estoque.png)

Todo dia às 09:00 o fluxo lê a planilha de estoque, filtra os itens com `ESTOQUE_ATUAL < ESTOQUE_MINIMO`, gera um arquivo Excel com esses itens e envia por e-mail para agilizar a reposição. Se nenhum item estiver crítico, nenhum e-mail é enviado.

**Fluxo:** Schedule Trigger → Google Sheets → Filter → Convert to File (.xlsx) → Gmail

**Planilha esperada:** colunas `ESTOQUE_ATUAL` e `ESTOQUE_MINIMO` com valores numéricos.

📄 [Documentação (PDF)](projetos/01-estoque-critico/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/01-estoque-critico/workflow.json)

## 2. Agente de IA Comercial

![Workflow do agente comercial](images/comercial.png)

Agente que atua como consultor comercial de uma escola de tecnologia e responde e-mails de interessados. Mensagens do domínio interno são ignoradas. O agente usa Google Gemini, memória por conversa (janela de 20 mensagens) e um prompt com produto, preço, garantia, objeções e regras de resposta. A resposta é enviada em HTML na mesma conversa.

**Fluxo:** Gmail Trigger → If (filtro de remetente) → AI Agent (Gemini + Simple Memory) → Gmail Reply

📄 [Documentação (PDF)](projetos/02-agente-ia-comercial/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/02-agente-ia-comercial/workflow.json)

## 3. Agente Comercial Imobiliária

![Workflow da imobiliária](images/imobiliaria.png)

Assistente virtual de uma imobiliária fictícia que responde clientes por e-mail. O agente tem duas ferramentas: `buscar_imoveis`, que consulta a planilha de imóveis, e `registrar_lead`, que grava ou atualiza o lead no CRM usando o e-mail como chave, sem duplicar contatos.

**Fluxo:** Gmail Trigger → AI Agent (Gemini + Memory + 2 ferramentas Google Sheets) → Gmail Reply

**Planilhas esperadas:**
- Imóveis: planilha com os imóveis disponíveis (a busca é feita pelo agente).
- CRM: colunas `Data`, `Nome`, `E-mail`, `Telefone`, `Interesse (Compra/Aluguel)`, `Região de Preferência`, `Quartos`, `Orçamento Máximo (R$)`, `Imóvel de Interesse (ID)`, `Resumo da Conversa`, `Status`, `Próximo Passo`.

📄 [Documentação (PDF)](projetos/03-agente-imobiliaria/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/03-agente-imobiliaria/workflow.json)

## 4. Feedback para Consultoria de Marketing

![Workflow de feedback](images/feedback.png)

Todo dia às 21:00 o fluxo percorre cada consultor cadastrado, busca as avaliações do dia, calcula a média de satisfação e reúne as sugestões dos clientes. Se a média for menor que 7 (e houver avaliações), um agente de IA escreve um feedback construtivo com 3 ações práticas, e o consultor recebe o texto por e-mail junto com um Excel com as avaliações.

**Fluxo:** Schedule → Sheets (consultores) → Loop → Sheets (respostas) → Edit Fields → Summarize → If → AI Agent (Gemini) → Sheets → Convert to File → Gmail

**Planilha esperada:** aba `Consultores` (colunas `Nome` e `Email`) e aba de respostas do Google Forms com data no formato `dd/MM/yyyy`.

📄 [Documentação (PDF)](projetos/04-feedback-consultoria/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/04-feedback-consultoria/workflow.json)

## 5. Triagem de Tickets com IA e Aprovação Humana

![Workflow de triagem de tickets](images/tickets.png)

Sistema de triagem de suporte para uma SaaS fictícia (SaaSPro), criado a partir de um cenário em que os tickets chegam por formulário e são classificados manualmente, o que causa demora, erros de direcionamento, sobrecarga da equipe e prioridades invertidas.

O cliente abre o ticket em um formulário. Guardrails de IA bloqueiam tentativas de manipulação e assuntos fora do suporte. Um agente com Google Gemini classifica categoria, prioridade e equipe, consulta o plano do cliente na base e escreve uma proposta de solução (clientes Enterprise e Corporate sobem um nível de prioridade). O ticket vira um cartão no Trello e um e-mail de aprovação (Aprovar/Rejeitar) é enviado ao revisor. Só depois da decisão humana a resposta é enviada ao cliente e o cartão é movido de lista.

**Fluxo:** Form Trigger → Guardrails → AI Agent (Gemini + Google Sheets + Structured Output) → Trello (criar cartão) → Gmail (aprovação) → If → Gmail (resposta) → Trello (mover cartão)

![Quadro no Trello](images/trello.png)

**Entradas esperadas:**
- Planilha de clientes com a coluna `email` e a informação do plano do cliente.
- Quadro no Trello com as listas Novo, Resolvido pela IA, Em Análise Manual e Resolvido, e etiquetas de prioridade. Os IDs de listas e etiquetas do JSON são do meu quadro e precisam ser trocados pelos do seu.

📄 [Documentação (PDF)](projetos/05-triagem-tickets-ia/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/05-triagem-tickets-ia/workflow.json)

---

## Como importar um workflow

1. No n8n, crie um novo workflow.
2. Abra o menu `...` e escolha **Import from file**, selecionando o `workflow.json` do projeto.
3. Reconecte as credenciais (Gmail, Google Sheets, Google Gemini e Trello). Elas foram removidas dos JSONs por segurança.
4. Aponte os nós do Google Sheets para as suas próprias planilhas e ajuste e-mails e modelos de IA, se necessário.
5. Teste com **Execute workflow** antes de ativar.

> Os JSONs foram publicados sem credenciais e sem o ID da instância. Os e-mails de destino dos projetos 1 e 5 foram trocados por um exemplo: edite antes de usar.

## Estrutura do repositório

```
.
├── README.md
├── images/                      # prints dos workflows
└── projetos/
    ├── 01-estoque-critico/
    │   ├── workflow.json
    │   └── documentacao.pdf
    ├── 02-agente-ia-comercial/
    ├── 03-agente-imobiliaria/
    ├── 04-feedback-consultoria/
    └── 05-triagem-tickets-ia/
```

## Adicionando um novo projeto

1. Crie a pasta `projetos/NN-nome-do-projeto/` com `workflow.json` e `documentacao.pdf`.
2. Salve o print do fluxo em `images/`.
3. Adicione uma linha na tabela de **Projetos** e uma nova seção seguindo o modelo abaixo.

```markdown
## N. Nome do projeto

![Workflow](images/nome.png)

Descrição curta do que o projeto faz.

**Fluxo:** Nó 1 → Nó 2 → Nó 3

**Planilha/entradas esperadas:** ...

📄 [Documentação (PDF)](projetos/NN-nome/documentacao.pdf) · 📦 [Workflow (JSON)](projetos/NN-nome/workflow.json)
```

## Autor

**Darlan Monteiro** · [GitHub](https://github.com/Darlan-Monteiro)
