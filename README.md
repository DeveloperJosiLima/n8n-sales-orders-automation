# Automated Sales Orders Pipeline (n8n)

[English](#english) | [Português](#português)

![Workflow Architecture](workflow-preview.png.jpg)

---

## English

### Business Problem
Sales and operations teams waste hours every week manually downloading order reports, separating pending orders for follow-up, calculating closed revenue, and updating team chats. This workflow automates the entire weekly routine.

### How It Works
1. **Triggers (`Schedule Trigger` / `Manual Trigger`):** Runs automatically every Monday at 9:00 AM, keeping a manual trigger for testing.
2. **API Data Ingestion (`HTTP Request`):** Fetches order records via a `GET` request authenticated with custom headers (`X-API-KEY`).
3. **Conditional Routing (`If` Node):** Splits orders by `orderStatus` into `processing` (active) and `booked` (closed).
4. **Data Optimization (`Edit Fields / Set`):** Keeps only `orderID` and `employeeName` to reduce payload size.
5. **Database Sync (`Data Table - Upsert`):** Saves clean pending orders into the `processingOrders` table.
6. **Revenue Aggregation (`Code - JavaScript`):** Calculates total closed orders (`totalBooked`) and total revenue (`bookedSum`).
7. **Team Notification (`Discord`):** Sends an automated weekly summary to the team's Discord channel via Webhook.

### Tech Stack
- **Automation:** n8n
- **APIs:** REST (`GET`), Custom Headers, Webhooks
- **Data & Code:** Conditional Logic (`If/Else`), JavaScript (`ES6`), Data Tables

---

## Português

### Problema de Negócio
Equipes comerciais perdem horas toda semana baixando relatórios manualmente, separando pedidos pendentes, somando o faturamento fechado e avisando os times no chat. Este fluxo automatiza toda essa rotina semanal.

### Como Funciona
1. **Gatilhos (`Schedule Trigger` / `Manual Trigger`):** Roda sozinho toda segunda-feira às 09h00, mantendo um gatilho manual para testes.
2. **Coleta via API (`HTTP Request`):** Busca os pedidos usando uma requisição `GET` autenticada com cabeçalhos (`X-API-KEY`).
3. **Roteamento (`If` Node):** Separa os pedidos por `orderStatus` entre `processing` (pendentes) e `booked` (fechados).
4. **Limpeza de Dados (`Edit Fields / Set`):** Mantém apenas `orderID` e `employeeName` para economizar processamento.
5. **Tabela (`Data Table - Upsert`):** Salva os pedidos pendentes limpos na tabela `processingOrders`.
6. **Cálculo (`Code - JavaScript`):** Calcula o total de pedidos fechados (`totalBooked`) e o faturamento (`bookedSum`).
7. **Notificação (`Discord`):** Envia o resumo automático no canal da equipe via Webhook.

### Tecnologias
- **Automação:** n8n
- **APIs:** REST (`GET`), Custom Headers, Webhooks
- **Dados e Código:** Lógica Condicional (`If/Else`), JavaScript (`ES6`), Data Tables
