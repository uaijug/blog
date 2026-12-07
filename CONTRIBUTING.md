# Contribuindo com o blog do UaiJUG

Bem-vindo! Qualquer pessoa pode propor conteúdo técnico para nossa comunidade.

## 1. Prepare a contribuição

1. Faça um fork do repositório.
2. Clone seu fork ou utilize o editor web do GitHub.
3. Crie uma branch, por exemplo `blog/java-records`.
4. Copie [o template de artigo](templates/article-template.md) para `content/blog/nome-do-artigo.md`.
5. Substitua os valores de exemplo, inclusive ID, slug, autor e data, e escreva o artigo.
6. Confira [um exemplo preenchido](examples/java-records.md).

Os templates e exemplos ficam fora de `content/blog` para evitar publicações acidentais.

## 2. Front matter

O cabeçalho YAML precisa estar entre duas linhas `---`, no início do arquivo.

| Campo | Orientação |
| --- | --- |
| id | Identificador único. Consulte os existentes antes de escolher. |
| title | Título descritivo. |
| slug | Identificador único usado na URL, em minúsculas e com hífens. |
| author | Identificador de autor reconhecido pelo projeto. Se precisar de cadastro, combine com a equipe. |
| summary | Resumo de até 300 caracteres. |
| category | Categoria válida de acordo com o projeto. |
| tags | Lista de palavras-chave. |
| publishedAt | Data no padrão AAAA-MM-DD. |
| status | DRAFT ou PUBLISHED. |

O ID post-010, o autor equipe-uaijug e a data do template são ilustrativos. Não os reutilize automaticamente.

## 3. Valide o seu trabalho

Na raiz do projeto, se ele utilizar npm:

```bash
npm ci
npm run build
git add content/blog/nome-do-artigo.md
git commit -m "docs(blog): adiciona artigo sobre o tema"
git push -u origin blog/java-records
```

## 4. Envie o Pull Request

No GitHub, abra um PR do seu fork/branch para a branch main do repositório oficial. O template será preenchido automaticamente. Complete o checklist e aguarde a revisão.

- Para receber feedback inicial, use um Draft PR.
- Quando estiver pronto para análise, marque Ready for review.
- Use `status: DRAFT` se o arquivo deve permanecer oculto mesmo depois de um merge.
- Use `status: PUBLISHED` se deseja publicar após aprovação, merge e deploy.

A equipe editorial poderá solicitar correções. Novos commits podem invalidar aprovações anteriores.

## 5. Diretrizes editoriais

- Valorize clareza, exemplos reproduzíveis e fontes oficiais.
- Respeite direitos autorais e atribua autoria quando necessário.
- Não publique segredos, dados confidenciais ou informações pessoais sem autorização.
- Revise o código; não inclua exemplos destrutivos sem contexto.
- Não altere componentes React ou configurações para contribuir apenas com artigos.
- Trate as pessoas com respeito e acolhimento.

A publicação ocorre após revisão, validações, merge e deploy bem-sucedido do site. Obrigado por fortalecer a comunidade!
