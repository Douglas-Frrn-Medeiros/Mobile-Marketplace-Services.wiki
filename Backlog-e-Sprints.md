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

> Cada User Story contém: descrição curta, Critérios de Aceitação (Given / When / Then), Prioridade e Estimativa (Story Points).

---

### Epic 1 — Sistema de autenticação e recuperação de senha

#### US-001 — Como **visitante**, eu quero **criar uma conta (cliente / prestador / imobiliária)** para **acessar funcionalidades personalizadas**
**Descrição:** Formulário de cadastro com validação e envio para a API.  
**Critérios de aceitação:**
- **Dado** que estou na tela de cadastro, **quando** eu preencher os campos obrigatórios corretamente e enviar, **então** minha conta é criada e sou redirecionado para o onboarding.  
- **Dado** que o e-mail já está cadastrado, **quando** eu tentar criar conta, **então** recebo erro informando duplicidade.  
**Prioridade:** Alta  
**Estimativa:** 5 SP

#### US-002 — Como **usuário**, eu quero **efetuar login com e-mail e senha** para **entrar na minha conta**
**Critérios de aceitação:**
- **Dado** que possuo credenciais válidas, **quando** eu realizar login, **então** recebo token e acesso às rotas protegidas.  
- **Dado** credenciais inválidas, **quando** eu tentar logar, **então** recebo erro 401.  
**Prioridade:** Alta  
**Estimativa:** 3 SP

#### US-003 — Como **usuário**, eu quero **recuperar senha por e-mail** caso esqueça para **voltar a acessar minha conta**
**Critérios de aceitação:**
- **Dado** que informo o e-mail cadastrado, **quando** solicitar recuperação, **então** recebo e-mail com link/token de redefinição.  
- Token expira após X horas e só pode ser usado uma vez.  
**Prioridade:** Alta  
**Estimativa:** 3 SP

---

### Epic 2 — Categorização de serviços

#### US-010 — Como **cliente**, quero **selecionar categoria ao publicar solicitação** para **ser filtrado corretamente**
**Critérios de aceitação:**
- **Dado** que estou criando uma solicitação, **quando** escolher categoria, **então** a solicitação é salva com a categoria selecionada.  
- Categorias suportam hierarquia (ex.: Manutenção → Elétrica).  
**Prioridade:** Alta  
**Estimativa:** 3 SP

#### US-011 — Como **prestador**, quero **filtrar solicitações por categoria** para **ver apenas demandas relevantes**
**Critérios de aceitação:**
- **Dado** que abro a listagem, **quando** aplico filtro por categoria, **então** vejo somente solicitações daquela categoria.  
- Suporte a filtros combinados (categoria + região).  
**Prioridade:** Alta  
**Estimativa:** 3 SP

#### US-012 — Como **admin**, quero **gerenciar categorias** para **manter a taxonomia atualizada**
**Critérios de aceitação:**
- **Dado** que sou admin, **quando** criar/editar/excluir categoria, **então** alteração reflete no catálogo e nas solicitações conforme regras de negócio.  
**Prioridade:** Média  
**Estimativa:** 2 SP

---

### Epic 3 — Notificações push

#### US-020 — Como **usuário**, quero **receber push sobre novas propostas e mensagens** para **não perder atualizações**
**Critérios de aceitação:**
- **Dado** que usuário aceita receber notificações, **quando** nova proposta ou mensagem chegar, **então** push é enviada com deep link para o item.  
- Usuário pode ativar/desativar tipos de notificações nas configurações.  
**Prioridade:** Alta  
**Estimativa:** 4 SP

#### US-021 — Como **prestador**, quero **receber lembretes de prazo** para **cumprir entregas**
**Critérios de aceitação:**
- **Dado** que existe prazo definido, **quando** estiver próximo do prazo (ex.: 24h), **então** push de lembrete é enviada.  
**Prioridade:** Média  
**Estimativa:** 2 SP

