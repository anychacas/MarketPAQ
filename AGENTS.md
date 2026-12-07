# MarketPAQ — N3 (AGENTS.md)

MarketPAQ es un marketplace de add-ons, scripts e integraciones para CONTPAQi y SoftRestaurant. El frontend es una SPA de React con Vite; el backend usa Fastify, Prisma y PostgreSQL.

**Rama de integración:** `main`, rama predeterminada de GitHub. Los cambios se integran mediante pull request.

## Compilación y ejecución

| Directorio | Propósito | Comandos | Verificación |
| --- | --- | --- | --- |
| Raíz | Instalar dependencias | `npm ci` | No verificado |
| Raíz | Desarrollo, compilación y vista previa del frontend | `npm run dev`, `npm run build`, `npm run preview` | No verificados |
| Raíz | Análisis estático del frontend | `npm run lint`, `npm run lint:fix`, `npm run typecheck` | No verificados |
| Raíz | Iniciar, detener o eliminar también el volumen de la base de desarrollo, respectivamente | `npm run dev:db`, `npm run dev:db:down`, `npm run dev:db:reset` | No verificados |
| Raíz | Ejecutar el backend o cargar datos de demostración | `npm run dev:backend`, `npm run dev:seed` | No verificados |
| Raíz | Iniciar PostgreSQL y el backend en contenedores de desarrollo | `docker compose -f docker-compose.dev.yml --profile backend up -d` | No verificado |
| `backend/` | Instalar dependencias | `npm ci` | No verificado |
| `backend/` | Desarrollo, compilación y ejecución del backend compilado | `npm run dev`, `npm run build`, `npm run start` | No verificados |
| `backend/` | Verificar tipos del backend y del seed, o solo del seed | `npm run typecheck`, `npm run typecheck:seed` | No verificados |
| `backend/` | Generar el cliente Prisma, migrar y cargar datos de demostración | `npm run db:generate`, `npm run db:migrate:dev`, `npm run db:migrate:deploy`, `npm run db:seed` | No verificados |

## Pruebas

No hay una suite de pruebas automatizadas ni un script `test` declarado en los paquetes. El repositorio contiene pruebas de humo y comprobaciones puntuales:

| Comprobación | Comandos | Verificación |
| --- | --- | --- |
| Disponibilidad y configuración del backend local | `curl http://127.0.0.1:3000/api/health`, `curl http://127.0.0.1:3000/api/v1/config` | No verificados |
| Enrutamiento con Traefik (desde la raíz; apunta a producción si se omite la URL) | `bash scripts/check-routing.sh` | No verificado |
| Interpretación del cron en la hora local del servidor (desde la raíz) | `cd backend && npx tsx scripts/check-cron.ts` | No verificado |

## Rutas clave

- `src/`: aplicación React; páginas en `src/pages/`, rutas en `src/pages.config.js` y cliente HTTP en `src/api/client.js`.
- `backend/src/`: servidor Fastify. `backend/prisma/`: esquema, migraciones y seed local.
- `scripts/`: comprobación de enrutamiento. `backend/scripts/`: utilidades del backend, incluida la comprobación de cron.
- `README.md`: guía principal y desarrollo local. `backend/README.md`: backend y pruebas de humo. `infra/backend/README.md`: infraestructura y despliegue.
- `docker-compose.dev.yml`: entorno de desarrollo. `infra/backend/docker-compose.yml`: infraestructura de producción.
- No editar a mano las dependencias instaladas (`node_modules/`, `backend/node_modules/`), los directorios de salida (`dist/`, `dist-ssr/`, `backend/dist/`) ni las cargas generadas en ejecución (`backend/uploads/`).

## Entorno de laboratorio y pruebas

- `marketpaq-dev`: entorno local de Docker Compose. `marketpaq-dev-postgres` aloja la base `marketpaq` para desarrollo y demostración; el seed carga datos ficticios.
- Perfil opcional `backend`: inicia `marketpaq-dev-backend` con recarga en caliente para desarrollo local.

## Idioma de los artefactos

La documentación principal está en español. El historial de commits mezcla español e inglés; la guía de contribución da un ejemplo en español.

## Excepciones documentadas

Ninguna.
