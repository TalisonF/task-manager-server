# Task Manager Server

## Descrição

Um servidor de API simples para gerenciamento de tarefas, construído com Fastify, TypeScript, Drizzle ORM e PostgreSQL.

## Funcionalidades

- Registro e login de usuários
- Autenticação JWT
- Upload de arquivos (até 7MB)
- Banco de dados PostgreSQL com pgvector
- Redis para filas

## Instalação

1. Clone o repositório:
   ```bash
   git clone <url-do-repositorio>
   cd task-manager-server
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Configure o arquivo `.env` com as variáveis de ambiente necessárias (veja `src/env.ts` para as variáveis esperadas).

4. Execute as migrações do banco de dados:
   ```bash
   npm run db:migrate
   ```

5. (Opcional) Execute o seed do banco:
   ```bash
   npm run db:seed
   ```

## Uso

### Desenvolvimento
```bash
npm run dev
```

### Produção
```bash
npm start
```

### Com Docker
```bash
docker-compose up
```

## Endpoints da API

- `POST /user/register` - Registrar um novo usuário
- `POST /login` - Fazer login
- `GET /user` - Obter informações do usuário (requer autenticação)

## Scripts Disponíveis

- `npm run dev` - Inicia o servidor em modo de desenvolvimento com watch
- `npm run start` - Inicia o servidor em produção
- `npm run db:generate` - Gera migrações do banco
- `npm run db:migrate` - Executa migrações do banco
- `npm run db:seed` - Popula o banco com dados iniciais

## Tecnologias

- **Fastify** - Framework web
- **TypeScript** - Linguagem
- **Drizzle ORM** - ORM para PostgreSQL
- **PostgreSQL** - Banco de dados
- **Redis** - Cache e filas
- **Zod** - Validação de esquemas
- **JWT** - Autenticação