---

### Epic 4 — Chat interno

#### US-030 — Como **cliente/prestador**, quero **conversar via chat dentro do app** para **negociar sem expor dados pessoais**
**Critérios de aceitação:**
- **Dado** que há uma solicitação/proposta, **quando** usuário iniciar chat, **então** é criado canal privado entre as partes e o histórico é salvo.  
- Suporta envio de imagens/documentos (com limites e validações).  
**Prioridade:** Alta  
**Estimativa:** 8 SP

#### US-031 — Como **usuário**, quero **ver status de leitura e entrega** para **saber se a outra parte recebeu a mensagem**
**Critérios de aceitação:**
- **Dado** que mensagem foi entregue, **quando** destinatário visualizar, **então** remetente vê indicador "visto".  
**Prioridade:** Média  
**Estimativa:** 3 SP

---

### Epic 5 — Aplicação segura de métodos de pagamento

#### US-040 — Como **cliente**, quero **pagar via cartão / PIX / carteira** para **contratar serviços diretamente pelo app**
**Critérios de aceitação:**
- **Dado** detalhes de pagamento válidos, **quando** confirmar pagamento, **então** transação é processada e status atualizado (pago / pendente / erro).  
- Dados do cartão **NÃO** são armazenados no servidor (uso de tokenização / provider compatível com PCI).  
**Prioridade:** Alta  
**Estimativa:** 8 SP

#### US-041 — Como **prestador**, quero **receber extrato e relatórios de pagamentos** para **controlar minha receita**
**Critérios de aceitação:**
- **Dado** que serviço é concluído e pagamento confirmado, **quando** checar extrato, **então** vejo histórico de pagamentos e taxas aplicadas.  
**Prioridade:** Média  
**Estimativa:** 4 SP

---

### Epic 6 — Painel de controle

#### US-050 — Como **usuário (cliente / prestador / imobiliária)** quero **painel com visão das minhas atividades** para **gerenciar solicitações e ofertas**
**Critérios de aceitação:**
- **Dado** que entro no painel, **quando** visualizar, **então** vejo solicitações abertas, propostas enviadas, serviços em andamento e histórico.  
**Prioridade:** Alta  
**Estimativa:** 5 SP

#### US-051 — Como **admin**, quero **ferramentas de moderação** para **monitorar conteúdo e usuários**
**Critérios de aceitação:**
- **Dado** relato de abuso ou violação, **quando** admin acessar, **então** pode suspender usuário, remover conteúdo e visualizar logs de auditoria.  
**Prioridade:** Média  
**Estimativa:** 4 SP

---

### Epic 7 — Utilização de geolocalização no aplicativo

#### US-060 — Como **cliente**, quero **ver prestadores próximos** para **contratar quem esteja mais perto**
**Critérios de aceitação:**
- **Dado** permissão de localização, **quando** abrir busca, **então** lista de prestadores é ordenada por proximidade e mostra distância estimada.  
- Permissões de localização são solicitadas explicitamente e respeitam privacidade.  
**Prioridade:** Alta  
**Estimativa:** 4 SP

#### US-061 — Como **prestador**, quero **definir área de atuação** para **receber solicitações apenas na minha região**
**Critérios de aceitação:**
- **Dado** que defino raio ou bairros, **quando** salvar, **então** recebo notificações/solicitações apenas dentro dessa área.  
**Prioridade:** Média  
**Estimativa:** 3 SP

---

## Template para nova User Story (copiar/colar)

```markdown
### User Story: US-___ — Como [TIPO DE USUÁRIO], eu quero [AÇÃO], para [BENEFÍCIO]
**Descrição:**  
**Critérios de aceitação:**
- **Dado** que ...
- **Quando** ...
- **Então** ...

**Prioridade:** Alta / Média / Baixa  
**Estimativa:** X SP
ativo

### User Stories







### Tasks

