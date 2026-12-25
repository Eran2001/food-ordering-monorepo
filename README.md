# LankaBites

A Sri Lankan food-ordering app.

| Folder        | What it is                                            |
| ------------- | ----------------------------------------------------- |
| `apps/portal` | React + Vite + TypeScript app.                        |
| `apps/api`    | Express + TypeScript + Prisma API on PostgreSQL.      |

Each app has its own `package.json`. No npm workspaces.

The portal still runs on mock data; it does not call the API yet.

## Run

```sh
npm run install:all
cp apps/api/.env.example apps/api/.env   # then set the database URL and secrets
npm run db:migrate
npm run db:seed
npm run dev                              # API (port 3000) and portal (port 8080)
```

`npm run dev:api` and `npm run dev:portal` run one at a time. More on the API is in `apps/api/README.md`.
