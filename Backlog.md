
<li>
<p><strong>High</strong> = essencial para o objetivo da sprint / MVP</p>
</li>
<li>
<p><strong>Medium</strong> = importante, mas secundário ao fluxo principal</p>
</li>
<li>
<p><strong>Low</strong> = complemento / ajuste fino</p>
</li>
</ul>
<h1>Tabela de tasks (ordenada por Sprint → Prioridade)</h1>

Sprint | ID | Task | Área | SP | Prioridade
-- | -- | -- | -- | -- | --
Sprint 1 | US-001 | Cadastro — Tela de Cadastro / Validação de campos | Frontend | 8 | High
Sprint 1 | US-001 | Auth — Endpoint signup + hashing + JWT | Backend | 8 | High
Sprint 1 | Modelagem DB inicial | users, roles, services, proposals, images | DB | 8 | High
Sprint 1 | US-002 | Tela de Login — Login para 3 papéis (cliente, imobiliária, prestador) | Frontend | 8 | High
Sprint 1 | US-002 | Auth — Endpoint de login / JWT (reuso) | Backend | 8 | High
Sprint 1 | US-005 | Gerenciar Serviços — Form para prestador adicionar/editar serviços | Frontend | 8 | High
Sprint 1 | US-005 | CRUD Serviços — Endpoints criação/edição/remoção (prestador→serviços) | Backend | 16 | High
Sprint 1 | US-005 | DB (reuso) — suporte a relacionamentos prestador→serviços | DB | 8 | High
Sprint 1 | US-004 | CRUD/Endpoints — Listagem com filtros por categoria | Backend | 8 | Medium
Sprint 1 | US-004 | Busca categorizada — Lista / filtros básicos por categoria/região | Frontend | 6 | Medium
Sprint 1 | US-012 | Tela de histórico — Visualizar pagamentos/contratações (simples) | Frontend | 5 | Medium
Sprint 1 | US-012 | Endpoints de histórico — Retornar histórico por usuário | Backend | 6 | Medium
Sprint 1 | US-003 | Recuperação de senha — Endpoint de reset (token temporário / email flow mockável) | Backend | 5 | Medium
Sprint 1 | US-003 | Recuperação de senha — Form de solicitação de reset | Frontend | 3 | Medium
Sprint 1 | Infra | Docker básico + docker-compose — Backend + MySQL (dev) | DevOps/Infra | 5 | Medium
Sprint 1 | Infra | GitHub Actions: pipeline básico — lint, build, testes skeleton | CI | 5 | Medium
Sprint 2 | US-009 | UI Chat — Lista de conversas e tela de chat (mensagens) | Frontend | 10 | High
Sprint 2 | US-009 | Backend de Chat (WebSocket / Socket.io minimal) — Mensagens em tempo real + persistência | Backend | 14 | High
Sprint 2 | US-009 | API de Mensagens — Armazenamento, listagem, paginação | Backend | 8 | High
Sprint 2 | US-011 | Fluxo de contratação (Frontend) — Escolher proposta / checkout simplificado | Frontend | 8 | High
Sprint 2 | US-011 | Integração de pagamento (Backend, sandbox) — Stripe/PayPal mock, intents/charges | Backend | 14 | High
Sprint 2 | US-011 | Endpoints de transação / webhooks — Receber webhooks e atualizar status | Backend | 8 | High
Sprint 2 | US-011 | Workflow de contratação — Engine leve de estados (criar contrato, mudar status) | Backend | 8 | High
Sprint 2 | US-011 | Tela de histórico de transações (Frontend) — Visualizar pagamentos | Frontend | 5 | Medium
Sprint 2 | US-006 | Serviço de Push (Backend — FCM) — endpoints registro/envio (propostas) | Backend | 10 | Medium
Sprint 2 | US-006 | Integração UI: notificações push — permissões e UI | Frontend | 6 | Medium
Sprint 2 | US-007 | Notificações (Backend) — disparos quando proposta aceita | Backend | 10 | Medium
Sprint 2 | US-007 | Notificações para aceite (Frontend) — receber e mostrar | Frontend | 6 | Medium
Sprint 2 | US-008 | Persistência de preferências (Backend) — salvar preferências do usuário | Backend | 6 | Medium
Sprint 2 | US-008 | Preferências de Notificação (Frontend) — UI on/off por tipo | Frontend | 3 | Low
Sprint 2 | Infra | Aprimorar GitHub Actions — incluir testes de sistema para chat/pagamento (skeleton) | CI | 6 | Medium
Sprint 3 | US-013 | Painel de Controle (Frontend) — Dashboards (cliente, prestador, imobiliária) | Frontend | 12 | High
Sprint 3 | US-014 | Map View / Busca por proximidade (Frontend) — mapa + lista próximos | Frontend | 10 | High
Sprint 3 | US-014 | API de Geolocalização / query por proximidade (Backend) — armazenar coords e busca por raio | Backend | 12 | High
Sprint 3 | US-013 | Endpoints para Dashboards / relatórios (Backend) — KPIs e dados | Backend | 10 | High
Sprint 3 | US-015 | Backend (reuso) — suportar buscas por prestadores e imobiliárias | Backend | 12 | Medium
Sprint 3 | US-015 | Map View (reuso para imobiliárias, Frontend) — filtro por imobiliárias | Frontend | 10 | Medium
Sprint 3 | US-013 | Serviço de favoritos / preferências (Backend) — persistência | Backend | 6 | Medium
Sprint 3 | US-013 | Favoritos / Lista salva (Frontend) — UI salvar prestadores/solicitações | Frontend | 4 | Medium
Sprint 3 | US-010 | Envio/visualização de imagens no chat (Frontend) — anexar/mostrar imagens | Frontend | 6 | Medium
Sprint 3 | US-010 | Armazenamento de attachments (Backend) — endpoint/serviço para imagens | Backend | 6 | Medium
Sprint 3 | US-010 | Upload geral (reuso) — endpoint de upload | Backend | 5 | Medium
Sprint 3 | Infra | Melhorias Docker + preparação para deploy (envs/secrets/docs) — hardening e docs | DevOps/Infra | 6 | Medium
Sprint 3 | Infra | Modo offline limitado (cache local de histórico) — cache local para leitura offline (chat/histórico) | Frontend/Infra | 6 | Medium
Sprint 3 | Infra | Sincronização offline / endpoints de bulk-sync — endpoints para sync após offline | Backend/Infra | 6 | Medium


<hr>