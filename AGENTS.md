# AGENTS.md — gemini-backend

Backend NestJS que expone Google Gemini: prompts, chat, streaming, imágenes y trivia Pokémon.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- Google GenAI SDK 2.19.0
- Jest 30.0.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run build` | `nest build` |
| `pnpm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `pnpm start` | `nest start` |
| `pnpm run start:dev` | `nest start --watch` |
| `pnpm run start:debug` | `nest start --debug --watch` |
| `pnpm run start:prod` | `node dist/main` |
| `pnpm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watch` |
| `pnpm run test:cov` | `jest --coverage` |
| `pnpm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `pnpm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/gemini/` | Controller, service y módulo |
| `src/gemini/use-cases/` | Una función por capacidad |
| `src/gemini/dtos/` | Entradas |
| `src/gemini/helpers/` | Subida de archivos a Gemini |

## Arquitectura

- Controller → Service → use-case → SDK `@google/genai`.
- Prefijo `api`; imágenes servidas desde `public/` (procesadas con sharp).

## Convenciones

- Un módulo por dominio: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`, `entities/`.
- Validación con `class-validator` y `ValidationPipe` global (`whitelist`).
- Recurso nuevo: `nest g res <nombre>` y registrar en `app.module.ts`.
- Capacidad nueva: DTO + use-case + método en service + endpoint.

## Precauciones

- Variables de entorno: `GEMINI_API_KEY`, `API_URL`, `PORT`. No versionar valores reales.

Más detalle en [README.md](./README.md).
