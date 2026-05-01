# FinControl Flow API

## 📖 Visão Geral

O FinControl Flow é uma API RESTful para controle financeiro pessoal. O sistema permite que usuários cadastrem contas, se autentiquem com JWT, registrem receitas e despesas, acompanhem extrato e saldo consolidado e, no contexto administrativo, gerenciem contas sem acessar dados financeiros.

O problema que o projeto resolve é a organização básica do fluxo financeiro pessoal por meio de uma interface HTTP simples, separando claramente:

- identidade e autenticação
- lançamentos financeiros do próprio usuário
- administração de contas

Os requisitos funcionais e regras de negócio estão documentados principalmente em [docs/requirements.md](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/docs/requirements.md) e [docs/user-stories.md](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/docs/user-stories.md).

## 🏗️ Arquitetura do Projeto

### Padrão adotado

O projeto segue a arquitetura `MVC + Service Layer`, confirmada pelos handoffs das sprints e pela estrutura em `src/`.

Fluxo de requisição:

```text
Request
  -> Route
  -> Middleware(s)
  -> Controller
  -> Service
  -> Model
  -> Response
```

Responsabilidades por camada:

- `routes`: definem endpoints e concentram anotações Swagger
- `middlewares`: autenticação JWT, controle de papel e tratamento global de erros
- `controllers`: recebem a requisição HTTP e orquestram a resposta
- `services`: concentram validações e regras de negócio
- `models`: implementam o repositório em memória
- `utils`: padronização de respostas e erros operacionais
- `config`: variáveis e parâmetros de autenticação

### Estrutura de pastas

```text
src/
├── app.js
├── config/
│   └── auth.js
├── controllers/
│   ├── adminController.js
│   ├── authController.js
│   └── transactionController.js
├── middlewares/
│   ├── authMiddleware.js
│   ├── errorHandler.js
│   └── roleMiddleware.js
├── models/
│   ├── transactionModel.js
│   └── userModel.js
├── routes/
│   ├── adminRoutes.js
│   ├── authRoutes.js
│   └── transactionRoutes.js
├── services/
│   ├── adminService.js
│   ├── authService.js
│   └── transactionService.js
└── utils/
    ├── AppError.js
    └── responseHelper.js
```

Outras pastas relevantes:

- `docs/`: requisitos, user stories, Swagger, estratégia de testes e handoffs
- `tests/`: testes funcionais, integração, API e performance
- `reports/`: saídas de Mochawesome e k6

### Fluxo da aplicação

#### Autenticação

1. O cliente envia cadastro em `POST /api/auth/register`.
2. A camada `authService` valida campos, formato de e-mail, senha e duplicidade.
3. A senha é armazenada com hash `bcrypt`.
4. O cliente realiza login em `POST /api/auth/login`.
5. A API emite um token JWT com `id`, `email` e `role`.
6. As rotas protegidas validam o token com `authMiddleware`.

#### Operações financeiras

1. Usuário autenticado envia o token no header `Authorization`.
2. A rota de transações aplica `authMiddleware`.
3. A mesma rota aplica `forbidAdminFinancialAccess`, bloqueando administradores.
4. O service valida as regras de negócio da movimentação.
5. O model persiste o registro no repositório em memória.
6. Na consulta de extrato, o saldo é recalculado com base nas receitas e despesas do usuário autenticado.

#### Administração

1. O cliente autentica com um usuário `admin`.
2. As rotas administrativas aplicam `authMiddleware` e `requireAdmin`.
3. O administrador pode listar usuários e remover contas.
4. Ao remover uma conta, a API também remove as movimentações associadas daquele usuário em memória.

## ⚙️ Tecnologias Utilizadas

### Runtime e servidor

- `Node.js`
- `Express 5`

### Segurança e autenticação

- `jsonwebtoken`
- `bcryptjs`
- `dotenv`

### Documentação

- `swagger-jsdoc`
- `swagger-ui-express`

### Identificação e utilitários

- `uuid`

### Testes automatizados

- `Mocha`
- `Chai`
- `SuperTest`
- `Mochawesome`

### Testes de performance

- `k6`
- `cross-env` para exportar relatórios HTML do dashboard do k6

## 🚀 Como Executar o Projeto

### Pré-requisitos

- Node.js 18 ou superior
- `npm`
- `k6` instalado no `PATH` se quiser executar os testes de performance

### Instalação

```bash
npm install
```

### Variáveis de ambiente

O código consome:

```env
PORT=3000
JWT_SECRET=seu_segredo
JWT_EXPIRES_IN=1h
```

Comportamento observado no código:

- `PORT` padrão: `3000`
- `JWT_SECRET` fallback: `default_fallback_secret`
- `JWT_EXPIRES_IN` fallback: `1h`

Esses fallbacks vêm de [src/config/auth.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/src/config/auth.js).

