# Puxirão

[![CI](https://github.com/GGuFreitas/puxirao/actions/workflows/ci.yml/badge.svg)](https://github.com/GGuFreitas/puxirao/actions/workflows/ci.yml)

**Ações individuais viram ações coletivas.** Buraco na rua, praça sem luz, risco de deslizamento: no Puxirão cada problema do bairro vira um ponto no mapa, que os vizinhos apoiam e acompanham até ser resolvido (`ativo` → `em_analise` → `encaminhado` → `resolvido`).

O nome vem de *puxirão*, a palavra tupi-guarani para o mutirão: vizinhos que se juntam para resolver juntos.

## O que o app faz

- **Mapa vivo como tela inicial:** cada causa tem ícone e cor, o tamanho do marcador indica a prioridade e pontos próximos viram clusters por categoria.
- **Apoio com um toque** e acompanhamento do status de cada problema.
- **Mobilizações (mutirões)** organizadas a partir de um problema.
- **Moderação e denúncias** de conteúdo, com papéis de usuário.
- **Login com e-mail ou Google** e exclusão de conta pelo próprio app.

## Arquitetura

```mermaid
flowchart LR
  A["App mobile<br/>React Native + Expo"] -->|REST + JWT| B["API<br/>Fastify + TypeScript"]
  B --> C[("PostgreSQL + PostGIS")]
  B --> D[("MinIO<br/>imagens, compatível com S3")]
```

## Stack

| Camada | Tecnologias |
| --- | --- |
| Mobile | React Native, Expo, React Navigation, React Query, Redux Toolkit, React Hook Form + Zod, react-native-maps |
| API | Node.js, Fastify 5, TypeScript, Zod, Knex (SQL + migrations), argon2, JWT, sharp |
| Dados | PostgreSQL 15 com PostGIS (consultas por proximidade e índices geográficos), MinIO |
| Qualidade | Vitest, testes de integração com Testcontainers, ESLint, Husky, GitHub Actions (typecheck, lint, testes e integração) |
| Infra | Docker Compose para desenvolvimento e produção, scripts de backup |

## Como rodar

Pré-requisitos: Node.js 22, Docker e o app Expo Go (ou um emulador).

```bash
# 1. Banco (PostGIS) e MinIO
docker compose up -d

# 2. API
cd back-end
cp .env.example .env
npm install
npm run migrate
npm run dev

# 3. App
cd ../mobile
cp .env.example .env
npm install
npm start
```

## Testes

```bash
cd back-end
npm test                  # unitários
npm run test:integration  # integração (sobe um Postgres real com Testcontainers)

cd ../mobile
npm test
```

## Estrutura

```
back-end/   API Fastify: src/common (domínio), src/routes, src/config/migrations
mobile/     app Expo: telas, navegação e integração com a API
infra/      backup e configuração de produção
```

## Documentação

- [`back-end.md`](back-end.md): regras e padrões da API
- [`front-end.md`](front-end.md): padrões do app
- [`ETAPAS.md`](ETAPAS.md): roadmap do projeto
- [`PUBLICACAO.md`](PUBLICACAO.md): checklist de publicação na Play Store

## Autor

Gustavo de Freitas Andrade · [LinkedIn](https://www.linkedin.com/in/gustavo-de-freitas-andrade-510901266) · ggfreitasdev@gmail.com
