# exercicio-github-projects
# 🧩 Planejamento do Sistema de Login

Este repositório foi criado para a realização do **trabalho prático sobre GitHub Projects**, conforme o roteiro fornecido pela disciplina.  
O objetivo é demonstrar o uso de **Issues, Projects, Automations e Fields personalizados** no gerenciamento de tarefas de um pequeno sistema.

---

## 🎯 Objetivo do Projeto

Aplicar conceitos de **gestão ágil** utilizando o **GitHub Projects (nova versão)**, configurando:
- Criação e vinculação de *issues*;
- Organização de tarefas no *board*;
- Automação de movimentações entre colunas;
- Criação de *fields* personalizados (Prioridade, Sprint, Estimativa);
- Geração de visualizações em *Table View* e *Board View*.

---

## 🧱 Estrutura do Projeto

| Coluna | Descrição |
|--------|------------|
| **To Do** | Tarefas planejadas e ainda não iniciadas |
| **In Progress** | Tarefas em andamento |
| **Done** | Tarefas concluídas |

---

## 🧩 Campos Personalizados

Os seguintes *fields* foram criados para auxiliar no planejamento:

| Campo | Tipo | Valores/Descrição |
|--------|------|-------------------|
| **Prioridade** | Single Select | Alta / Média / Baixa |
| **Sprint** | Iteration | Sprint 1 e Sprint 2 (duas semanas cada) |
| **Estimativa (h)** | Number | Tempo estimado de execução em horas |

---

## ⚙️ Automação Configurada

Foram criadas regras automáticas para facilitar o fluxo das tarefas:

| Evento | Ação |
|--------|------|
| Issue criada | Move para **To Do** |
| Issue atribuída | Move para **In Progress** |
| Issue fechada | Move para **Done** |

Essas automações garantem que as tarefas se movam automaticamente entre colunas de acordo com seu status.

---

## 🗂️ Issues Criadas

As issues representam as tarefas do projeto **“Sistema de Login”**:

1. **#1 - Definir requisitos do sistema de login**  
2. **#2 - Implementar tela de login**  
3. **#3 - Criar API de autenticação**  
4. **#4 - Testar login e logout**  
5. **#5 - Documentar endpoints da API**

Cada issue foi adicionada ao projeto e associada aos *fields* de prioridade, sprint e estimativa.

---

## 🧾 Evidências (Prints / Views)

As visualizações criadas foram:

- **Board View:** mostra o fluxo *To Do → In Progress → Done*  
- **Table View:** exibe campos personalizados e progresso das tarefas  

📸 Exemplos de telas:

- Planejamento das tarefas (Board View)  
- Tabela com campos personalizados (Table View)  
- Tela de automações configuradas (Workflows)
          close-issue-message: "Issue fechada automaticamente por inatividade."