### Execução

Modo desenvolvimento:

```bash
npm run dev
```

Modo normal:

```bash
npm start
```

### Endpoints locais úteis

- API base: `http://localhost:3000`
- Health check: `http://localhost:3000/api/health`
- Swagger UI: `http://localhost:3000/api-docs`

### Conta administrativa padrão

Como a aplicação usa persistência em memória, existe um administrador padrão sem dependência de banco:

- e-mail: `admin@fincontrol.local`
- senha: `admin123`

Essa conta é semeada em [src/models/userModel.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/src/models/userModel.js).

## 🔐 Autenticação e Segurança

### Funcionamento do JWT

O token é emitido no login e contém:

- `id`
- `email`
- `role`

Parâmetros observados:

- segredo lido de `JWT_SECRET`
- expiração lida de `JWT_EXPIRES_IN`

O header esperado é:

```http
Authorization: Bearer <token>
```

### Proteção de rotas

O `authMiddleware` valida:

- ausência de token
- formato incorreto do header
- assinatura inválida
- token expirado
- existência atual do usuário autenticado no repositório

Esse último ponto é importante: se o usuário for removido por um administrador, tokens já emitidos deixam de funcionar porque o middleware verifica se o usuário ainda existe em memória.

### Controle de papéis

Papéis identificados no projeto:

- `user`
- `admin`

Regras aplicadas:

- rotas administrativas exigem `admin`
- rotas financeiras bloqueiam explicitamente `admin`
- usuários comuns não podem acessar recursos administrativos
- usuários só podem alterar ou excluir movimentações próprias

### Regras de segurança e negócio refletidas no código

- `RN01`: não permite e-mail duplicado
- `RN02`: impede acesso a movimentações de terceiros
- `RN03`: impede administrador de acessar dados financeiros
- `RN04`: impede movimentações com valor menor ou igual a zero
- `RN05`: impede voltar uma movimentação paga para pendente
- `RN06`: impede excluir movimentações com status `pago`

## 📡 Endpoints da API

### Health check

| Método | Endpoint | Descrição |
|:---|:---|:---|
| `GET` | `/api/health` | Verifica se a API está operacional |

### Autenticação

| Método | Endpoint | Descrição |
|:---|:---|:---|
| `POST` | `/api/auth/register` | Cadastra um novo usuário |
| `POST` | `/api/auth/login` | Autentica e retorna JWT |
| `GET` | `/api/auth/profile` | Retorna o perfil do usuário autenticado |

Fluxo típico:

1. cadastrar usuário
2. fazer login
3. usar o token retornado nas rotas protegidas
4. consultar o perfil para validar a autenticação

### Movimentações financeiras

| Método | Endpoint | Descrição |
|:---|:---|:---|
| `GET` | `/api/transactions` | Retorna extrato cronológico e saldo consolidado |
| `POST` | `/api/transactions` | Registra receita ou despesa |
| `PATCH` | `/api/transactions/:id/pay` | Marca movimentação pendente como paga |
| `DELETE` | `/api/transactions/:id` | Exclui movimentação pendente |

Fluxo típico:

1. autenticar com um usuário comum
2. registrar receitas e despesas
3. consultar extrato e saldo
4. efetivar pagamentos pendentes
5. excluir apenas lançamentos ainda pendentes

### Administração

| Método | Endpoint | Descrição |
|:---|:---|:---|
| `GET` | `/api/admin/users` | Lista usuários cadastrados |
| `DELETE` | `/api/admin/users/:id` | Remove conta de usuário |

Fluxo típico:

1. autenticar com o administrador padrão
2. listar usuários sem expor dados financeiros
3. remover uma conta quando necessário
4. a API invalida o acesso futuro daquele usuário removido

### Padrão de resposta

Sucesso:

```json
{
  "success": true,
  "message": "Operação realizada com sucesso.",
  "data": {}
}
```

Erro:

```json
{
  "success": false,
  "message": "Descrição clara do erro.",
  "details": {}
}
```

## 📄 Documentação Swagger

### Onde está o arquivo

A definição base OpenAPI está em [docs/swagger.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/docs/swagger.js), e os endpoints são enriquecidos pelas anotações JSDoc presentes em:

- [src/routes/authRoutes.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/src/routes/authRoutes.js)
- [src/routes/transactionRoutes.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/src/routes/transactionRoutes.js)
- [src/routes/adminRoutes.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/src/routes/adminRoutes.js)

### Como acessar

Com a API em execução:

```text
http://localhost:3000/api-docs
```

### Como importar no Postman

Passo a passo:

