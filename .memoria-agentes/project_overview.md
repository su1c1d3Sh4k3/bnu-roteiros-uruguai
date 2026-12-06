---
name: BNU Roteiros Uruguai - Project Overview
description: React app para "Brasileiros no Uruguai" - planner de roteiros com painel admin completo e assistente IA Rodrigo
type: project
---

Single-file React JSX app (~2261 linhas) para "Brasileiros no Uruguai" (BNU), agência de turismo. Migrado para full-stack com painel admin implementado.

**Why:** Automatiza planejamento de viagens ao Uruguai com wizard, IA (Rodrigo), e painel admin para gestão de produtos.

**How to apply:**
- Frontend: React 19 + Vite + TypeScript + React Router 7 + Supabase JS, em `frontend/`
- Backend: Supabase (Auth, PostgreSQL, Edge Functions Deno)
- IA: Edge Functions usando OpenAI GPT-4.1 (chat-assistant + generate-itinerary)
- Prompt do Rodrigo: editável via admin, salvo em `ai_prompt_config` (id=1), fallback para `_shared/knowledge.ts`
- API key: `OPENAI_API_KEY` em Supabase Secrets

**Auth (desde 2026-08-22):**
- Sem login de usuário: sessão anônima automática (Anonymous Sign-ins habilitado no Supabase, hosted + config.toml)
- Identidade do cliente = nome/whatsapp/email da etapa 1 do wizard (itinerary_answers)
- Recuperar roteiros em outro aparelho: RPC `claim_itineraries_by_contact` (migration 00021) — match por email exato ou últimos 8 dígitos do telefone, reatribui user_id
- /login e /register removidos das rotas; LoginPage/RegisterPage mantidos sem rota

**Painel Admin (/admin):**
- Login embutido na própria /admin (form no AdminRoute.tsx)
- Login: admin@oquefazernouruguai.com.br / Sayuri3004
- Requer `is_admin = true` na tabela `profiles` (setar via `SELECT public.set_admin('email')`)
- Tabs: Passeios, Cidades, Hotéis, Transfers, Prompt Rodrigo, Documentos IA
- Componentes: `frontend/src/components/admin/` (6 componentes)
- Página: `frontend/src/pages/AdminPage.tsx`
- Auth guard: `frontend/src/components/AdminRoute.tsx`

**Banco de Dados (14 migrations):**
- `profiles` + `is_admin` boolean (migration 00010)
- `tours` + `duration`, `private_pricing`, `link_url` (migration 00011)
- `hotel_prices` tabela nova com preços por cidade × estrelas (migration 00011)
- `transfers` tabela nova com preços por rota e grupo (migration 00012)
- `ai_prompt_config` tabela (migration 00013) — prompt editável do Rodrigo
- `ai_documents` tabela (migration 00013) — documentos de contexto para IA
- RLS para novas tabelas + função `public.is_admin()` (migration 00014)

**Supabase Storage necessário:**
- Bucket `tour-images` (público) — upload de fotos de passeios
- Bucket `ai-documents` (público) — upload de arquivos de contexto IA

**Para ativar admin:**
1. Criar usuário admin@oquefazernouruguai.com.br no Supabase Auth
2. Rodar: `SELECT public.set_admin('admin@oquefazernouruguai.com.br');` no SQL Editor
3. Criar buckets `tour-images` e `ai-documents` no Supabase Storage

**Edge Functions atualizadas:**
- `chat-assistant`: lê prompt do banco + documentos ativos; fallback para KNOWLEDGE
- `generate-itinerary`: lê prompt do banco; fallback para KNOWLEDGE
