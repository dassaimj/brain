# Índice do vault

Mapa das pastas. IAs: leiam o [AGENTS.md](AGENTS.md) antes de qualquer coisa.

## A — Fluxo do dono (só o dono escreve)

| Pasta | Para que serve |
|---|---|
| `A00 Inbox` | Entrada. Tudo cai aqui sem organização. |
| `A01 Processamento` | Material que o dono vai ler e estudar. |
| `A02 Literatura` | Anotações do dono sobre o que estudou, com as próprias palavras. |
| `A03 Permanentes` | Notas autorais (Zettelkasten). |
| `A04 Topicos` | Notas-índice (hubs) por assunto, para ligar notas entre si. |
| `A05 Daily Notes` | Pensamentos e registros do dia. |

## B — Organização por uso (método PARA)

| Pasta | Para que serve |
|---|---|
| `B01 Projetos` | Trabalhos com começo, meio e fim. Uma subpasta por projeto. |
| `B02 Areas` | Responsabilidades contínuas, sem data final. |
| `B03 Recursos` | Material de referência por tema. |
| `B04 Arquivo` | Itens concluídos ou inativos. |

## C — Zona da IA (a IA escreve com autonomia)

| Pasta | Para que serve |
|---|---|
| `C01 Claude/01 Outputs` | Planos, transcrições e entregas feitas pela IA. |
| `C01 Claude/02 Skills e Comandos` | Descrição das skills e comandos reutilizáveis. |
| `C01 Claude/03 Logs e Memoria` | Log de cada sessão. É a memória entre sessões. |
| `C01 Claude/04 Projetos e Specs` | Planos de implementação e especificações. |
| `C01 Claude/05 Agentes` | Referências, frameworks e processos usados por agentes. |
| `C01 Claude/06 Templates` | Modelos de nota e referências para a IA. |
| `C01 Claude/07 Decisoes` | Decisões importantes e histórico. |
| `C01 Claude/08 Briefings e Bases` | Briefings e bases de dados para consulta rápida. |
| `C01 Claude/09 Registros` | Ideias, ditados, fichamentos e anotações de cursos registrados pela IA (material bruto). |

## Arquivos de instrução para IAs

| Arquivo | Quem lê |
|---|---|
| `AGENTS.md` | Regras gerais, lidas por praticamente qualquer agente de código. |
| `CLAUDE.md` | Claude Code (importa o `AGENTS.md`). |
| `GEMINI.md` | Gemini CLI (importa o `AGENTS.md`). |
| `.github/copilot-instructions.md` | GitHub Copilot. |
| `.claude/settings.json` | Permissões do Claude Code (onde pode editar). |
| `.claude/skills/` | Skills do Claude Code versionadas aqui. |

## Hubs ativos

_Nenhum ainda. A IA pode listar aqui os hubs de `A04 Topicos` conforme o dono os criar._
