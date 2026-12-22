# programacao-2

Atividades práticas da disciplina de Programação 2

## Atividades

### 1º bimestre (JavaScript)

| Atividade | Como rodar | URL |
|---|---|---|
| ap1) servidor HTTP com Node | `cd 1_bimestre/ap1 && npm start` | http://localhost:1000 |
| ap3) API de produtos e fornecedores com Express | `cd 1_bimestre/ap3 && npm install && npm run dev` | http://localhost:3000/api |
| ap3.1) front-end EJS consumindo a API da ap3 | `cd 1_bimestre/ap3.1 && npm install && npm run dev` | http://localhost:3100 |
| ap4) app console consumindo a API da ap3 | `cd 1_bimestre/ap4 && npm install && npm start` | — (consome http://localhost:3000/api) |
| ap5) API da database demo_flight com PostgreSQL, Prisma e JWT | `cd 1_bimestre/ap5 && cp .env.example .env && npm install && npm run db:up && npm run dev` | http://localhost:5000/api |

> ap3.1 e ap4 consomem a ap3, então ela precisa estar rodando antes!

### 2º bimestre (TypeScript)

| Atividade | Como rodar | URL |
|---|---|---|
| ap1.1) primeiro programa em TypeScript | `cd 2_bimestre/ap1.1 && npm install && npm run build && npm start` | — (console) |
| ap1.2) web API de clientes com Express | `cd 2_bimestre/ap1.2 && npm install && npm run dev` | http://localhost:3000 |

## Requisitos
- Node.js 22^
- Docker (banco da ap5)

## Diferenças em relação aos tutoriais

As APIs seguem convenções REST um pouco diferentes dos exemplos dos PDFs (aps do 1º bimestre):

- todas as rotas ficam sob o prefixo `/api` (ex.: `/api/produtos`);
- `POST` responde `201` com o registro criado, `PUT` responde `200` com o registro alterado e `DELETE` responde `204` sem corpo;
- erros respondem com o status adequado (`400`, `404`, `409`) e `{ "mensagem": "..." }`;
- o corpo das requisições é validado antes de chegar ao controller.
