# Manutenção da wiki

## Auditoria

Uma auditoria deve verificar:

- links locais quebrados;
- páginas sem links de entrada;
- duplicatas ou conteúdo excessivamente semelhante;
- conflitos entre páginas;
- afirmações sem fonte ou referências insuficientes;
- metadados incompletos ou inválidos;
- páginas desatualizadas;
- conceitos ou entidades importantes ausentes;
- índices incompletos;
- nomenclatura irregular;
- oportunidades seguras de síntese.

Produza achados por severidade: crítica, alta, média e baixa. Indique evidência e correção recomendada. Corrija apenas problemas pequenos e reversíveis, ou altere amplamente apenas por solicitação.

## Refatoração

Antes de reorganizar:

1. Entender impacto e dependências.
2. Preservar conteúdo e referências.
3. Evitar renomeações em massa.
4. Atualizar links e índices.
5. Registrar mudança relevante no log.

Não excluir páginas apenas por parecerem redundantes sem comparar conteúdo e preservar informação única.

## Índices

Cada diretório de conhecimento possui `index.md` e `README.md`, exceto áreas de implementação de arquivos auxiliares. Ao criar, mover ou renomear página:

- atualizar o índice da área;
- avaliar `wiki/index.md`;
- atualizar backlinks relevantes;
- atualizar frontmatter e log quando significativo.

Mudanças cosméticas não exigem entradas no log.

## Log

Registre em `wiki/log.md` ingestões, sínteses, outputs, auditorias relevantes, configurações e refatorações significativas.

Formato:

```md
## [AAAA-MM-DD] tipo | Título
- Fonte:
- Resumo da operação:
- Páginas criadas/atualizadas:
- Pendências:
```

Não registrar dados sensíveis nem transcrever conversas irrelevantes.

## Preservação de raw

Antes e depois de modificações, confirme que `raw/` não foi alterado pelo agente. Não renomeie nem converta arquivos originais.
