---
name: fechar-sessao
description: Registra o log da sessão atual em "C01 Claude/03 Logs e Memoria". Use ao terminar uma sessão relevante ou quando o usuário disser "fechar sessão", "registrar sessão" ou "salvar log".
---

# Fechar sessão

Registre o que aconteceu nesta sessão para que a próxima sessão (sua ou de outra IA) consiga continuar sem perder contexto.

1. Crie o arquivo `C01 Claude/03 Logs e Memoria/AAAA-MM-DD-assunto.md` (data de hoje, assunto curto em minúsculas com hífens). Se já existir um log do mesmo dia e assunto, acrescente uma seção em vez de criar outro.
2. Use o modelo em `C01 Claude/06 Templates/log-sessao.md`. O frontmatter leva `autor: ia` e `tipo: log`.
3. Preencha apenas com fatos desta sessão:
   - **O que foi feito**: arquivos criados ou alterados, com `[[links]]`.
   - **Decisões**: o que foi decidido e por quê, em uma ou duas frases cada.
   - **Pendências**: o que ficou por fazer e quem faz (dono ou IA).
4. Se houve uma decisão duradoura, crie também uma nota em `C01 Claude/07 Decisoes`.
5. Se criou uma pasta ou hub novo, atualize o `INDEX.md`.
6. Não escreva nada fora de `C01 Claude`, exceto o `INDEX.md`.
7. Mostre ao usuário o caminho do log criado e as pendências em uma linha cada.
