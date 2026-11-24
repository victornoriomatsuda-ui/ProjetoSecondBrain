# Esquema das páginas

O esquema usa tipos flexíveis. Metadados são adicionados apenas quando úteis.

## Modelo geral

```yaml
---
tipo: conceito
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
aliases: []
tags: []
fontes: []
status: rascunho
---
```

Não preencher metadados desconhecidos. O campo `tipo` deve corresponder à área principal da página.

## Fonte

Local: `wiki/sources/`.

Registre identificação da fonte, localização em `raw/`, descrição, resumo factual, evidências, interpretação do agente, limites, relevância e relações.

Frontmatter sugerido: `tipo: fonte`, `fontes`, `status`, `criado`, `atualizado`.

## Conceito

Local: `wiki/concepts/`.

Defina o conceito, contexto, distinções, exemplos, relações, incertezas e fontes.

## Entidade

Local: `wiki/entities/`.

Identifique o tipo de entidade, contexto relevante, atributos sustentados por fontes, relações e lacunas.

## Tópico

Local: `wiki/topics/`.

Use o tópico como ponto de entrada temático, não como resumo redundante. Liste conceitos, entidades, fontes e sínteses relacionadas.

## Síntese

Local: `wiki/syntheses/`.

Indique pergunta, fontes consideradas, convergências, divergências, interpretação, conclusão provisória e lacunas.

## Pesquisa

Local: `wiki/research/`.

Registre pergunta, método, critérios de busca, achados, fontes, limites e próximos passos.

## Output

Local: `wiki/outputs/`.

Descreva finalidade, público ou uso, síntese usada, fontes e data. Outputs não substituem páginas temáticas.

## Regras comuns

- Título claro.
- Contexto suficiente.
- Separação entre fato, interpretação, hipótese e opinião.
- Referências a fontes locais ou externas.
- Links internos relevantes.
- Lacunas e incertezas importantes.
- Seção de relações quando adiciona navegação.
- Status explícito quando houver rascunho ou revisão.
