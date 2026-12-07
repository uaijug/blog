---
id: post-010
title: "Simplificando objetos de dados com records em Java"
slug: simplificando-objetos-com-records-em-java
author: equipe-uaijug
summary: "Aprenda como records podem reduzir código repetitivo e representar dados de eventos em uma aplicação Java."
category: Java
tags: [Java, Records]
publishedAt: 2027-02-10
status: DRAFT
---

## Introdução

Records permitem declarar classes voltadas à representação de dados com menos código repetitivo. Eles são úteis, por exemplo, na modelagem de objetos de transferência de dados.

## Um exemplo da comunidade

Imagine que precisamos representar um encontro do UaiJUG com seu nome e mês.

```java
public record Evento(String nome, int mes) {
    public String descricao() {
        return nome + " — mês " + mes;
    }
}
```

Podemos instanciar o record e acessar seus componentes:

```java
var evento = new Evento("Meetup UaiJUG", 2);
System.out.println(evento.nome());
System.out.println(evento.descricao());
```

O compilador fornece o construtor canônico, os métodos de acesso aos componentes e implementações de `equals`, `hashCode` e `toString`, quando não declarados explicitamente.

## Atenção ao uso

Records são superficialmente imutáveis: seus campos não podem ser reatribuídos, mas um componente que referencia um objeto mutável pode continuar sofrendo alterações. Ao modelar dados, considere a imutabilidade dos componentes.

## Conclusão

Records reduzem a necessidade de escrever código repetitivo em classes de dados. Use-os quando a identidade do objeto puder ser representada pelos próprios componentes.

## Referências

- [Java — Record Classes](https://docs.oracle.com/en/java/javase/21/language/records.html)