1. Inicie a API localmente com `npm run dev` ou `npm start`.
2. Abra o Postman.
3. Clique em `Import`.
4. Escolha a opção de importar por `Link`.
5. Informe a URL `http://localhost:3000/api-docs`.
6. Se o Postman não interpretar a UI do Swagger diretamente, use uma exportação OpenAPI baseada no mesmo conteúdo de `docs/swagger.js` ou importe a coleção manualmente a partir dos endpoints documentados.
7. Após importar, execute primeiro `POST /api/auth/login`.
8. Copie o token retornado.
9. Configure o header `Authorization` com `Bearer <token>` nas rotas protegidas.

Observação importante: o repositório fornece a configuração Swagger e a interface em `/api-docs`, mas não versiona um arquivo JSON OpenAPI exportado separadamente. Portanto, o ponto de partida oficial é a própria UI servida pela aplicação.

## 🧪 Testes

### Estratégia de testes

Segundo [docs/tests/estrategia-de-testes.md](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/docs/tests/estrategia-de-testes.md), o projeto adota abordagem híbrida:

- testes automatizados de API como base principal
- testes manuais exploratórios pontuais

Ferramentas utilizadas:

- Mocha
- Chai
- SuperTest
- Mochawesome

Configuração principal:

- [tests/.mocharc.yml](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/tests/.mocharc.yml)
- [tests/setup.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/tests/setup.js)

### Estrutura de testes

```text
tests/
├── api/
├── fixtures/
├── helpers/
├── integration/
├── performance/
└── setup.js
```

### Cobertura funcional observada

Os testes cobrem:

- cadastro
- login
- profile
- extrato e saldo
- criação, pagamento e exclusão de movimentações
- listagem e remoção administrativa de usuários
- proteção de acesso e privacidade

### Execução

```bash
npm.cmd test
```

### Estado validado no workspace

Executado neste ambiente:

- `58 passing`
- `0 failures`

Relatórios disponíveis:

- [reports/fincontrol-flow-test-report.html](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/reports/fincontrol-flow-test-report.html)
- [reports/fincontrol-flow-test-report.json](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/reports/fincontrol-flow-test-report.json)

## 📊 Relatórios

### Relatórios de testes funcionais

O projeto gera relatórios Mochawesome em `reports/`:

- HTML: [reports/fincontrol-flow-test-report.html](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/reports/fincontrol-flow-test-report.html)
- JSON: [reports/fincontrol-flow-test-report.json](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/reports/fincontrol-flow-test-report.json)

### Relatórios de performance

Os cenários de performance estão descritos em [docs/tests/performance-k6.md](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/docs/tests/performance-k6.md) e implementados em:

- [tests/performance/smoke.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/tests/performance/smoke.js)
- [tests/performance/login-load.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/tests/performance/login-load.js)
- [tests/performance/statement-load.js](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/tests/performance/statement-load.js)

Scripts disponíveis:

- `npm run perf:smoke`
- `npm run perf:smoke:report`
- `npm run perf:login`
- `npm run perf:login:report`
- `npm run perf:statement`
- `npm run perf:statement:report`

Relatório encontrado no repositório:

- [reports/perf-login-report.html](/D:/Users/lucas/Cursos/M2_julio_de_lima/Projetos/FinControl%20Flow-tcc-m2.0/reports/perf-login-report.html)

Thresholds documentados:

- smoke: `p95 < 500ms` e `http_req_failed < 1%`
- login load: `p95 < 700ms` e `http_req_failed < 1%`
- statement load: `p95 < 700ms` e `http_req_failed < 1%`

Importante: a própria documentação de performance informa que esses resultados são baseline local para portfólio, não capacidade real de produção.

## 🤖 Uso de Inteligência Artificial

Do ponto de vista de boas práticas, o uso responsável de IA neste projeto deve sempre permanecer subordinado a:

- revisão humana do conteúdo gerado
- confrontação com o código-fonte real
- confirmação por testes automatizados e evidências versionadas
- explicitação de lacunas quando o repositório não contiver prova suficiente

## 📌 Considerações Finais

### Decisões técnicas relevantes

- adoção de `MVC + Service Layer` para separar HTTP, regra de negócio e persistência
- documentação Swagger integrada às rotas para manter API e documentação próximas
- autenticação JWT simples e suficiente para o escopo acadêmico e de portfólio
- uso de testes automatizados de API como principal mecanismo de regressão
- camada adicional de performance com k6 para evidenciar preocupação com qualidade não funcional

### Limitações atuais

- persistência em memória, sem banco de dados
- perda de dados ao reiniciar a aplicação
- uso de um administrador padrão sem mecanismo de provisionamento externo
- ausência de arquivo OpenAPI exportado separadamente da UI Swagger
- resultados de performance limitados ao contexto local e não representativos de produção

### Direção natural de evolução

- substituir os models in-memory por persistência real mantendo services e controllers estáveis
- exportar a especificação OpenAPI em arquivo versionado, se houver necessidade de integração externa mais direta
- adicionar validação contratual de schema e pipeline de CI para testes

