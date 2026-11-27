# VictorBrain2

VictorBrain2 é uma wiki pessoal cumulativa em Markdown, mantida pelo agente no VS Code. Ela separa fontes originais em `raw/` do conhecimento compilado em `wiki/`.

## Começo rápido

1. Coloque fontes originais em `raw/`.
2. Use linguagem natural no Copilot, por exemplo: "Ingerir esta fonte."
3. Comece a navegar por [wiki/index.md](wiki/index.md).
4. Revise alterações pelo diff do Git antes de criar commits.

Não invente fontes ou conhecimento na wiki. A wiki começa vazia de conhecimento temático até que o usuário forneça material.

## Estrutura

- `raw/`: fontes originais; conteúdo imutável pelo agente.
- `raw/ingested/`: fontes integradas, movidas automaticamente após ingestão concluída.
- `raw/assets/`: imagens e anexos locais associados às fontes.
- `wiki/`: conhecimento compilado.
- `wiki/sources/`: acompanhamento de fontes.
- `wiki/concepts/`: conceitos e métodos.
- `wiki/entities/`: pessoas, organizações, obras e entidades concretas.
- `wiki/topics/`: temas que agregam conceitos e entidades.
- `wiki/syntheses/`: sínteses integradoras.
- `wiki/research/`: pesquisas e investigações.
- `wiki/outputs/`: entregáveis duradouros.
- `wiki/_meta/`: esquema, convenções e manutenção.
- `wiki/log.md`: histórico cronológico das operações relevantes.

## Regras operacionais

O agente deve seguir [AGENTS.md](AGENTS.md). Detalhes estão em:

- [wiki/_meta/schema.md](wiki/_meta/schema.md)
- [wiki/_meta/conventions.md](wiki/_meta/conventions.md)
- [wiki/_meta/maintenance.md](wiki/_meta/maintenance.md)

As regras adicionais do Copilot estão em [.github/instructions/victorbrain.instructions.md](.github/instructions/victorbrain.instructions.md). O prompt reutilizável de ingestão está em [.github/prompts/ingerir-fonte.prompt.md](.github/prompts/ingerir-fonte.prompt.md).

## Workflows

- **Ingerir**: integrar uma fonte delimitada sem alterar seu conteúdo; ao concluir, movê-la para `raw/ingested/` e atualizar referências.
- **Consultar**: navegar progressivamente por índices e links.
- **Pesquisar**: usar fontes externas quando autorizado e registrá-las com rastreabilidade.
- **Sintetizar**: comparar páginas e fontes, separando fatos, interpretações e hipóteses.
- **Arquivar**: preservar apenas entregáveis e conhecimento com valor futuro.
- **Auditar**: localizar inconsistências e recomendar correções sem refatoração automática ampla.

## Git

Este workspace foi preparado para uso com Git como histórico. O agente não cria commits, pushes nem altera remotes sem autorização. Use `git status` para revisar arquivos e `git diff` para inspeção. Git pode recuperar mudanças locais; não substitui a preservação de `raw/`.

## Obsidian

A wiki pode ser aberta como vault do Obsidian ou o workspace completo pode ser aberto no Obsidian. Links relativos e Markdown devem funcionar sem plugins. Anexos podem ser colocados em `raw/assets/`. Plugins como Dataview ou Marp são opcionais e não são necessários para o VictorBrain2.

## Busca futura

Comece com índices, busca do VS Code e links internos. Considere ferramenta local adicional apenas se o volume fizer a busca textual deixar de ser suficiente, se a localização ficar consistentemente difícil ou se houver necessidade real de busca semântica. Este setup não instala ou pressupõe RAG, embeddings ou banco de dados.

## Exemplos naturais

- “Ingerir esta fonte.”
- “Processe os arquivos novos em raw.”
- “O que sabemos sobre este conceito?”
- “Compare estas duas ideias usando as fontes da wiki.”
- “Faça uma síntese deste tópico.”
- “Encontre páginas órfãs e links quebrados.”
- “Audite a wiki.”
- “Arquive este resultado na wiki.”
