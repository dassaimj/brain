---
name: registrar
description: Registra em "C01 Claude/09 Registros" uma ideia, ditado, fichamento de livro ou anotação de curso que o usuário passar. Use quando ele disser "registre", "anote isso", "fichamento", "salve essa ideia" ou colar texto de livro ou curso para guardar.
---

# Registrar

Guarde o que o usuário passou como **registro bruto**, sem alterar nada fora de `C01 Claude`.

1. Identifique a origem: `ideia`, `ditado`, `livro` ou `curso`. Se não estiver claro, pergunte em uma linha.
2. Use o modelo correspondente em `C01 Claude/06 Templates` (`registro-ideia.md`, `registro-livro.md` ou `registro-curso.md`).
3. Salve em `C01 Claude/09 Registros/<Ideias|Ditados|Livros|Cursos>/AAAA-MM-DD-assunto.md`, criando a subpasta se faltar.
4. Frontmatter: `autor: ia`, `tipo: registro`, `status: bruto`, `criado` com a data de hoje, `fonte` quando houver.
5. Seja fiel ao que o usuário disse ou colou. Não invente, não complete lacunas e não opine. Se complementar algo com conhecimento próprio, marque `[IA]` e diga que não foi verificado.
6. Não escreva em `A00`–`A05` nem em `B01`–`B04`.
7. Responda com o caminho do arquivo criado e lembre, em uma linha, que o registro é bruto e deve ser reescrito pelo dono para virar nota.
