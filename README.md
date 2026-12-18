# Hackathon FIAP - Backend (Chronos / Agente de Planos de Aula)

API REST em Node.js e TypeScript desenvolvida para o Hackathon da FIAP pelo Grupo 25. O backend dá suporte a uma ferramenta web voltada para professores, criada para ajudar na elaboração de planos de aula com base na **Base Nacional Comum Curricular (BNCC)**, e inclui um assistente de inteligência artificial, o **Agente Chronos**, que gera planos de aula, conversa com o professor sobre cada aula e cria atividades complementares usando o Google Gemini.

Se você ainda não conhece o projeto: um professor se cadastra, faz login e passa a gerenciar períodos, turmas, matérias e aulas. A partir de uma aula, ele pode pedir ao Chronos um plano de aula alinhado à BNCC, tirar dúvidas em um chat com histórico e gerar atividades complementares para os alunos.

## Integrantes do Grupo 25

- Carlos Adriano - RM366258
- Cristhian Mendes - RM365590
- Gisele Cidral - RM366463
- Gustavo Rocha - RM365401

## Funcionalidades

### Professores e autenticação
- Login com e-mail e senha, retornando um token JWT.
- Cadastro, consulta por ID, consulta por e-mail, consulta das informações do professor logado e exclusão.
- Senhas armazenadas com hash (bcrypt).

### Períodos, turmas, matérias e aulas
- CRUD de períodos, turmas e matérias.
- CRUD de aulas, com listagem das aulas vinculadas ao professor autenticado.
- Listagens com filtros e paginação (por exemplo, filtro por nome, página, limite e ordenação nas matérias).

### Habilidades da BNCC
- Consulta de habilidades da BNCC com filtros.
- Consulta das opções disponíveis para os filtros.

### Agente Chronos (IA com Google Gemini)
- Geração de plano de aula para uma aula.
- Listagem dos planos gerados.
- Chat com o agente sobre uma aula específica, com memória do histórico da conversa (várias conversas por aula).
- Consulta do histórico de uma conversa e listagem de todas as conversas.
- Geração de atividades complementares para uma aula e listagem dessas atividades.
- Os planos de aula gerados pelo Chronos são vinculados ao professor.

