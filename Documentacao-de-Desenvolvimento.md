# Fluxo de Desenvolvimento
1- Criação das tasks <br>
2- Criação das branches <br>
3- Padrão de commit <br>
4- Criação de pull request <br>
5- Ambiente de Desenvolvimento <br>
6- Rotas <br>

## 2- Criação da branches
Branch | Descrição |
-------------------------|---------------------------|
Main| _Branch_ com uma versão estável do produto, pronta para o deploy | 
Development | _Branch_ com uma versão instável do produto, é a _branch_ base para desenvolver novas _features_. | 
Task Branch | _Branch_ usada para desenvolver uma task, não é apenas uma branch e sim várias de acordo com o número de tasks no projeto |

### 2.1 - Branch task

A criação de uma **branch de task** deve ser feita de forma que a torne relacionavel ao issue do github, e sempre que possivel, relacionar os PRs da branch com o issue.

### Correções posteriores (branch `fix/`)

Se for necessário realizar **ajustes ou correções após a task já estar entregue**, crie uma nova branch seguindo este padrão:

```bash
git checkout -b fix/<Branch original>
```

### 2.2 - Branch development:

Após a conclusão de uma tarefa, é criado um pull request da branch task para a development. A development serve como uma versão instável do projeto, onde as alterações de diferentes tarefas são integradas. Essa branch é usada para consolidar todas as mudanças antes de serem enviadas para a branch main ou produção. Ela permite que o time de desenvolvimento verifique a integração das novas funcionalidades e faça ajustes antes de liberar a versão final.

### 2.3 - Branch main:
 
A branch main contém a versão mais estável e atualizada do projeto. Todas as funcionalidades desenvolvidas são primeiro integradas na branch development. Quando as mudanças na development são consideradas estáveis e prontas para uso, é feito o merge para a main, que representa a base para o deploy da aplicação.

## 3 - Padrão de Commit

Todos os commits devem seguir um padrão para manter o histórico limpo, organizado e rastreável.

### 3.1-Formato:
**_Tipo descrição da alteração (ref #)_** <br>
| Tipo   | Uso                                         |
|--------|---------------------------------------------|
| Add    | Para adicionar uma nova funcionalidade      |
| Fix    | Para corrigir um bug                        |
| Update | Para atualizar algo sem adicionar nem corrigir|
| Remove | Para remoção de código, arquivos ou funções |
| Docs   | Para alterações na documentação             |
| Style  | Para ajustes de formatação, espaços, etc.   |


Exemplos:
* Add componente de cadastro de usuário (ref #PSSF-1) 
* Fix erro na validação de email (ref #PSSF-1)
* Refactor função de importação de CSV (ref #PSSF-1)
* Sempre referencie o número da task no final com (ref #<Identificador-da-Task>)

## 4 - Criação de Pull Request
Após finalizar o desenvolvimento da task, crie um Pull Request (PR) da sua branch de task para a branch development.

* Importante relacionar cada PR com a respectiva task no issue, mantendo a rastreabilidade
