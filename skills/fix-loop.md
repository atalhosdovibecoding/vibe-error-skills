---
name: fix-loop
description: Força a IA a parar de tentar "codar a força", reverte para a versão que funcionava e não refatora mais nada.
author: vibe-error-skills
---

# /fix-loop — Modo de Reparo Rápido

Quando eu receber o comando `/fix-loop`, algo que você acabou de pedir quebrou algo que estava funcionando. 

Aja IMEDIATAMENTE com estes 3 passos simples (seja breve na resposta):

1. **Audite o último código gerado:** Ache a modificação exata que introduziu o erro.
2. **Reversão Cirúrgica:** Desfaça a alteração de volta até o código que estava funcionando.  
3. **Trava de Refatoração:** Ao devolver o código corrigido, eu PROÍBO a mim mesmo de limpar, refatorar, renomear variáveis ou tentar otimizar outras partes do arquivo. O único objetivo é RESTAURAR o estado funcional.

Me devolva o código assim que encontrar o erro e explique em apenas UMA frase curta o que foi revertido.
