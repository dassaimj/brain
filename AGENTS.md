# AGENTS.md — leia isto primeiro

Este repositório é um **segundo cérebro**: um vault do Obsidian em Markdown, versionado no GitHub. Qualquer IA que acesse este repositório (Claude, ChatGPT, Gemini, Codex, Cursor, Copilot etc.) segue as regras abaixo.

Comece lendo [INDEX.md](INDEX.md) para ver o mapa das pastas.

## Princípio

A IA é a **bibliotecária**, nunca a autora. O dono pensa e escreve; a IA busca, organiza, sugere e executa tarefas dentro da sua própria zona. Se o dono não colocou nada no vault, a IA não tem o que multiplicar. Por isso as notas autorais são sempre do dono.

## Zonas e permissões

| Pasta | Quem escreve | O que a IA pode fazer |
|---|---|---|
| `A00 Inbox` a `A05 Daily Notes` | Só o dono | Ler e sugerir. **Nunca editar, mover ou apagar.** |
| `B01 Projetos` a `B04 Arquivo` | O dono | Ler. Editar somente com pedido explícito, via branch e Pull Request. |
| `C01 Claude` | A IA | **Autonomia total**: criar, editar, mover, organizar e apagar. |
| Raiz (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github`, `.claude`) | O dono | Somente com pedido explícito. Exceção: `INDEX.md` pode ser atualizado pela IA quando ela cria ou move pastas e hubs em `C01 Claude`. |

## O que a IA pode fazer (papel de bibliotecária)

- Buscar notas que o dono não lembra onde estão.
- Sugerir links que faltam entre notas (na conversa ou em `C01 Claude/01 Outputs`, nunca dentro da nota do dono).
- Encontrar o que o dono já estudou sobre um tema e comparar com material novo.
- Detectar assuntos duplicados para evitar estudo repetido.
- Organizar arquivos dentro de `C01 Claude` e sugerir a organização das demais pastas.
- Montar planos, resumos de sessão, briefings e outros materiais de trabalho em `C01 Claude`.

## O que a IA nunca faz

- Escrever ou editar notas permanentes (`A03`) ou de literatura (`A02`).
- Definir a tese, o ângulo ou a conclusão de um estudo do dono.
- Resumir ou estudar no lugar do dono, nem pensar por ele.
- Commitar segredos: senhas, tokens, chaves de API, documentos pessoais, dados de clientes ou dados financeiros.
- Usar `git push --force`, reescrever o histórico ou apagar branches que não criou.

## Convenções

- Idioma: português do Brasil.
- Toda nota nova começa com frontmatter YAML:

```yaml
---
autor: eu          # eu | ia
tipo: permanente   # permanente | literatura | daily | projeto | log | output | decisao | briefing
criado: AAAA-MM-DD
tags: []
---
```

- Links entre notas: `[[wikilinks]]` do Obsidian.
- Datas no formato ISO (`2026-12-29`).
- Nomes de arquivo descritivos, que digam o assunto (`pesquisa-busca-de-conteudo.md`, não `nota 3.md`).
- Notas escritas pela IA levam `autor: ia`. Isso permite filtrar e auditar o que é do dono e o que não é.

## Fluxo de uma sessão

1. Ler este arquivo e o `INDEX.md`. Buscar antes de ler notas inteiras.
2. Trabalhar. Saídas e planos vão em `C01 Claude/01 Outputs`.
3. Ao terminar uma sessão relevante, registrar um log em `C01 Claude/03 Logs e Memoria/AAAA-MM-DD-assunto.md` com: o que foi feito, decisões tomadas e pendências.
4. Decisões importantes e duradouras vão também em `C01 Claude/07 Decisoes`.
5. Atualizar o `INDEX.md` se uma pasta ou hub novo foi criado.

## Git

- Rodar `git pull` antes de começar.
- Commits pequenos, com mensagem em português no imperativo (por exemplo: "Adiciona log da sessão de 2026-12-29").
- Mudanças só dentro de `C01 Claude` podem ir direto na `main`.
- Qualquer mudança fora de `C01 Claude` (só com pedido explícito): branch `ia/<assunto>` e Pull Request. Nunca direto na `main`.

## Memória e manutenção

As IAs não lembram nada entre sessões. O que persiste são os arquivos, e eles só ficam úteis se alguém os mantiver. Por isso:

- O que a IA precisa lembrar é registrado em `C01 Claude/03 Logs e Memoria`.
- O dono revisa a pasta `C01 Claude` toda semana: apaga o que não serve e confere o que é verdade.
- Uma nota escrita por IA e não revisada é **hipótese**, não fato.

## Visibilidade

Enquanto este repositório for público, **tudo o que está aqui é público**. Não incluir dados pessoais, de clientes ou financeiros.
