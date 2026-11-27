---
tipo: conceito
criado: 2026-11-27
atualizado: 2026-11-27
aliases:
  - idempotency
tags:
  - apis
  - rest
  - pagamentos
  - confiabilidade
fontes:
  - ../sources/youtube-idempotencia-em-apis-rest.md
  - ../sources/meeting-notes-powered-by-transcription.md
status: rascunho
---

# Idempotência

## Definição

Idempotência é a propriedade de uma operação cujo resultado final não muda quando ela é executada repetidas vezes. Em termos práticos de API, repetir uma operação válida deve produzir o mesmo efeito no estado persistido que executar uma única vez.

## Contexto

O conceito é especialmente relevante em operações sujeitas a erros de rede, timeouts e respostas perdidas. Nessas situações, o cliente pode não saber se o servidor executou a operação e pode enviá-la novamente.

## Semântica em APIs REST

Os verbos HTTP possuem semânticas convencionais, mas não garantem idempotência por si próprios:

- `GET`: normalmente seguro e idempotente, mas uma implementação pode registrar efeitos colaterais.
- `POST`: normalmente usado para criar recursos e pode criar uma nova entidade a cada repetição.
- `PUT`: tende a ser idempotente quando substitui o estado conhecido da entidade com o mesmo payload.
- `PATCH`: depende da operação; substituições podem ser idempotentes, enquanto incrementos são cumulativos e não idempotentes.
- `DELETE`: tradicionalmente idempotente porque repetir a exclusão mantém o recurso removido, salvo efeitos adicionais definidos pela implementação.

Essa distinção também mostra que o uso real de um verbo pode divergir do padrão: equipes podem implementar operações de atualização ou exclusão com `POST`. A garantia efetiva deve ser determinada pela implementação.

## Operações financeiras

Pagamentos e transferências exigem deduplicação. Sem um identificador persistido da intenção original, retries podem criar cobranças ou transações duplicadas.

Estratégias registradas pela fonte:

- chave de idempotência única enviada pelo cliente;
- chave composta por valor, moeda, usuário, destino, tipo e janela temporal;
- sessão ou identificador de transação criado pelo servidor e devolvido ao cliente.

Uma chave não deve ser tratada apenas como um UUID aleatório: é necessário persistir o vínculo entre a chave, o estado da operação e a resposta reproduzível, além de definir seu período de retenção.

## Distinções

- Idempotência descreve o efeito final da repetição.
- Segurança HTTP descreve operações que não alteram o estado do servidor por definição.
- Retry é a tentativa de executar novamente uma operação após falha ou incerteza.
- Um incremento não é idempotente porque o estado cresce a cada aplicação.

## Incertezas

- Os limites de retenção de chaves de idempotência dependem dos requisitos da aplicação.
- A fonte não fornece um protocolo completo para recuperação da resposta original.
- Colisões de UUID são consideradas raras, mas a política para impedir ou tratar colisões não foi especificada.

## Relações

- Fontes:
  - [Meeting notes powered by transcription](../sources/meeting-notes-powered-by-transcription.md)
- Fonte: [YouTube: idempotência em APIs REST](../sources/youtube-idempotencia-em-apis-rest.md)