### Documentação
- Documentação interativa da API com Swagger UI em \`/api-docs\`, com autenticação Bearer JWT.

## Tecnologias

| Área | Tecnologias |
| :--- | :--- |
| Linguagem e runtime | Node.js 20, TypeScript |
| API | Express 5, CORS, Zod (validação) |
| Autenticação | JSON Web Token (JWT), bcrypt |
| Banco de dados | PostgreSQL 15, Prisma ORM 7 (adapter \`@prisma/adapter-pg\`), driver \`pg\` |
| Inteligência artificial | Google Gemini (\`@google/generative-ai\`, modelo \`gemini-2.5-flash\`) |
| Documentação | swagger-jsdoc, swagger-ui-express |
| Infraestrutura | Docker, Docker Compose, pgAdmin |
| Desenvolvimento | ts-node-dev, tsx |

## Arquitetura

O código segue uma organização em camadas:

- **Controllers** (\`src/http/controller\`): recebem as requisições HTTP, definem as rotas e trazem as anotações do Swagger.
- **Use cases** (\`src/useCases\`): concentram as regras de negócio. Cada caso de uso tem uma fábrica (\`fabrica\`) que monta suas dependências.
- **Repositories** (\`src/repositories\`): interfaces e implementações de acesso ao PostgreSQL (\`pg\`), além dos seeds.
- **Entities** (\`src/entities\`): entidades do domínio e suas interfaces.

## Estrutura do projeto

\`\`\`text
.
├── docker-compose.dev.yaml     # Ambiente de desenvolvimento (API, PostgreSQL e pgAdmin)
├── docker-compose.prod.yaml    # Ambiente de produção (API e PostgreSQL)
├── dockerfile                  # Imagem Docker da API
├── docs/images/                # Imagens usadas na documentação
├── prisma/
│   ├── migrations/             # Migrações do banco de dados
│   └── schema.prisma           # Modelo de dados
├── prisma.config.ts            # Configuração do Prisma (usa .env em produção e .env.dev em desenvolvimento)
├── src/
│   ├── entities/               # Entidades e interfaces
│   ├── http/controller/        # Rotas e controllers (aula, chronos, habilidade, materia, periodos, professor, turma)
│   ├── lib/pg/                 # Conexão com o banco
│   ├── middleware/             # Middleware de autenticação JWT
│   ├── repositories/           # Interfaces, implementações PostgreSQL e seeds
│   ├── useCases/               # Casos de uso e fábricas
│   ├── utils/                  # Funções auxiliares
│   ├── index.ts                # Inicialização: banco, seeds, rotas e Swagger
│   ├── servidor.ts             # Configuração do Express e porta
│   └── swagger.ts              # Configuração do Swagger
├── package.json
└── tsconfig.json
\`\`\`

## Endpoints

Exceto \`POST /login\`, todas as rotas exigem o cabeçalho \`Authorization: Bearer <token>\`.

| Recurso | Método e rota | Descrição |
| :--- | :--- | :--- |
| Professor | \`POST /login\` | Autentica o professor e retorna o token |
| Professor | \`POST /professor/cadastro\` | Cadastra um professor |
| Professor | \`GET /professor\` | Retorna os dados do professor logado |
| Professor | \`GET /professor/:id\` | Busca um professor por ID |
| Professor | \`GET /professor/email/:email\` | Busca um professor por e-mail |
| Professor | \`DELETE /professor/:id\` | Remove um professor |
| Período | \`GET /periodos\` | Lista os períodos |
| Período | \`GET /periodo/:id\` | Busca um período por ID |
| Período | \`POST /periodo\` | Cadastra um período |
| Período | \`PUT /periodo/:id\` | Atualiza um período |
| Período | \`DELETE /periodo/:id\` | Remove um período |
| Matéria | \`GET /materias\` | Lista as matérias (com filtros e paginação) |
| Matéria | \`GET /materias/:id\` | Busca uma matéria por ID |
| Matéria | \`POST /materia\` | Cadastra uma matéria |
| Matéria | \`PUT /materia/:id\` | Atualiza uma matéria |
| Matéria | \`DELETE /materia/:id\` | Remove uma matéria |
| Turma | \`GET /turmas\` | Lista as turmas |
| Turma | \`GET /turmas/:id\` | Busca uma turma por ID |
| Turma | \`POST /turmas\` | Cadastra uma turma |
| Turma | \`PUT /turma/:id\` | Atualiza uma turma |
| Turma | \`DELETE /turma/:id\` | Remove uma turma |
| Aula | \`GET /aulas\` | Lista as aulas do professor logado |
| Aula | \`GET /aulas/:id\` | Busca uma aula por ID |
| Aula | \`POST /aula\` | Cadastra uma aula |
| Aula | \`PUT /aula/:id\` | Atualiza uma aula |
| Aula | \`DELETE /aula/:id\` | Remove uma aula |
| Habilidades | \`GET /habilidades\` | Lista habilidades da BNCC com filtros |
| Habilidades | \`GET /habilidades/filtros\` | Retorna as opções de filtro |
| Chronos | \`POST /chronos/gerar-plano\` | Gera um plano de aula com IA |
| Chronos | \`GET /chronos/planos\` | Lista os planos gerados |
| Chronos | \`POST /chronos/conversar\` | Envia uma mensagem ao agente |
| Chronos | \`GET /chronos/conversar/:aulaId\` | Retorna o histórico de conversa de uma aula |
| Chronos | \`GET /chronos/conversas\` | Lista as conversas |
| Chronos | \`POST /chronos/gerar-atividade\` | Gera uma atividade complementar com IA |
| Chronos | \`GET /chronos/atividades/:aulaId\` | Lista as atividades de uma aula |

## Como executar

### Pré-requisitos

- Node.js 20 ou superior e npm
- PostgreSQL 15 (ou Docker e Docker Compose)
- Uma chave de API do Google Gemini, para as funcionalidades do Chronos

### Variáveis de ambiente

Crie um arquivo \`.env.dev\` (desenvolvimento) ou \`.env\` (produção) na raiz do projeto. A aplicação escolhe o arquivo conforme \`NODE_ENV\` (\`PRODUCAO\` usa \`.env\`; qualquer outro valor usa \`.env.dev\`).

| Variável | Uso |
| :--- | :--- |
| \`DB_CONNECTION\` | URL de conexão com o PostgreSQL usada pelo Prisma |
| \`SECRET_KEY\` | Chave usada para assinar os tokens JWT |
| \`BCRYPT_SALT_ROUNDS\` | Número de rounds do hash de senhas |
| \`GEMINI_API_KEY\` | Chave da API do Google Gemini |
| \`PORT_APP\` | Porta da API (padrão 9999 quando não informada) |
| \`PORT_APP_DEV\`, \`DB_PORT_DEV\` | Portas publicadas pelo Docker Compose de desenvolvimento |
| \`DB_USER_DEV\`, \`DB_PASSWORD_DEV\`, \`DB_DEV\` | Usuário, senha e nome do banco no PostgreSQL de desenvolvimento |
| \`PGADMIN_DEFAULT_EMAIL_DEV\`, \`PGADMIN_DEFAULT_PASSWORD_DEV\` | Acesso ao pgAdmin em desenvolvimento |
| \`DB_USER\`, \`DB_PASSWORD\`, \`DB\` | Usuário, senha e nome do banco no PostgreSQL de produção |

### Execução local

\`\`\`bash
npm install
npx prisma generate
npx prisma migrate deploy
npm run dev
\`\`\`

Na inicialização, a aplicação conecta ao banco e executa os seeds (períodos, matérias, turmas, aulas, professores e dados da BNCC).

### Execução com Docker Compose

Desenvolvimento (API, PostgreSQL e pgAdmin em http://localhost:8080):

\`\`\`bash
docker compose -f docker-compose.dev.yaml up --build
\`\`\`

Produção:

\`\`\`bash
docker compose -f docker-compose.prod.yaml up --build
\`\`\`

Nos dois casos, o container da API aplica as migrações do Prisma antes de iniciar.

### Scripts disponíveis

| Script | Descrição |
| :--- | :--- |
| \`npm run dev\` | Inicia a API em modo desenvolvimento com recarga automática |
| \`npm run build\` | Gera o Prisma Client e compila o TypeScript |
| \`npm start\` | Executa a versão compilada em modo produção |
| \`npm run studio\` | Abre o Prisma Studio |

## Autor

Desenvolvido por Gustavo Rocha e pelo Grupo 25 do Hackathon FIAP.
