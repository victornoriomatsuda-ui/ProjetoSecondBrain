# Convenções da wiki

## Idioma e nomes

- Português do Brasil para explicação e nomenclatura.
- Nomes técnicos, comandos e termos ingleses preservados quando convencionais.
- Arquivos em `kebab-case.md`.
- Títulos em português, a menos que um nome próprio já exista em outro idioma.
- Evitar siglas não explicadas.

## Markdown

- Um H1 por página, seguido de seções breves.
- Listas para navegação e procedimentos.
- Tabelas apenas quando facilitarem comparação.
- Blocos YAML apenas quando houver campos efetivamente utilizados.
- Mermaid ou Marp somente em outputs ou páginas onde agreguem valor.

## Links

- Preferir links relativos, por exemplo `[Esquema](../_meta/schema.md)`.
- Usar caminhos existentes e verificar destinos.
- Não criar links para páginas inexistentes sem indicar claramente que são pendências.
- Avaliar backlinks ao criar ou renomear páginas.
- Não criar links mecânicos ou excessivos.
- Nomear o texto do link por sua finalidade, não apenas pela URL ou nome bruto do arquivo.

## Fontes e citações

- Referenciar páginas locais de fonte ou caminhos em `raw/`.
- Para fontes externas, registrar autor, título, data, URL e data de acesso quando disponível.
- Distinguir citação direta de paráfrase e de interpretação.
- Não copiar conteúdo longo de terceiros.
- Quando uma fonte for incompleta, declarar o limite.

## Conflitos e incerteza

- Preservar alegações divergentes e suas referências.
- Não apagar nuances para criar consenso artificial.
- Usar linguagem proporcional à evidência.
- Registrar lacunas em vez de preencher com suposição.

## Frontmatter

Use somente campos reais:

- `tipo`
- `criado`
- `atualizado`
- `aliases`
- `tags`
- `fontes`
- `status`

Não inventar datas, autores ou referências.
