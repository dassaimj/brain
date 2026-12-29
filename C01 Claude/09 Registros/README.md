# 09 Registros

Captura feita pela IA a pedido do dono: ideias, ditados, fichamentos de livros e anotações de cursos.

**Todo registro é material bruto.** Leva `autor: ia`, `tipo: registro` e `status: bruto`. Só vira conhecimento do dono depois de reescrito por ele.

## Como a IA registra

- Um arquivo por registro: `AAAA-MM-DD-assunto.md`, dentro de `Ideias/`, `Ditados/`, `Livros/` ou `Cursos/` (a IA cria a subpasta quando precisar).
- Fiel ao que o dono disse, colou ou indicou. Sem inventar, sem completar lacunas, sem opinar.
- Complemento com conhecimento próprio da IA vai marcado com `[IA]` e sem verificação.
- Usa os modelos `registro-*.md` de `06 Templates`.

## Como o dono transfere para o vault (A02 e A03)

Nunca se move nem se copia o arquivo. O dono **reescreve** como nota nova.

1. Abra o registro e a nota nova lado a lado (no Obsidian, arraste a aba para dividir a tela).
2. Leia o registro e escreva a nota nova **sem copiar e colar**, com as suas palavras. Fichamento de livro ou anotação de curso vai para `A02 Literatura`. Ideia ou conclusão sua vai para `A03 Permanentes`.
3. Na nota nova, preencha `registro:` no frontmatter com o link do registro de origem.
4. Ligue a nota a outras notas e ao hub do assunto em `A04 Topicos`.
5. No registro, mude para `status: migrado` e preencha `migrado-para: [[nota nova]]`.
6. Registro que não valer a pena: `status: descartado` ou apague.

Teste de qualidade: se você não consegue explicar a nota sem olhar o registro, ela ainda não está pronta.

## Revisão semanal

Registros com `status: bruto` há mais de 30 dias: migrar ou descartar. A IA pode listá-los (busca por `status: bruto`), mas quem decide é o dono.
