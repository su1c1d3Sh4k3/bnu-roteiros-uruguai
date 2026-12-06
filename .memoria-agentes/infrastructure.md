---
name: Infraestrutura - BNU Roteiros Uruguai
description: Hospedagem, deploy pipeline e configuração de produção do projeto BNU
type: reference
---

**Hospedagem:** VPS com EasyPanel
**Deploy:** EasyPanel conectado ao GitHub (su1c1d3Sh4k3/bnu-roteiros-uruguai)
**Trigger:** Push/merge na branch main → EasyPanel rebuilda o container automaticamente
**Build:** Dockerfile em `frontend/Dockerfile` (multi-stage: Node build + nginx serve)
**CI/CD:** Não há GitHub Actions — o EasyPanel faz o papel do pipeline diretamente

**Como funciona o deploy:**
1. Commit + push para main (ou merge de PR)
2. EasyPanel detecta o push via webhook do GitHub
3. EasyPanel clona o repo, roda `docker build` com os ARGs de env vars configurados no painel
4. Sobe o novo container (nginx na porta 80)

**Variáveis de ambiente configuradas no EasyPanel:**
- VITE_SUPABASE_URL
- VITE_SUPABASE_ANON_KEY

**Repo:** https://github.com/su1c1d3Sh4k3/bnu-roteiros-uruguai
**Branch de produção:** main
