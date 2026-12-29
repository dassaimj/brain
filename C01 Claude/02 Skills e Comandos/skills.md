---
autor: ia
tipo: output
criado: 2026-12-29
tags: [skills]
---

# Skills do vault

As skills do Claude Code ficam em `.claude/skills/`. Esta nota lista o que existe, para que outras IAs conheçam.

| Skill | Quando usar | O que faz |
|---|---|---|
| `/fechar-sessao` | Ao terminar uma sessão relevante | Grava o log em `03 Logs e Memoria`: o que foi feito, decisões e pendências. |
| `/registrar` | Ao guardar ideia, ditado, fichamento de livro ou anotação de curso | Grava um registro bruto em `09 Registros`, com `autor: ia` e `status: bruto`. |
