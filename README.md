# PdfBrasil – Plano Técnico

## Resumo
- Objetivo: automatizar geração e assinatura de PDFs (NF-e/NFS-e/SPED) a partir de XML/HTML com compliance brasileiro.
- Base: `boilerplates/apptension-saas` (Next.js + NestJS + Prisma + PostgreSQL + Redis).
- Entrega MVP: upload/API → conversão PDF com templates fiscais → assinatura ICP-Brasil → dashboard consumo.

## Stack
- Frontend: Next.js (App Router), Tailwind, React Query.
- Backend: NestJS (REST), GraphQL desabilitado inicialmente.
- Banco: PostgreSQL (multi-tenant via Prisma schema).
- Filas/Jobs: BullMQ + Redis.
- Storage: Amazon S3 (prod) / MinIO (dev local).
- Conversão PDF: Gotenberg (Docker) + templates Handlebars/React Email.
- Assinatura Digital: integração certificado A1 (biblioteca OpenSSL via Node ou serviço externo).
- Observabilidade: OpenTelemetry → Grafana Loki/Tempo (posterior).

## Módulos Principais
1. **Tenants & Billing**: reaproveitar Stripe do boilerplate; adicionar campos CNPJ, certificado A1, limites.
2. **Documents Service**: upload XML/HTML, validação, metadata.
3. **Template Service**: templates NF-e, NFSe, relatórios; editor baseline.
4. **Conversion Worker**: pipeline parse → render → assinar → armazenar.
5. **API REST**: endpoints `/documents`, `/templates`, `/webhooks`, `/stats`.
6. **Dashboard**: consumo, histórico, download PDFs, status jobs.
7. **Audit & Security**: logs acesso, LGPD consentimento, criptografia certificados (libsodium/KMS).

## Integrations
- Stripe (billing + planos Freemium/Pro/Business).
- ICP-Brasil A1: armazenamento seguro (.pfx) + senha tenant.
- Opcional: e-mail transactional (SES ou Postmark) para notificações.

## Estrutura Pastas
- `apps/web/app/(pdfbrasil)`
- `apps/api/src/modules/pdfbrasil`
- `workers/pdfbrasil-converter`
- `libs/pdfbrasil/*`
- `infra/pdfbrasil/*` (terraform/helm futuros).

## Considerações LGPD
- Registro consentimento upload.
- Criptografia certificados (armazenar chave em `AWS KMS` ou libsodium).
- Logs anonimizados (mascarar CNPJ/CPF).
- Política retenção documentos configurável por tenant.

## Roadmap (alto nível)
1. Adaptar boilerplate (i18n pt-BR, remover features não usadas).
2. Modelagem Prisma multi-tenant + migrations.
3. Implementar upload API e fila conversão.
4. Integrar Gotenberg e assinatura digital.
5. Construir dashboard (upload manual, consumo, download).
6. Harden security + observabilidade.
7. Preparar deploy (docker compose dev, pipeline GitHub Actions).

Veja `BACKLOG.md` para tarefas detalhadas.
