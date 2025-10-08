# PdfBrasil – Backlog MVP

## Preparação
- [ ] Ler `boilerplates/apptension-saas/README.md` e ajustar `.env.example` para contexto local.
- [ ] Configurar pnpm (`corepack enable`) e instalar dependências.
- [ ] Definir arquivos `.env.local` (web/api) com placeholders (`POSTGRES_URL`, `REDIS_URL`, `STRIPE_KEYS`).
- [ ] Configurar Docker Compose local (Postgres, Redis, MinIO, Gotenberg).

## Domínio & Banco
- [ ] Estender schema Prisma: `tenants`, `tenant_settings`, `documents`, `conversion_jobs`, `templates`, `certificates`.
- [ ] Criar migrations e seeds (planos padrão, templates exemplo).
- [ ] Implementar guard multi-tenant (contexto por subdomínio/slug).

## Backend (NestJS)
- [ ] Criar módulo `pdfbrasil` com submódulos `documents`, `templates`, `icp`, `stats`.
- [ ] Endpoints REST:
  - `POST /pdfbrasil/documents` (upload XML/HTML)
  - `GET /pdfbrasil/documents/:id`
  - `GET /pdfbrasil/documents` (paginação + filtros)
  - `POST /pdfbrasil/templates`
  - `GET /pdfbrasil/templates`
  - `POST /pdfbrasil/webhooks/conversion`
  - `GET /pdfbrasil/stats`
- [ ] Implementar serviço `ConversionQueueService` (BullMQ) e produtor de jobs.
- [ ] Criar integração ICP (armazenar certificado, validar senha, assinar PDF via OpenSSL).
- [ ] Implementar storage S3/MinIO (upload/download PDF).
- [ ] Testes unitários (Jest) para serviços principais e validação XML.

## Worker
- [ ] Criar app `workers/pdfbrasil-converter` (Nest Factory Standalone).
- [ ] Workflow job: obter documento → parse template → renderizar HTML → chamar Gotenberg → assinar → salvar PDF → atualizar status.
- [ ] Log estruturado (pino) + métricas (Bull board).

## Frontend
- [ ] Configurar rota base `/dashboard/pdfbrasil`.
- [ ] Páginas:
  - Upload manual (arrastar soltar, status job em tempo real via SSE/polling).
  - Histórico documentos (lista, filtros, download).
  - Templates (listar, duplicar, editar YAML/JSON + preview).
  - Configurações: certificado ICP, limites, webhooks, retenção.
- [ ] Componentes compartilhados (cards consumo, table, status badges).
- [ ] Integração com Stripe Customer Portal (upgrade plano).
- [ ] Playwright tests (fluxo upload → download PDF).

## Segurança & LGPD
- [ ] Criptografar certificados (libsodium sealed box / AWS KMS placeholder).
- [ ] Mascarar dados sensíveis nos logs.
- [ ] Registrar consentimento em `tenant_settings` + mostrar banner informativo.
- [ ] Configurar política de retenção (cron job para expirar documentos se necessário).

## DevOps
- [ ] Atualizar GitHub Actions: lint/test/build para web/api/workers.
- [ ] Criar workflow deploy (build Docker images, push registry, trigger infra).
- [ ] Definir infraestrutura barata: Fly.io/Railway ou DO droplet (ver sessão geral).
- [ ] Documentar passos de deploy em `projects/pdfbrasil/DEPLOY.md` (pendente).

## Pós-MVP
- [ ] Suporte SPED ECF (templates extras).
- [ ] Integração Domínio/Alterdata (webhook).
- [ ] White-label (subdomínios custom, logo).
- [ ] Auditoria avançada (logs exportáveis, SIEM).
