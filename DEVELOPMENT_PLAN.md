# PdfBrasil – Sessão Codex (Passo a Passo)

## Visão Geral
- Produto: automação de PDF fiscal (NF-e/NFSe/SPED) com assinatura ICP-Brasil.
- Repositório base: `boilerplates/apptension-saas`.
- Objetivo sessão: executar tarefas sequenciais até entregar MVP pronto para beta.

## Fase 0 – Preparação Ambiente
1. `pnpm install` no boilerplate.
2. Copiar `.env.example` → `.env` (raiz) e preencher variáveis comuns.
3. Subir dependências locais: `docker compose -f docker-compose.local.yml up -d` (Postgres, Redis, MinIO, Mailhog).
4. Rodar migrations iniciais `pnpm nx prisma migrate dev` (ajustar após schema customizado).
5. Confirmar apps sobem: `pnpm nx serve web` (frontend) e `pnpm nx serve api` (backend).
   - Esperado: dashboards default funcionando em `http://localhost:3000`.

## Fase 1 – Internacionalização & Branding
- Ajustar texto padrão para pt-BR (web & api).
- Configurar Tailwind theme com cores PdfBrasil.
- Remover módulos não usados (ex.: features demo) mantendo auth/billing base.
- Validar: login/registro funcionando, navbar brand `PdfBrasil`.

## Fase 2 – Schema & Domínio
1. Editar `packages/database/prisma/schema.prisma` adicionando:
   - `Tenant`, `TenantSettings`, `Document`, `ConversionJob`, `Template`, `Certificate`.
2. Rodar migrations (`pnpm nx prisma migrate dev`) e atualizar seeding (`packages/database/prisma/seed.ts`).
3. Implementar guard multi-tenant (carrega tenant por subdomínio/slug).
- Esperado: entidades acessíveis via Prisma Studio com seeds (planos, templates demo).

## Fase 3 – Backend PDF
1. Criar módulo `apps/api/src/modules/pdfbrasil` com serviços:
   - `DocumentsService`: valida upload, cria `ConversionJob`.
   - `TemplatesService`: CRUD templates.
   - `CertificatesService`: upload `.pfx`, criptografar (libsodium).
   - `StatsService`: métricas uso.
2. Endpoints REST (ver BACKLOG): `/pdfbrasil/documents`, `/templates`, `/stats`, `/webhooks`.
3. Integrar storage S3/MinIO (`@aws-sdk/client-s3`).
4. Configurar BullMQ queue `pdfbrasil:conversion` (Redis).
- Testes unitários (Jest) cobrindo serviços com banco real (seed de teste).

## Fase 4 – Worker Conversão
1. Criar app `workers/pdfbrasil-converter`.
2. Workflow job:
   - Download XML/HTML.
   - Parse (biblioteca fiscal) → gerar DTO.
   - Render HTML template (Handlebars/React Email).
   - Enviar para Gotenberg (Docker) -> obter PDF.
   - Assinar via OpenSSL + certificado do tenant.
   - Upload PDF (S3/MinIO) + atualizar status job.
3. Registrar métricas (Bull Board) e logs estruturados.
- Esperado: rodando `pnpm nx serve pdfbrasil-converter` processa job de teste e salva PDF assinado.

## Fase 5 – Frontend Dashboard
1. Criar rotas Next.js em `apps/web/app/(pdfbrasil)`:
   - `/dashboard/pdfbrasil`: overview consumo, jobs recentes.
   - `/dashboard/pdfbrasil/upload`: drag-and-drop, progresso job.
   - `/dashboard/pdfbrasil/templates`: lista, duplicar, editar.
   - `/dashboard/pdfbrasil/settings`: certificado, webhooks, limites.
2. Consumir API via React Query; mostrar status em tempo real (SSE/polling).
3. Integrar Stripe Customer Portal para upgrade.
- Teste: fluxo manual faz upload XML demo e baixa PDF pronto.

## Fase 6 – Segurança & Compliance
- Criptografar certificados (libsodium sealed box) e guardar chave mestra via env.
- Mask logs (ocultar chaves, CNPJ).
- Consentimento LGPD (banner e registro em `TenantSettings`).
- Retenção: job cron (Bull) para expirar documentos > X dias (configurável).

## Fase 7 – Observabilidade & Deploy
- Integrar Sentry/Otel (boilerplate já inclui base).
- Criar workflows GitHub Actions (lint/test/build, deploy Fly).
- Preparar `fly.toml` (api/web/worker) + `fly secrets set` (STRIPE, S3, REDIS_URL, etc.).
- Smoke test em ambiente Fly (dev) usando dados reais de seed (sem mocks).

## Entregáveis Esperados
- Aplicação web (Next.js) com dashboard e upload funcional.
- API (NestJS) com endpoints protegidos e jobs BullMQ em operação.
- Worker conversão rodando e assinando PDFs.
- Stripe integrado (planos) e logs/observabilidade ativos.
- Documentação completa (README, BACKLOG, este plano) mantida atualizada.

## Notas Importantes
- Não usar mocks de dados; seeds reais em Postgres para testes.
- Certificados .pfx de desenvolvimento: mantenha fora do repositório (usar storage seguro).
- Sempre rodar `pnpm test` (API + web + worker) antes de merge/deploy.
