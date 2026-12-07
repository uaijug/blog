---
id: post-001
title: Como publicar um artigo no blog do UaiJUG
slug: como-publicar-no-blog-uaijug
author: equipe-uaijug
summary: Passo a passo para escrever e publicar um artigo na nova plataforma, usando apenas um arquivo Markdown.
category: Notícias da comunidade
tags: [Blog, Markdown, Comunidade]
series: Community News
publishedAt: 2026-12-02
status: PUBLISHED
seo:
  description: Guia para criar artigos no blog do UaiJUG com Markdown, sem alterar código.
---
O blog do UaiJUG é feito de arquivos Markdown. Para publicar, basta adicionar um arquivo em `content/blog`. Nenhum componente React precisa ser alterado.

## Passo a passo

1. Crie um arquivo `content/blog/meu-artigo.md`.
2. Preencha o cabeçalho (front matter) com os campos obrigatórios.
3. Escreva o texto em Markdown.
4. Defina `status: PUBLISHED` quando o texto estiver pronto.

## Exemplo de cabeçalho

```yaml
id: post-010
title: Meu primeiro artigo
slug: meu-primeiro-artigo
author: equipe-uaijug
summary: Um resumo curto, com até 300 caracteres.
category: Java
tags: [Java, Records]
publishedAt: 2027-02-10
status: DRAFT
```

## Exemplo de código

Blocos de código recebem destaque de sintaxe e um botão para copiar:

```java
public record Evento(String nome, int mes) {
    public String descricao() {
        return nome + " — mês " + mes;
    }
}
```

## Rascunhos

Artigos com `status: DRAFT` não aparecem no site, na busca, no RSS nem no sitemap. Use esse estado enquanto revisa o texto.

## Validação

Se algum campo estiver incorreto, o build falha com uma mensagem indicando o arquivo e o campo. Isso evita publicar conteúdo com erro.
