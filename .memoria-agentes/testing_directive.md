---
name: Diretriz Principal - Testes Obrigatórios
description: TODAS as alterações devem ser testadas de ponta a ponta antes de finalizar. Sem exceções.
type: directive
priority: highest
---

**DIRETRIZ PRINCIPAL (sem exceções):**

Antes de finalizar QUALQUER alteração, OBRIGATORIAMENTE:
1. Testar de ponta a ponta o fluxo impactado
2. Validar que nada foi quebrado com as mudanças
3. Só considerar a tarefa concluída após confirmação de que tudo funciona

**Como aplicar:**
- Após cada correção, rodar build (`npm run build` ou equivalente) para garantir zero erros
- Verificar lógica do código alterado e seus dependentes
- Testar fluxos completos que passam pelo código modificado
- Nunca fazer commit/push antes de validar tudo
- Se um teste falhar, corrigir antes de prosseguir
