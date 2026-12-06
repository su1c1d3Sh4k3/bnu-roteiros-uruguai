---
name: Sempre fazer push após alterações
description: Usuário quer que eu sempre faça git push ao final de cada alteração, sem perguntar
type: feedback
---

Sempre fazer `git push origin main` ao final de cada alteração, sem perguntar "quer que eu faça o push?".

**Why:** O usuário quer deploy automático imediato (EasyPanel rebuilda no push) e não quer confirmar toda vez.

**How to apply:** Após qualquer commit, sempre fazer push automaticamente como parte do fluxo.
