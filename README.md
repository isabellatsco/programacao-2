# programacao-2

| Avaliação | Tema | Onde |
|---|---|---|
| AV2 | Introdução ao Express (site estático) | `apps/web/src/modules/av2` · `/av2` |
| AV3 | Web API REST com dados em memória | `apps/api/src/modules/{produtos,fornecedores}` · `/av3`, `/api` |
| AV3.1 | Front-end com EJS consumindo a API | em andamento |
| AV4 | Cliente de console (axios + readline-sync) | em andamento |
| AV5 | API com PostgreSQL e JWT | em andamento |

O estado entregue de cada atividade fica marcado com uma tag `entrega-apN`.

## Estrutura

```
apps/
  api/   API REST (Express), um módulo por recurso:
         modules/<recurso>/  model → repository → service → controller → routes
  web/   Site (Express + EJS), um módulo por atividade
```

## Como rodar

Requer Node.js 22 ou superior.

```bash
cd apps/api && npm install && npm run dev   # http://localhost:3000/api
cd apps/web && npm install && npm run dev   # http://localhost:3001
```

Cada app lê um `.env` opcional; veja o `.env.example` de cada um.

### Versões separadas por atividade

| Atividade | Como rodar | URL |
|---|---|---|
| ap1) servidor HTTP com Node | `cd 1_bimestre/ap1 && npm start` | http://localhost:1000 |
| ap3) API de produtos e fornecedores com Express | `cd 1_bimestre/ap3 && npm install && npm run dev` | http://localhost:3000/api |
| ap3.1) front-end EJS consumindo a API da ap3 | `cd 1_bimestre/ap3.1 && npm install && npm run dev` | http://localhost:3100 |
| ap4) app console consumindo a API da ap3 | `cd 1_bimestre/ap4 && npm install && npm start` | — (consome http://localhost:3000/api) |
| ap5) API da database demo_flight com PostgreSQL, Prisma e JWT | `cd 1_bimestre/ap5 && cp .env.example .env && npm install && npm run db:up && npm run dev` | http://localhost:5000/api |

> ap3.1 e ap4 consomem a ap3, então ela precisa estar rodando antes!

## Diferenças em relação aos tutoriais

A API segue convenções REST um pouco diferentes dos exemplos dos PDFs:

- todas as rotas ficam sob o prefixo `/api` (ex.: `/api/produtos`);
- `POST` responde `201` com o registro criado, `PUT` responde `200` com o registro alterado e `DELETE` responde `204` sem corpo;
- erros respondem com o status adequado (`400`, `404`, `409`) e `{ "mensagem": "..." }`;
- o corpo das requisições é validado antes de chegar ao controller.
