# UaiJUG — Kit de governança editorial v2

## Configuração inicial

Esta versão considera apenas Rogério como administrador e code owner; o login presumido é `@rogeriofontes`. Confirme o nome de usuário no GitHub e edite `.github/CODEOWNERS` se necessário.

1. Extraia o ZIP na raiz do repositório, preservando a pasta oculta `.github`.
2. Compare os arquivos com os existentes antes de sobrescrever; integre configurações já implementadas.
3. Confira se o projeto usa Node.js 22, npm, package-lock.json e build na raiz. Se usar outra configuração, ajuste o workflow para corresponder ao projeto.
4. Faça um PR de instalação e incorpore os arquivos à branch padrão, normalmente `main`.

### Atenção ao primeiro PR

Se a regra de aprovação obrigatória já estiver ativa e você for a única pessoa autorizada, não poderá aprovar o próprio PR. Prefira adicionar um segundo revisor confiável. Se isso ainda não for possível, como administrador, utilize uma exceção de instalação temporária, limitada a PRs quando disponível, e remova-a imediatamente após a instalação. Não deixe bypass permanente nem desabilite a proteção para contribuições normais.

Se a criação de branches no repositório oficial estiver bloqueada, utilize um fork para o PR. Caso seja um repositório pessoal e você não consiga criar um fork sob sua própria conta, será necessário um PR de outra conta autorizada ou permitir temporariamente a criação de uma branch de instalação de forma controlada.

## Ruleset

Em Settings > Rules > Rulesets, mantenha o ruleset atual:

| Opção | Valor |
|---|---|
| Enforcement status | Active |
| Target branches | All branches |
| Bypass list | Vazia no uso normal |
| Restrict creations | Ativado |
| Restrict updates | Desativado |
| Restrict deletions | Ativado |
| Require a pull request before merging | Ativado |
| Required approvals | 1 |
| Require review from Code Owners | Ativado |
| Dismiss stale pull request approvals | Ativado |
| Require approval of the most recent reviewable push | Ativado |
| Require conversation resolution | Ativado |
| Block force pushes | Ativado |
| Require status checks to pass | Ativado após o primeiro check bem-sucedido |

Selecione o check `Validate blog` após a primeira execução do GitHub Actions. O workflow executa em PRs para qualquer branch, pois o ruleset abrange todas as branches; também executa após push na main. Não habilite Restrict updates, pois bloquearia a atualização da branch inclusive por meio de merges sem bypass.

O ruleset de branch não impede a criação de branches nos forks dos colaboradores. Não dê acesso Write aos membros comuns.

## Permissões e evolução

- Rogério: Admin e CODEOWNER inicial.
- Comunidade: contribuições por fork e PR sem permissão Write.
- Futuramente: conceda Write somente a revisores confiáveis e inclua seus logins ou equipes no CODEOWNERS.

O GitHub não permite que o autor de um PR aprove a própria contribuição. Enquanto existir somente um code owner, os PRs dele necessitarão de outro revisor autorizado ou de exceção administrativa controlada. Administradores ainda podem modificar regras; controle o acesso à configuração.

## Segurança e testes

- Em Settings > Actions, mantenha permissões mínimas; não exponha segredos aos builds de forks.
- Não execute código vindo de PRs externos usando pull_request_target.
- O workflow só valida; não faz deploy. Confirme que a produção é publicada exclusivamente a partir da main.
- Abra um PR de teste com um fork sem acesso Write. Um artigo válido sem aprovação deve ficar bloqueado; um artigo inválido deve falhar; um artigo corrigido e aprovado pelo code owner deve permitir merge.
- Os exemplos ficam fora de content/blog, portanto não serão publicados automaticamente.
- O build existente é responsável por validar o schema real. Confira ID, autor, categoria e data de acordo com o projeto.

## Conteúdo do pacote

- .github/CODEOWNERS: revisão obrigatória do responsável.
- .github/pull_request_template.md: checklist automático.
- .github/ISSUE_TEMPLATE/novo-artigo.yml: formulário opcional de proposta.
- .github/workflows/blog-validation.yml: validação automática.
- CONTRIBUTING.md: guia para autores.
- templates/article-template.md: modelo de artigo.
- examples/java-records.md: artigo de exemplo.

Nenhuma configuração remota foi alterada. O repositório real não foi fornecido, portanto o build da aplicação não foi executado.

## Documentação oficial

- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners
