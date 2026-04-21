# Avanade Task Management - Bootcamp Desafio Avanade

Este projeto é uma aplicação *Full-Stack* (Web Front-end e API Back-end) para gerenciamento de tarefas (CRUD completo), desenvolvido como parte do Desafio Técnico do Bootcamp Web Front (Angular + ASP.NET).

## 🚀 Tecnologias Utilizadas

- **Front-end:** Angular 19, TypeScript, HTML5, Vanilla CSS nativo.
- **Back-end:** ASP.NET Core Web API (.NET 9), C#.
- **Banco de Dados:** SQL Server (`LocalDB`).
- **ORM:** Entity Framework Core.
- **Comunicação:** API REST (JSON), com protocolo HttpClient e CORS habilitado.

---

## 💻 Funcionalidades

- **Módulo de Tarefas:**
  - `Criar`: Formulário simples para criação via tela com reatividade.
  - `Listagem`: Exibe as tarefas em painéis dinâmicos e modernos, e permite *Filtrar por Status*.
  - `Editar`: Edita uma tarefa existente recarregando seu estado.
  - `Apagar`: Exclui tarefas cadastradas na base e atualiza o estado geral.

- **Diferenciais Implementados:**
  - Design premium moderno e estético (Micro-animações e *Glassmorphism*).
  - Validações de preenchimento (ex.: bloqueio em caso de título em branco).
  - Comunicação de erros e verificações de integridade.
  - Código limpo e componentizado.

---

## ⚙️ Instruções para Rodar o Projeto

Para visualizar a aplicação em seu ambiente local de desenvolvimento, sua máquina precisa estar equipada com as seguintes ferramentas:
- **.NET SDK** (Preferencialmente .NET 8 ou .NET 9).
- **Node.js** e o NPM instalado.
- **Angular CLI** instalado globalmente (`npm install -g @angular/cli`).
- Um banco de dados SQL Server LocalDb instanciado, ou ajuste a `DefaultConnection` no backend para uma instância real de SQL Server express.

### Passo 1: Executando a API Back-end (.NET)

O back-end roda por padrão criando a infraestrutura de conexão com `(localdb)\mssqllocaldb`. Siga os passos:

1. Abra um terminal da sua escolha, na raíz e direcione ao diretório da API:
   ```bash
   cd TaskManagement.Api
   ```
2. Restaure as dependências e faça a transação inicial para o banco de dados (Migration):
   ```bash
   dotnet restore
   dotnet ef database update
   ```
3. Execute o servidor da API:
   ```bash
   dotnet run
   ```
4. A API estará operacional e pronta para receber chamadas de serviço. Normalmente operando em `http://localhost:5229` (o Angular já está apontando para esta rota).

### Passo 2: Executando o Front-end (Angular)

Mantenha a API rodando no terminal anterior, e abra uma **nova janela de terminal** para subir a interface Web.

1. Direcione para o subdiretório do front-end:
   ```bash
   cd task-management-front
   ```
2. Instale as dependências contidas no Node Packages:
   ```bash
   npm install
   ```
3. Suba o servidor Web de testes do Angular:
   ```bash
   npm start
   ```
   *Pode ser chamado também utilizando `ng serve`*.

### Passo 3: Acesse e Teste!

Assim que concluir as compilações em ambos os lados, abra o seu visualizador web/navegador preferido e acesse a URL local:
👉 **[http://localhost:4200](http://localhost:4200)**. 

Você poderá iniciar instantaneamente e aproveitar todas as funcionalidades.
