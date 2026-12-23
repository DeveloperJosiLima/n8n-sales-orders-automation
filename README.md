Automated Sales Orders Pipeline (n8n)

English | Português

English


Business Problem

Sales and operations teams often waste hours every week manually downloading order reports, separating pending orders for follow-up, calculating closed revenue, and updating team chats. This workflow automates the entire weekly routine end-to-end.

How It Works (Architecture)

1. Scheduled & Manual Triggers (Schedule Trigger / Manual Trigger): Runs automatically every Monday at 9:00 AM, while keeping a manual trigger for on-demand testing.
2. API Data Ingestion (HTTP Request): Fetches order records via a GET request authenticated with custom headers (X-API-KEY).
3. Conditional Routing (If Node): Splits incoming orders into two distinct branches based on orderStatus:
	• True Branch (processing): Active orders requiring sales follow-up.
	• False Branch (booked): Completed orders for revenue reporting.
4. Data Optimization (Edit Fields / Set): Strips unnecessary columns before storage, keeping only orderID and employeeName to reduce payload size and database overhead.
5. Database Sync (Data Table - Upsert): Inserts/updates clean pending order records into an internal processingOrders table for manager review.
6. Revenue Aggregation (Code - JavaScript): Loops through all booked orders to calculate total order count (totalBooked) and total revenue (bookedSum).
7. Team Notification (Discord): Sends an automated summary message to the team's Discord channel via Webhook.

Tech Stack & Skills Demonstrated

• Workflow Automation: n8n
• API Integration: REST APIs (GET), Custom Headers, Webhooks
• Data Transformation: Conditional Logic (If/Else), Payload Optimization, JavaScript (ES6)
• Storage & Messaging: n8n Data Tables, Discord Integration

Português


Problema de Negócio Resolvido

Equipes comerciais e de operações costumam perder horas toda semana baixando relatórios manualmente, separando pedidos pendentes para cobrança, somando o faturamento fechado e avisando os times no chat. Este fluxo automatiza 100% dessa rotina semanal sem intervenção humana.

Como o Fluxo Funciona (Arquitetura)

1. Gatilhos Agendado e Manual (Schedule Trigger / Manual Trigger): Dispara automaticamente toda segunda-feira às 09h00, mantendo um gatilho manual para testes sob demanda.
2. Coleta de Dados via API (HTTP Request): Busca os registros de pedidos usando uma requisição GET autenticada via cabeçalhos (X-API-KEY).
3. Roteamento Condicional (If Node): Separa os pedidos em dois caminhos distintos com base no campo orderStatus:
	• Caminho Verdadeiro (processing): Pedidos em andamento que exigem acompanhamento dos vendedores.
	• Caminho Falso (booked): Pedidos fechados para cálculo de faturamento.
4. Otimização de Dados (Edit Fields / Set): Remove colunas desnecessárias antes da gravação, mantendo apenas orderID e employeeName para economizar armazenamento e processamento.
5. Atualização de Tabela (Data Table - Upsert): Grava os pedidos pendentes limpos na tabela processingOrders para consulta rápida dos gerentes.
6. Cálculo de Faturamento (Code - JavaScript): Percorre os pedidos fechados (booked) para calcular a quantidade total de vendas (totalBooked) e a soma financeira (bookedSum).
7. Notificação da Equipe (Discord): Envia automaticamente o resumo consolidado no canal da equipe via Webhook.

Habilidades Técnicas Aplicadas

• Automação de Fluxos: n8n
• Integração de APIs: Requisições REST (GET), Autenticação por Headers, Webhooks
• Manipulação de Dados: Lógica Condicional (If/Else), Limpeza de Campos, JavaScript (ES6)
• Banco de Dados e Comunicação: n8n Data Tables, Integração com Discord
