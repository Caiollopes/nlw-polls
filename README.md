# NLW Polls

![Logo do Projeto](.github/logo.png)

## O que é o Projeto

O NLW Polls é uma aplicação back-end para criação e votação em enquetes (polls). Usuários podem criar enquetes com múltiplas opções, votar em suas opções preferidas e acompanhar os resultados em tempo real via WebSocket. O sistema armazena os dados das enquetes, opções e votos, e utiliza Redis para contagem de votos em tempo real.

## Tecnologias Utilizadas

- Node.js
- TypeScript
- PostgreSQL
- Redis
- Docker (para bancos de dados)

## Bibliotecas Utilizadas

- fastify
- @fastify/cookie
- @fastify/websocket
- zod
- prisma
- @prisma/client
- @prisma/adapter-pg
- dotenv
- ioredis
- pg
- tsx

## Passo a Passo para Rodar na Máquina

1. **Clone o repositório:**
   ```bash
   git clone <url-do-repositorio>
   cd nlw-polls
   ```
2. **Instale as dependências:**
   ```bash
   npm install
   ```
3. **Configure as variáveis de ambiente:**
   - Crie um arquivo `.env` na raiz do projeto e defina a variável `DATABASE_URL` para o PostgreSQL.
4. **Suba os serviços do banco de dados e Redis:**
   ```bash
   docker-compose up -d
   ```
5. **Execute as migrations do Prisma:**
   ```bash
   npx prisma migrate deploy
   ```
6. **Inicie o servidor em desenvolvimento:**
   ```bash
   npm run dev
   ```
7. **Valide as rotas utilizando hoppscotch.io**

> Aplicação em back-end apenas, utilize hoppscotch.io para testar as rotas.
