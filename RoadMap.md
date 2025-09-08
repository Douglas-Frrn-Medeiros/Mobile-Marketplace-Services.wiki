# Marketplace de Serviços — Roadmap

**Total do projeto:** 356 SP

---

## Sprints (resumo)

### Sprint 1 — Objetivo

**Cadastro/login completo (incl. recuperação de senha) e possibilidade de publicar serviços.** Prestadores podem buscar e aceitar serviços e ter acesso às informações de contato do cliente.

**Total Sprint 1:** **115 SP**

#### Tasks (Epic / User Story)

* **US-001 — Cadastro (Frontend)** — Tela de Cadastro / Validação de campos. **8 SP**

* **US-001 — Auth (Backend)** — Endpoint signup + hashing + JWT. **8 SP**

* **Modelagem DB inicial** — users, roles, services, proposals, images. **8 SP**

* **US-002 — Tela de Login (Frontend)** — Login para 3 papéis (cliente, imobiliária, prestador). **8 SP**

* **US-002 — Auth (Backend)** — Endpoint de login / JWT (reuso). **8 SP**

* **US-003 — Recuperação de senha (Frontend)** — Form de solicitação de reset. **3 SP**

* **US-003 — Recuperação de senha (Backend)** — Endpoint de reset (token temporário / email flow mockável). **5 SP**

* **US-004 — Busca categorizada (Frontend)** — Lista / filtros básicos por categoria/região. **6 SP**

* **US-004 — CRUD/Endpoints (Backend)** — Listagem com filtros por categoria. **8 SP**

* **US-005 — Gerenciar Serviços (Frontend)** — Form para prestador adicionar/editar serviços. **8 SP**

* **US-005 — CRUD Serviços (Backend)** — Endpoints criação/edição/remoção (prestador→serviços). **16 SP**

* **US-005 — DB (reuso)** — suporte a relacionamentos prestador→serviços. **8 SP**

* **US-012 — Tela de histórico (Frontend)** — Visualizar pagamentos/contratações (simples). **5 SP**

* **US-012 — Endpoints de histórico (Backend)** — Retornar histórico por usuário. **6 SP**

* **Infra / DevOps básicos**

  * **Docker básico + docker-compose** — Backend + MySQL (dev). **5 SP**
  * **GitHub Actions: pipeline básico** — lint, build, testes de sistema skeleton. **5 SP**

> **Observação:** essa sprint cobre todo o fluxo de cadastro/login, publicação/listagem de serviços e histórico mínimo — o suficiente para um MVP funcional de publicação e contato fora da plataforma (dados exibidos para o prestador).

---

### Sprint 2 — Objetivo

**Chat interno, métodos de pagamento implementados e notificações personalizáveis.**

**Total Sprint 2:** **122 SP**

#### Tasks (Epic / User Story)

* **US-009 — UI Chat (Frontend)** — Lista de conversas e tela de chat (mensagens). **10 SP**

* **US-009 — Backend de Chat (WebSocket / Socket.io minimal)** — Mensagens em tempo real + persistência. **14 SP**

* **US-009 — API de Mensagens** — Armazenamento, listagem, paginação. **8 SP**

* **US-011 — Fluxo de contratação (Frontend)** — Escolher proposta / checkout simplificado. **8 SP**

* **US-011 — Tela de histórico de transações (Frontend)** — Visualizar pagamentos. **5 SP**

* **US-011 — Integração de pagamento (Backend, sandbox)** — Stripe/PayPal mock, intents/charges. **14 SP**

* **US-011 — Endpoints de transação / webhooks (Backend)** — Receber webhooks e atualizar status. **8 SP**

* **US-011 — Workflow de contratação** — Engine leve de estados (criar contrato, mudar status). **8 SP**

* **Notificações (Push)**

  * **US-006 — Integração UI: notificações push (Frontend)** — permissões e UI. **6 SP**
  * **US-006 — Serviço de Push (Backend — FCM)** — endpoints registro/envio (propostas). **10 SP**
  * **US-007 — Notificações para aceite (Frontend)** — receber e mostrar. **6 SP**
  * **US-007 — Notificações (Backend)** — disparos quando proposta aceita. **10 SP**
  * **US-008 — Preferências de Notificação (Frontend)** — UI on/off por tipo. **3 SP**
  * **US-008 — Persistência de preferências (Backend)** — salvar preferências do usuário. **6 SP**

* **Infra / CI**

  * **Aprimorar GitHub Actions** — incluir testes de sistema para chat/pagamento (skeleton). **6 SP**

> **Observação:** pagamento e notificações são integrados nesta sprint para permitir fluxo completo: proposta → notificação → negociação → pagamento (sandbox), além do chat em tempo real para negociação.

---

### Sprint 3 — Objetivo

**Customização do app e notificações, painel de controle e geolocalização implementada.**

**Total Sprint 3:** **119 SP**

#### Tasks (Epic / User Story)

* **US-010 — Envio/visualização de imagens no chat (Frontend)** — anexar/mostrar imagens. **6 SP**

* **US-010 — Armazenamento de attachments (Backend)** — endpoint/serviço para imagens. **6 SP**

* **US-010 — Upload geral (reuso)** — endpoint de upload. **5 SP**

* **US-013 — Painel de Controle (Frontend)** — Dashboards (cliente, prestador, imobiliária). **12 SP**

* **US-013 — Favoritos / Lista salva (Frontend)** — UI salvar prestadores/solicitações. **4 SP**

* **US-013 — Endpoints para Dashboards / relatórios (Backend)** — KPIs e dados. **10 SP**

* **US-013 — Serviço de favoritos / preferências (Backend)** — persistência. **6 SP**

* **Geolocalização**

  * **US-014 — Map View / Busca por proximidade (Frontend)** — mapa + lista próximos. **10 SP**
  * **US-014 — API de Geolocalização / query por proximidade (Backend)** — armazenar coords e busca por raio. **12 SP**
  * **US-015 — Map View (reuso para imobiliárias, Frontend)** — filtro por imobiliárias. **10 SP**
  * **US-015 — Backend (reuso)** — suportar buscas por prestadores e imobiliárias. **12 SP**

* **Infra / Hardening & Offline**

  * **Melhorias Docker + preparação para deploy (envs/secrets/docs)** — hardening e docs. **6 SP**
  * **Modo offline limitado (cache local de histórico)** — cache local para leitura offline (chat/histórico). **6 SP**
  * **Sincronização offline / endpoints de bulk-sync** — endpoints para sync após offline. **6 SP**

> **Observação:** sprint focada em experiência do usuário (customização/UX), ferramentas administrativas e features de localização — além de melhorias de deploy e suporte offline para tornar o app mais robusto.

---

## Epics (lista)

* Sistema de autenticação e recuperação de senha
* Categorização de serviços
* Notificações push
* Chat interno
* Aplicação segura de métodos de pagamento
* Painel de controle
* Utilização de geolocalização no aplicativo

