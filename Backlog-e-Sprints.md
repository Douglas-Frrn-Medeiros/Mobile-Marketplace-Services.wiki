##  Backlog

## Épicos
1. Sistema de autenticação e recuperação de senha  
2. Categorização de serviços  
3. Notificações push  
4. Chat interno  
5. Aplicação segura de métodos de pagamento  
6. Painel de controle  
7. Utilização de geolocalização no aplicativo


---


## User Stories

> Cada User Story contém: descrição curta, Prioridade e Estimativa (Story Points).

---


### Epic 1 — Sistema de autenticação e recuperação de senha

#### US-001 — Eu, como visitante, desejo acessar a solução me cadastrando na mesma.
**Descrição:** Sistema com interface visual para cadastro na plataforma

* Prioridade: Alta

* Estimativa: 8 SP

#### US-002 — Eu, como visitante, desejo fazer login em uma conta criada, podendo entrar como cliente, imóbiliaria ou prestador de serviços.
**Descrição:** Interface e sistema que permita o login triplo da plataforma de forma segura

* Prioridade: Alta

* Estimativa: 16 SP

#### US-003 — Eu, como qualquer usuário da solução, pretendo poder redefinir minha senha caso eu esqueça-a
**Descrição:** Sistema de redefinição de senha

* Prioridade: Baixa

* Estimativa: 6 SP



### Epic 2 — Categorização de serviços  

#### US-004 — Eu, como cliente ou  imobiliária, desejo poder ter um busca categorizada pelos diversos tipos de serviços
**Descrição:** Categorização de serviços criados na plataforma.

* Prioridade: Alta

* Estimativa: 6 SP


#### US-005 — Eu, como prestador, pretendo poder definir e categorizar meus serviços entre outros da plataforma
**Descrição:** Criação de serviços com categorização, descrição, entre outros campos essenciais.

* Prioridade: Alta

* Estimativa: 16 SP



### Epic 3 — Notificações Push

#### US-006 — Eu, enquanto cliente ou imobiliária, espero receber propostas para meus serviços via notificações no meu celular
**Descrição:** Sistema de notificações ativado por propostas.

* Prioridade: Média

* Estimativa: 8 SP

#### US-007 — Eu, como prestador, quero receber notificações quando uma proposta minha for aceita
**Descrição:** Sistema de notificações dos prestadores.

* Prioridade: Média

* Estimativa: 8 SP

#### US-008 — Eu, enquanto qualquer usuário, quero poder ter algum nivel de controle sobre as notificações
**Descrição:** Sistema de controle individual das notificações

* Prioridade: Baixa

* Estimativa: 14 SP



### Epic 4 — Chat Interno

#### US-009 — Eu, enquanto qualquer usuário, quero poder conversar pela plataforma com um prestador antes de contrata-lo
**Descrição:** Chat interno entre clientes e prestadores 

* Prioridade: Média

* Estimativa: 24 SP

#### US-010 — Eu, enquanto prestador, após a contratação quero poder dar provas visuais do meu desempenho via chat
**Descrição:** Capacidade do chat lidar com envio e recebimento de imagens.

* Prioridade: Baixa

* Estimativa: 12 SP



### Epic 5 — Aplicação segura de métodos de pagamento  

#### US-011 — Eu, enquanto cliente ou imobiliária, quero poder fazer o pagamento do prestador via plataforma, com opções de débito, crédito, etc
**Descrição:** Inserção de APIs de pagamento na solução de forma segura

* Prioridade: Alta

* Estimativa: 28 SP

#### US-012 — Eu, enquanto qualquer usuário, desejo poder ver o histórico das minhas ultimas contratações
**Descrição:** Interface com histórico de contratações

* Prioridade: Média

* Estimativa: 14 SP



### Epic 6 — Painel de controle

#### US-013 — Eu, enquanto qualquer usuário, quero poder gerenciar as informações das minha conta, histórico de serviços, favoritos, etc
**Descrição:** Interface com paineis/ dashboards adminitrativos do próoprio usuário, sendo especifico para cada papel na plataforma

* Prioridade: Alta

* Estimativa: 28 SP



### Epic 7 — Utilização de geolocalização no aplicativo

#### US-014 — Eu, enquanto cliente, desejo poder buscar prestadores mais próximos de mim utilizando geolocalização do meu aparelho celular.

* Prioridade: Média

* Estimativa: 42 SP

#### US-015 — Eu, enquanto cliente, desejo poder buscar imobiliarias que atuem mais próximos de mim utilizando geolocalização do meu aparelho celular.

* Prioridade: Média

* Estimativa: 38 SP


## Tasks

### US-001 — Eu, como visitante, desejo acessar a solução me cadastrando na mesma.

Descrição: Sistema com interface visual para cadastro na plataforma.

**Frontend**

Tela de Cadastro / Validação de campos — UI para criar conta (nome, email, telefone, tipo de usuário), validações e feedback.
* Sprint Points: 8 · Prioridade: Alta

**Backend**

