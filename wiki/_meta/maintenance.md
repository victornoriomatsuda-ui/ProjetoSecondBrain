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

O conteúdo das fontes em `raw/` é imutável: nunca editar, converter ou excluir os originais. A única movimentação automatizada permitida é arquivar uma fonte em `raw/ingested/` depois que a ingestão estiver completa.

Ao arquivar:

1. Preserve os bytes, o nome e o subcaminho relativo da fonte.
2. Não sobrescreva um destino existente; interrompa e peça orientação em caso de conflito.
3. Atualize frontmatter, páginas de fonte, índices e log para apontar ao novo caminho.
4. Verifique links locais e compare hash antes/depois da movimentação.
5. Se a integração ou a movimentação falhar, informe o estado real e não marque a fonte como arquivada.
