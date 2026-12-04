<div align="center">

# Treinamento Senac + Asten

Português | [English](README.en.md)

Projeto do treinamento de desenvolvimento web Full Stack que ministrei no Senac pela Asten: uma lista de tarefas com autenticação, construída do zero com **React** no frontend e **Node.js + Express** no backend, ambos em TypeScript.

![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

## Sobre o projeto

O objetivo do treinamento é percorrer, passo a passo, a construção de uma aplicação web completa: criar a API, modelar o banco, proteger rotas com autenticação e papéis, e consumir tudo em uma SPA com rotas públicas e privadas.

O repositório tem três partes:

- **`backend/` e `frontend/`**: o código desenvolvido junto com a turma durante o treinamento.
- **`Backend Instruções.txt` e `Frontend Instruções.txt`**: o roteiro de cada etapa, com os comandos de instalação, as configurações de `tsconfig` e Vite e os scripts SQL.
- **`treinamento-senac-original/`**: o projeto de referência, com recursos extras como página exclusiva para administradores, página 404, serviço de usuários e uma coleção do Bruno com as requisições da API.

## Funcionalidades

- Cadastro e login com senha protegida por bcrypt e token JWT válido por 1 hora.
- Rota `/auth/@me` para recuperar o usuário da sessão.
- CRUD de tarefas do usuário autenticado, incluindo marcar como concluída.
- Rotas de usuários restritas a administradores (`requireRole('admin')`).
- No frontend, rotas apenas para visitantes (login e cadastro) e rotas que exigem login (lista de tarefas).

## Arquitetura

```mermaid
flowchart LR
    Front["frontend<br/>React + React Router"] -- "fetch + Bearer token" --> API["backend<br/>Express :3000"]
    API --> MW["Middlewares<br/>requireAuth / requireRole"]
    MW --> Ctrl["Controllers"] --> Svc["Services"] --> DB[("MySQL")]
```

| Método | Rota | Acesso |
|---|---|---|
| POST | `/auth/register` | público |
| POST | `/auth/login` | público |
| GET | `/auth/@me` | autenticado |
| GET, POST | `/users` | admin |
| GET, POST | `/todos` | autenticado |
| GET, PUT, DELETE | `/todos/:id` | autenticado |
| PATCH | `/todos/:id/completed` | autenticado |

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Node.js + Express 5 + TypeScript | API em camadas (routes, controllers, services), middleware global de erros e `HttpError` próprio |
| mysql2 | Consultas parametrizadas ao MySQL |
| jsonwebtoken + bcrypt | Emissão e validação de JWT e hash de senhas |
| Middlewares próprios | `requireAuth` lê o token e injeta o usuário na requisição (tipado em `express.d.ts`); `requireRole` checa o papel |
| SQL (MySQL) | Tabelas `users` e `todos` com chave estrangeira, `ON DELETE CASCADE`, índices e papéis via `ENUM` |
| React 19 + Vite + TypeScript | SPA com componentes, páginas e serviços separados, alias `@/` |
| React Router 7 | Rotas aninhadas, layout principal e guards `RequireAuth` e `OnlyGuest` |
| Context API + hook próprio | `AuthProvider` e `useAuth` para compartilhar a sessão |
| tsx, ESLint | Recarga em desenvolvimento e lint |

## Como executar

1. Crie o banco MySQL com os scripts de `Backend Instruções.txt` e ajuste a conexão em `backend/src/database.ts`.
2. Suba a API (porta 3000):

```bash
cd backend
npm install
npm run dev
```

3. Suba o frontend:

```bash
cd frontend
npm install
npm run dev
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