Auth: endpoints de signup / login / JWT — Endpoint de signup com hashing de senha e emissão de token (JWT).
* Sprint Points: 8 · Prioridade: Alta

Modelagem DB inicial (users, roles, services, proposals, images) — schema MySQL/Prisma (inclui tabela users/roles).
* Sprint Points: 8 · Prioridade: Alta

### US-002 — Eu, como visitante, desejo fazer login em uma conta criada (cliente, imobiliária ou prestador).

Descrição: Interface e sistema que permita o login triplo da plataforma de forma segura.

**Frontend**

Tela de Login + Recuperação de senha (UI) — Tela de login para os 3 papéis.
* Sprint Points: 8 · Prioridade: Alta

**Backend**

Auth: endpoints de signup / login / JWT — Endpoint de login (reuso da task de signup).
* Sprint Points: 8 · Prioridade: Alta

### US-003 — Eu, como qualquer usuário, pretendo poder redefinir minha senha caso eu esqueça-a

Descrição: Sistema de redefinição de senha.

**Frontend**

Tela de Recuperação de senha (parte da UI de login) — Form para solicitar reset (email).
* Sprint Points: 3 (parte da task de Login UI) · Prioridade: Baixa/Média

**Backend**

Recuperação de senha (endpoint) — Endpoint para iniciar reset (token temporário) — email flow mockável.
* Sprint Points: 5 · Prioridade: Média

### US-004 — Eu, como cliente ou imobiliária, desejo poder ter uma busca categorizada pelos diversos tipos de serviços

Descrição: Categorização e busca por tipos de serviço.

**Frontend**

Lista de Solicitações / Filtro Básico — Feed/lista para busca por categoria/região simples.
* Sprint Points: 6 · Prioridade: Alta

**Backend**

CRUD de Solicitações (create/list/detail) — Endpoints para listar com filtros por categoria.
* Sprint Points: 8 · Prioridade: Alta

Modelagem DB inicial (categories) — (já incluída na modelagem) garante categorias de serviço.
* Sprint Points: 8 (reuso) · Prioridade: Alta

### US-005 — Eu, como prestador, pretendo poder definir e categorizar meus serviços

Descrição: Interface para prestador cadastrar/gerenciar seus serviços (categoria, descrição, preços).

**Frontend**

Tela de Perfil / Gerenciar Serviços (novo) — UI para prestador adicionar/editar seus serviços e categorias.
* Sprint Points: 8 (adaptação do form de publicação) · Prioridade: Alta

**Backend**

CRUD de Serviços/Perfil do Prestador (novo) — Endpoints para criar/editar/remover serviços oferecidos por prestadores.
* Sprint Points: 16 (conforme US-005) · Prioridade: Alta

Modelagem DB inicial (users, services, categories) — suporte a relacionamentos prestador→serviços.
* Sprint Points: 8 (reuso) · Prioridade: Alta

### US-006 — Eu, enquanto cliente ou imobiliária, espero receber propostas para meus serviços via notificações no meu celular

Descrição: Notificações ativadas por propostas.

**Frontend**

Integração UI: Notificações push (permissões, config) — solicitar permissão e UI para habilitar notificações.
* Sprint Points: 6 · Prioridade: Média

**Backend**

Serviço de Push (FCM) — endpoints de registro + envio — registrar device tokens e enviar notificações (propostas).
* Sprint Points: 10 · Prioridade: Alta

### US-007 — Eu, como prestador, quero receber notificações quando uma proposta minha for aceita

Descrição: Notificações para prestadores sobre status de proposta.

**Frontend**

Integração UI: Notificações push — receber e mostrar notificações de aceite.
* Sprint Points: 6 (reuso) · Prioridade: Média

**Backend**

Serviço de Push (FCM) — disparos quando proposta aceita; endpoints para triggers.
* Sprint Points: 10 (reuso) · Prioridade: Alta

### US-008 — Eu, enquanto qualquer usuário, quero poder ter algum nível de controle sobre as notificações

Descrição: Preferências e controle individual de notificações.

**Frontend**

Tela de Preferências de Notificação — UI on/off por tipo (propostas, mensagens, status).
* Sprint Points: 3 (parte da UI de notificações) · Prioridade: Baixa

**Backend**

Serviço de favoritos / preferências de notificação — persistir preferências do usuário.
* Sprint Points: 6 · Prioridade: Média

### US-009 — Eu, enquanto qualquer usuário, quero poder conversar pela plataforma com um prestador antes de contratá-lo

Descrição: Chat interno entre clientes e prestadores.

**Frontend**

UI Chat (conversas + lista de conversas) — lista de conversas e tela de chat (mensagens).
* Sprint Points: 10 · Prioridade: Alta

**Backend**

Backend de Chat (WebSocket / Socket.io minimal) — servidor de mensagens em tempo real + persistência.
* Sprint Points: 14 · Prioridade: Alta

API de Mensagens (armazenamento, listagem, paginação) — endpoints para recuperar histórico.
* Sprint Points: 8 · Prioridade: Alta

