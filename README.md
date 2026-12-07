<div align="center">

# ☕ UaiJUG Blog

**Conhecimento compartilhado. Comunidade fortalecida.**

Blog colaborativo do UaiJUG — Java User Group do Triângulo Mineiro.

[Repositório](https://github.com/uaijug/blog) · [Criar fork](https://github.com/uaijug/blog/fork) · [Pull Requests](https://github.com/uaijug/blog/pulls) · [Meetup](https://www.meetup.com/uaijug-meetup/)

</div>

---

## 👋 Bem-vindo!

O blog do UaiJUG é um espaço para estudantes, desenvolvedores, professores, arquitetos e demais entusiastas de tecnologia compartilharem conhecimento.

Você não precisa conhecer React ou alterar a aplicação para contribuir. Basta adicionar um arquivo Markdown à pasta `content/blog/`.

São bem-vindos artigos sobre Java, Spring, arquitetura, cloud, DevOps, segurança, inteligência artificial, bancos de dados, testes e carreira.

## 🔄 Fluxo de contribuição

```mermaid
flowchart TD
    A[Fazer fork] --> B[Criar branch no fork]
    B --> C[Escrever artigo Markdown]
    C --> D[Commit e push para o fork]
    D --> E[Abrir Pull Request]
    E --> F[Validação automática]
    F --> G{Revisão aprovada?}
    G -->|Não| H[Corrigir o artigo]
    H --> F
    G -->|Sim| I[Merge na main]
    I --> J[Deploy e publicação]
```

> As contribuições externas acontecem via fork e Pull Request. A escrita direta no repositório oficial é restrita, e a equipe autorizada realiza a revisão.

## 🌐 Opção 1 — Contribuir pelo GitHub

Ideal para quem está começando ou prefere escrever pelo navegador.

1. Acesse [uaijug/blog](https://github.com/uaijug/blog) e faça login.
2. Clique em **Fork → Create fork**, escolhendo sua conta pessoal.
3. No seu fork, abra o seletor de branches e crie `blog/meu-primeiro-artigo` a partir da `main`.
4. Acesse a pasta `content/blog/`.
5. Clique em **Add file → Create new file**.
6. Informe o nome `meu-primeiro-artigo.md`. Se estiver na raiz, use `content/blog/meu-primeiro-artigo.md`.
7. Copie o modelo da seção **Como escrever um artigo** e preencha os campos.
8. Escreva o conteúdo e confira a formatação em **Preview**.
9. Clique em **Commit changes** e confirme que está salvando na branch do seu fork. Sugestão de mensagem: `docs(blog): adiciona meu primeiro artigo`.
10. Abra o Pull Request conforme explicado mais adiante.

## 💻 Opção 2 — Contribuir pelo terminal

### Pré-requisitos

- Conta no GitHub.
- [Git](https://git-scm.com/downloads) instalado.
- Editor de texto de sua preferência.

### 1. Faça um fork

Acesse [github.com/uaijug/blog/fork](https://github.com/uaijug/blog/fork) e crie um fork pessoal.

### 2. Clone seu fork

Substitua `SEU-USUARIO` pelo seu login do GitHub.

```bash
git clone https://github.com/SEU-USUARIO/blog.git
cd blog
```

### 3. Configure o repositório oficial

```bash
git remote add upstream https://github.com/uaijug/blog.git
git remote -v
```

| Remote | Finalidade |
| --- | --- |
| `origin` | Seu fork pessoal, para onde você envia os commits. |
| `upstream` | Repositório oficial do UaiJUG, de onde recebe atualizações. |

### 4. Atualize seu fork e crie uma branch

```bash
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
git switch -c blog/meu-primeiro-artigo
```

Se o merge fast-forward falhar, sua branch local divergiu do repositório oficial. Não use force push para resolver sem entender as diferenças; peça ajuda à equipe.

### 5. Crie o artigo

Crie `content/blog/meu-primeiro-artigo.md` no seu editor.

Se disponíveis, consulte [o modelo de artigo](templates/article-template.md) e [o exemplo preenchido](examples/java-records.md).

### 6. Faça commit e push

```bash
git status
git add content/blog/meu-primeiro-artigo.md
git commit -m "docs(blog): adiciona meu primeiro artigo"
git push -u origin blog/meu-primeiro-artigo
```

> Faça push para `origin` (seu fork), não para `upstream` (o repositório oficial).

## ✍️ Como escrever um artigo

Todos os artigos ficam em `content/blog/`. Use nomes em minúsculas, sem espaços ou acentos, separados por hífens.

Exemplo: `content/blog/introducao-aos-records-em-java.md`.

O arquivo começa com um cabeçalho YAML (front matter), delimitado por duas linhas `---`, seguido do texto em Markdown.

### Modelo completo

Copie e adapte o exemplo abaixo.

````markdown
---
id: post-010
title: "Introdução aos records em Java"
slug: introducao-aos-records-em-java
author: equipe-uaijug
summary: "Aprenda a representar dados com records e reduzir código repetitivo em Java."
category: Java
tags: [Java, Records]
publishedAt: 2027-02-10
status: DRAFT
---

## Introdução

Records são úteis para representar dados de forma concisa em Java.
Neste artigo, vamos criar um exemplo relacionado à comunidade.

## Exemplo prático

```java
public record Evento(String nome, int mes) {
    public String descricao() {
        return nome + " — mês " + mes;
    }
}
```

Podemos criar e utilizar um evento:

```java
var evento = new Evento("Meetup UaiJUG", 2);
System.out.println(evento.descricao());
```

## Conclusão

Records reduzem a necessidade de código repetitivo em classes de dados.

## Referências

- [Portal oficial Java](https://dev.java/)
````

### Campos obrigatórios

| Campo | Descrição |
| --- | --- |
| `id` | Identificador único. Confira os IDs existentes. |
| `title` | Título do artigo. |
| `slug` | Identificador único para a URL, com minúsculas e hífens. |
| `author` | Identificador de autor aceito pelo blog. |
| `summary` | Resumo com até 300 caracteres. |
| `category` | Categoria reconhecida pelo projeto. |
| `tags` | Lista de palavras-chave. |
| `publishedAt` | Data no formato AAAA-MM-DD. |
| `status` | DRAFT ou PUBLISHED. |

**Atenção:** o ID, o autor e a data acima são exemplos. Escolha um ID ainda não utilizado e confirme o cadastro do seu autor e a categoria com a equipe.

### Formatação Markdown

| Recurso | Sintaxe |
| --- | --- |
| Título de seção | `## Introdução` |
| Subtítulo | `### Exemplo prático` |
| Negrito | `**texto**` |
| Itálico | `*texto*` |
| Lista | `- item` |
| Link | `[Java](https://dev.java/)` |
| Código em linha | `` `String` `` |

Identifique a linguagem dos blocos de código, como Java, Bash, Go ou YAML. Assim, o blog poderá apresentar destaque de sintaxe e botão para copiar.

### Rascunhos e publicação

| Status | Comportamento |
| --- | --- |
| `DRAFT` | Não aparece no site, na busca, no RSS ou no sitemap. |
| `PUBLISHED` | Pode aparecer após revisão, merge e deploy bem-sucedidos. |

Para solicitar feedback enquanto escreve, abra um **Draft Pull Request**. O status do PR é independente do status do artigo.

Quando estiver pronto para publicação, utilize `status: PUBLISHED` e marque o PR como pronto para revisão.

## 🚀 Como abrir um Pull Request

1. No seu fork, clique em **Compare & pull request**, se aparecer. Ou acesse [Pull Requests do UaiJUG](https://github.com/uaijug/blog/pulls) → **New pull request** → **compare across forks**.
2. Configure origem e destino:

   | Campo | Valor |
   | --- | --- |
   | Base repository | `uaijug/blog` |
   | Base branch | `main` |
   | Head repository | `SEU-USUARIO/blog` |
   | Compare branch | `blog/meu-primeiro-artigo` |

3. Confira os arquivos alterados.
4. Use um título descritivo: `docs(blog): introdução aos records em Java`.
5. Preencha o template de PR e marque os itens concluídos.
6. Clique em **Create pull request**.
7. Aguarde a validação e a revisão da equipe.

### Como enviar correções solicitadas

Mantenha a mesma branch e o mesmo PR. Edite o artigo no GitHub ou no terminal, e envie as correções:

```bash
git switch blog/meu-primeiro-artigo
git add content/blog/meu-primeiro-artigo.md
git commit -m "docs(blog): aplica sugestões da revisão"
git push origin blog/meu-primeiro-artigo
```

O PR será atualizado automaticamente. Novos commits podem exigir outra aprovação.

## 🔍 Revisão e publicação

1. **Validação automática:** os checks configurados no GitHub Actions verificam a contribuição.
2. **Revisão editorial e técnica:** a equipe analisa clareza, precisão, referências e boas práticas.
3. **Correções:** o autor pode receber sugestões e atualizar o PR.
4. **Aprovação:** a aprovação obrigatória deve vir de um revisor autorizado.
5. **Merge:** a equipe incorpora o artigo à main.
6. **Publicação:** após o deploy, artigos com status PUBLISHED ficam disponíveis.

Se um check falhar, consulte os detalhes da execução e corrija o erro. Se o problema parecer relacionado à configuração do projeto, informe a equipe no PR. Não altere os workflows ou regras de proteção para fazer um artigo passar na validação.

## ✅ Checklist antes de enviar

- [ ] Meu arquivo está em `content/blog/` e termina em `.md`.
- [ ] Preenchi todos os campos obrigatórios.
- [ ] ID e slug são únicos.
- [ ] O autor e a categoria estão corretos.
- [ ] O resumo possui até 300 caracteres.
- [ ] O status corresponde ao estágio do artigo.
- [ ] Revisei a ortografia, exemplos de código e referências.
- [ ] Tenho direito de publicar o texto e as imagens.
- [ ] Não incluí dados confidenciais, segredos ou credenciais.
- [ ] Não alterei componentes React ou configurações desnecessárias.
- [ ] Fiz push para meu fork e abri o PR para a main do UaiJUG.

## ❓ Perguntas frequentes

**Preciso conhecer React ou JavaScript?**

Não. Para escrever artigos, basta Markdown.

**Preciso solicitar acesso ao repositório?**

Não. A contribuição externa acontece via fork e PR.

**Recebi o erro GH013 ao fazer push. O que fazer?**

Confira com `git remote -v` se o remote origin aponta para seu fork e não para o repositório oficial.

**Posso corrigir um artigo existente?**

Sim. Crie uma branch no seu fork, edite o artigo e abra um PR explicando as mudanças.

**Posso escrever uma série de artigos?**

Sim. Use IDs, slugs e títulos distintos para cada parte.

**O PR foi aprovado, mas meu artigo não apareceu. Por quê?**

É necessário que o PR tenha sido mesclado, o deploy concluído e o arquivo esteja com status PUBLISHED.

**Quero sugerir um tema antes de escrever.**

Abra uma [Issue](https://github.com/uaijug/blog/issues/new/choose) e utilize o formulário de proposta de artigo, caso disponível.

## 🤝 Faça parte da comunidade

- [UaiJUG no Meetup](https://www.meetup.com/uaijug-meetup/)
- [UaiJUG no GitHub](https://github.com/uaijug)
- [Documentação do GitHub sobre forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)
- [Guia de Markdown do GitHub](https://docs.github.com/en/get-started/writing-on-github)

---

<div align="center">

**UaiJUG — Construindo conhecimento em comunidade. ☕**

Obrigado por contribuir!

</div>
