# brain

Segundo cérebro em Markdown, feito para ser aberto no **Obsidian** e lido por **IAs**. A divisão central é: o que o dono pensa e escreve (zona `A`) fica separado do que a IA produz (zona `C`).

```
brain/
├── A00 Inbox · A01 Processamento · A02 Literatura
├── A03 Permanentes · A04 Topicos · A05 Daily Notes     ← só o dono escreve
├── B01 Projetos · B02 Areas · B03 Recursos · B04 Arquivo  ← organização PARA
├── C01 Claude/                                          ← a IA escreve aqui
│   └── 01 Outputs · 02 Skills e Comandos · 03 Logs e Memoria · 04 Projetos e Specs
│       05 Agentes · 06 Templates · 07 Decisoes · 08 Briefings e Bases
├── AGENTS.md  CLAUDE.md  GEMINI.md  .github/  .claude/  ← regras para as IAs
└── INDEX.md                                             ← mapa do vault
```

Mapa completo em [INDEX.md](INDEX.md). Regras para IAs em [AGENTS.md](AGENTS.md).

## Como usar

1. **Clonar:** `git clone https://github.com/dassaimj/brain` e, no Obsidian, *Abrir pasta como cofre* apontando para a pasta clonada.
2. **Sincronizar:** instale o plugin da comunidade *Obsidian Git* para fazer pull e push automáticos, ou use `git pull` e `git push` no terminal.
3. **Trabalhar com o Claude Code:** dentro da pasta, rode `claude`. Ele lê o `CLAUDE.md` (que importa o `AGENTS.md`) e respeita as permissões de `.claude/settings.json`.

## Como outras IAs acessam

Todas leem o `AGENTS.md` primeiro. O que muda é o caminho até o arquivo:

| Situação | Como |
|---|---|
| Agente de código local (Claude Code, Codex, Cursor, Gemini CLI) | Clonar o repositório e abrir a pasta. Cada um lê seu arquivo de instrução (`CLAUDE.md`, `GEMINI.md` ou `AGENTS.md`). |
| GitHub Copilot | Lê `.github/copilot-instructions.md`, que aponta para o `AGENTS.md`. |
| Chat com conector do GitHub (Claude, ChatGPT etc.) | Conectar a conta do GitHub e pedir para ler o repositório `dassaimj/brain`. |
| Chat sem conector | Enviar o link do arquivo bruto. Exemplo: `https://raw.githubusercontent.com/dassaimj/brain/main/AGENTS.md`. Isso só funciona enquanto o repositório for público. |

## Segurança

- Enquanto o repositório for **público**, tudo o que for commitado é público. Mantenha aqui apenas conteúdo que você aceita publicar.
- Para guardar notas reais, torne o repositório **privado**. As IAs continuam com acesso pelo conector do GitHub, por clone autenticado ou por token com permissão apenas neste repositório.
- Nunca commite senhas, tokens, chaves de API, documentos pessoais ou dados de clientes. O `.gitignore` já bloqueia `.env`, `*.pem` e `*.key`.
- As travas de `.claude/settings.json` valem para as ferramentas de edição do Claude Code. Não são uma barreira absoluta contra comandos de terminal, por isso a regra também está escrita no `AGENTS.md`.