### US-010 — Eu, enquanto prestador, após a contratação quero poder dar provas visuais do meu desempenho via chat

Descrição: Envio/recebimento de imagens no chat.

**Frontend**

Envio/visualização de imagens no chat — anexar e visualizar imagens no chat.
* Sprint Points: 6 · Prioridade: Baixa/Média

**Backend**

Armazenamento seguro de attachments (imagens do chat) — endpoint/serviço para receber e referenciar imagens.
* Sprint Points: 6 · Prioridade: Média

Upload de arquivos (imagens) — endpoint — upload geral (reuso).
* Sprint Points: 5 · Prioridade: Média

### US-011 — Eu, enquanto cliente ou imobiliária, quero poder fazer o pagamento do prestador via plataforma

Descrição: Integração com APIs de pagamento de forma segura.

**Frontend**

Fluxo de contratação (UI: escolher proposta, checkout simplificado) — telas de resumo e checkout.
* Sprint Points: 8 · Prioridade: Alta

Tela de histórico de transações (simples) — visualizar pagamentos concluídos.
* Sprint Points: 5 · Prioridade: Média

**Backend**

Integração de pagamento (gateway sandbox — ex: Stripe/PayPal mock) — criar intents/charges em sandbox.
* Sprint Points: 14 · Prioridade: Alta

Endpoints de transação / confirmação / webhook (sandbox) — receber webhooks e atualizar status.
* Sprint Points: 8 · Prioridade: Alta

Workflow de contratação (criar contrato, mudar status) — engine leve de estados da contratação.
* Sprint Points: 8 · Prioridade: Alta

### US-012 — Eu, enquanto qualquer usuário, desejo poder ver o histórico das minhas últimas contratações

Descrição: Interface com histórico de contratações.

**Frontend**

Tela de histórico de transações (simples) — listar pagamentos/contratações concluídas.
* Sprint Points: 5 · Prioridade: Média

**Backend**

Endpoints de histórico / transações — retornar histórico por usuário.
* Sprint Points: 6 (associado a workflow/transactions) · Prioridade: Média

### US-013 — Eu, enquanto qualquer usuário, quero poder gerenciar as informações da minha conta, histórico, favoritos, etc (Painel)

Descrição: Dashboards específicos por papel.

**Frontend**

Painel de Controle (cliente, prestador, imobiliária) — UI básica — dashboards com widgets (solicitações, propostas, histórico).
* Sprint Points: 12 · Prioridade: Alta

Favoritos / Lista salva (UI) — salvar prestadores/solicitações.
* Sprint Points: 4 · Prioridade: Média

**Backend**

Endpoints para Dashboards / relatórios (contagens, métricas) — KPIs e dados para dashboards.
* Sprint Points: 10 · Prioridade: Alta

Serviço de favoritos / preferências — persistência dos favoritos do usuário.
* Sprint Points: 6 · Prioridade: Média

### US-014 — Eu, enquanto cliente, desejo buscar prestadores mais próximos utilizando geolocalização

Descrição: Buscar por proximidade no mapa.

**Frontend**

Map View / Busca por proximidade (UI) — mapa + lista de prestadores próximos.
* Sprint Points: 10 · Prioridade: Alta

**Backend**

API de Geolocalização / query por proximidade — armazenar coords, busca por raio e ordenação por distância.
* Sprint Points: 12 · Prioridade: Alta

### US-015 — Eu, enquanto cliente, desejo buscar imobiliárias próximas usando geolocalização

Descrição: Similar ao US-014 para imobiliárias.

**Frontend**

Map View / Busca por proximidade (UI) — (reuso do map UI) filtrar por imobiliárias.
* Sprint Points: 10 (reuso) · Prioridade: Média/Alta

**Backend**

API de Geolocalização / query por proximidade — suportar buscas por prestadores e imobiliárias.
* Sprint Points: 12 (reuso) · Prioridade: Média/Alta


***


### Tasks que apoiam várias User Stories

Estas tasks são necessárias e aparecem em vários US:

Docker básico + docker-compose (backend + mysql) — Dockerfile e compose para desenvolvimento.
* Sprint Points: 5 · Prioridade: Alta

GitHub Actions: pipeline básico + testes de sistema skeleton — lint, build e testes de integração mínimos.
* Sprint Points: 5 · Prioridade: Alta

Aprimorar GitHub Actions: incluir testes sistemáticos para chat e pagamento — incrementar pipeline com jobs de sistema.
* Sprint Points: 6 · Prioridade: Média

Melhorias Docker + preparação para deploy (envs, secrets, docs) — hardening e docs.
* Sprint Points: 6 · Prioridade: Alta

Modo offline limitado (cache local de histórico) — cache local para leitura offline (chat/histórico).
* Sprint Points: 6 · Prioridade: Média

Sincronização offline / endpoints de bulk-sync — endpoints para sincronização após offline.
* Sprint Points: 6 · Prioridade: Média