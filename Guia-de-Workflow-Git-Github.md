# 📘 Guia de Workflow Git/GitHub com GitHub Projects

## 📑 Índice

- [📘 Guia de Workflow Git/GitHub com GitHub Projects](#-guia-de-workflow-gitgithub-com-github-projects)
  - [📑 Índice](#-índice)
  - [🚀 Introdução](#-introdução)
  - [🌿 Capítulo 1: Convenções de Branch](#-capítulo-1-convenções-de-branch)
    - [Padrão de Nomenclatura](#padrão-de-nomenclatura)
    - [Tipos de Branch](#tipos-de-branch)
    - [Tutorial: Criando uma Branch Corretamente](#tutorial-criando-uma-branch-corretamente)
  - [📝 Capítulo 2: Commits Convencionais](#-capítulo-2-commits-convencionais)
    - [Estrutura de um Commit Convencional](#estrutura-de-um-commit-convencional)
    - [Tipos de Commit](#tipos-de-commit)
    - [Exemplos Práticos](#exemplos-práticos)
    - [Tutorial: Fazendo um Commit Convencional](#tutorial-fazendo-um-commit-convencional)
  - [🔄 Capítulo 3: Pull Requests](#-capítulo-3-pull-requests)
    - [Nomenclatura de Pull Requests](#nomenclatura-de-pull-requests)
    - [Conteúdo do Pull Request](#conteúdo-do-pull-request)
    - [Tutorial: Criando um Pull Request](#tutorial-criando-um-pull-request)
  - [🔗 Capítulo 4: Integração com GitHub Projects](#-capítulo-4-integração-com-github-projects)
    - [Vinculando Issues e Pull Requests](#vinculando-issues-e-pull-requests)
  - [❓ Capítulo 5: Solução de Problemas Comuns](#-capítulo-5-solução-de-problemas-comuns)
    - [Problemas com Branches](#problemas-com-branches)
    - [Problemas com Commits](#problemas-com-commits)
    - [Problemas com Pull Requests](#problemas-com-pull-requests)
  - [📚 Recursos Adicionais](#-recursos-adicionais)

## 🚀 Introdução

Este guia foi criado para padronizar e otimizar o fluxo de trabalho da equipe usando Git, GitHub e GitHub Projects. Seguir estas diretrizes garantirá:

- ✅ Histórico de código claro e organizado
- ✅ Rastreabilidade entre código e issues no GitHub Projects
- ✅ Processos de revisão mais eficientes
- ✅ Melhor colaboração entre membros da equipe

Lembre-se que estas práticas não são apenas formalidades, mas ferramentas que ajudam toda a equipe a trabalhar de forma mais eficiente e organizada.

## 🌿 Capítulo 1: Convenções de Branch

### Padrão de Nomenclatura

Todas as branches devem seguir o padrão:

```
<tipo>/<numero-issue>
```

Por exemplo:
- `feature/#90`
- `bugfix/#456`

### Tipos de Branch

| Tipo       | Descrição                                             | Exemplo         |
| ---------- | ----------------------------------------------------- | --------------- |
| `feature`  | Nova funcionalidade                                   | `feature/#123`  |
| `bugfix`   | Correção de bug em ambiente de desenvolvimento        | `bugfix/#456`   |
| `hotfix`   | Correção urgente em produção                          | `hotfix/#789`   |
| `docs`     | Alterações na documentação                            | `docs/#101`     |
| `refactor` | Refatoração de código sem alteração de funcionalidade | `refactor/#202` |

### Tutorial: Criando uma Branch Corretamente

1. **Verifique se você está na branch principal atualizada:**

```bash
git checkout dev
git pull origin dev
```

2. **Crie a nova branch seguindo a convenção:**

```bash
git checkout -b feature/#123
```

3. **Verifique se a branch foi criada corretamente:**

```bash
git branch
```

4. **Envie a branch para o repositório remoto:**

```bash
git push -u origin feature/#123
```

> [!WARNING]
> **Sempre crie branches a partir da branch principal atualizada para evitar conflitos desnecessários.**

## 📝 Capítulo 2: Commits Convencionais

### Estrutura de um Commit Convencional

Os commits devem seguir o padrão:

```
<tipo>: #<numero-issue> - <descrição opcional>

[corpo opcional]

[rodapé opcional]
```

Por exemplo:
```
feat: #123 - Implementa sistema de login com JWT

- Adiciona middleware de autenticação
- Configura rotas protegidas
- Implementa armazenamento de tokens

Closes #123
```

> [!NOTE]
> *Normalmente, corpo e rodapé podem ser detalhados na PR, ao invés de colocar no commit*

### Tipos de Commit

| Tipo | Descrição |
|------|-----------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Alterações na documentação |
| `style` | Alterações que não afetam o código (espaços, formatação, etc.) |
| `refact` | Refatoração de código sem alteração de funcionalidade |
| `test` | Adição ou correção de testes |
| `ci` | Alterações em arquivos de CI/CD |
| `chore` | Outras alterações que não modificam código de produção |

### Exemplos Práticos

```
feat: #123 - Adiciona formulário de cadastro
```

```
fix: #456 - Corrige cálculo de desconto
```

```
docs: #789 - Atualiza instruções de instalação
```

```
refact: #101 - Otimiza queries do banco de dados
```

### Tutorial: Fazendo um Commit Convencional

1. **Verifique as alterações feitas:**

```bash
git status
git diff
```

> [!TIP]
> Se você usa o VSCode/Cursor/IntelliJ ou qualquer outra IDE que tenha essa função, você pode ver quais arquivos foram modificados na aba lateral.
> 
> ![image](https://github.com/user-attachments/assets/24168649-1ce3-4260-b6c1-747038872401)

2. **Adicione os arquivos que deseja commitar:**

```bash
git add caminho/para/arquivo.js

# Para todos os arquivos modificados:
git add .  
```

3. **Faça o commit seguindo a convenção:**

```bash
git commit -m "feat: #123 - Implementa autenticação com JWT"
```

4. **Para mensagens mais detalhadas, use o editor:**

```bash
git commit
```

Isso abrirá um editor onde você pode escrever a mensagem completa:

```
feat: #123 - Implementa autenticação com JWT

- Adiciona middleware de autenticação
- Implementa armazenamento de tokens
- Configura rotas protegidas

Closes #123
```

5. **Envie as alterações para o repositório remoto:**

```bash
git push
```

## 🔄 Capítulo 3: Pull Requests

### Nomenclatura de PRs

As PRs devem ser nomeados exatamente como o número da issue do GitHub Projects, seguido de uma descrição curta:

```
[#123] - Implementação do sistema de login
```

### Conteúdo da PR

Toda PR deve conter:

1. **Descrição**: explicação clara do que foi implementado/corrigido
2. **Capturas de tela**: se aplicável
3. **Relacionado**: link para a issue do GitHub Projects

Exemplo de template:

```markdown
## Descrição
Implementação do sistema de login com autenticação JWT.

## Titulos opcionais (se necessário explicar algo)
Descrevendo outros tópicos sobre a PR.

## Capturas de tela
![Tela de login](https://url-da-imagem.png)

## Issue relacionada
[x] #123
```

### Tutorial: Criando um Pull Request

1. **Certifique-se de que sua branch está atualizada com a branch principal:**

```bash
git checkout main
git pull origin main
git checkout feature/#123
git merge main
```

2. **Resolva conflitos se houver e faça push das alterações:**

```bash
git push
```

3. **No GitHub, vá até o repositório e clique em "Compare & pull request"**

![image](https://github.com/user-attachments/assets/6b303a33-6c03-41db-916c-214faa2f0424)

4. **Preencha o título seguindo a convenção:**

```
[#123] - Implementação do sistema de login
```

5. **Preencha a descrição conforme o template**

6. **Atribua *revisores* (@abacaxiguy), *projeto* e *labels* se aplicável**

7. **Clique em "Create pull request"**

> [!NOTE]
> **Lembre-se**: Uma boa PR facilita a revisão e agiliza o processo de aprovação.

## 🔗 Capítulo 4: Integração com GitHub Projects

### Vinculando Issues e Pull Requests

Para vincular automaticamente um commit a uma issue do GitHub Projects, inclua o número da issue na mensagem de commit:

```bash
git commit -m "feat: #123 - Implementa autenticação"
```

## ❓ Capítulo 5: Solução de Problemas Comuns

### Problemas com Branches

>[!CAUTION]
**Problema**: Criei uma branch com nome errado.

>[!TIP]
**Solução**:
> ```bash
> # Renomear branch local
> git branch -m nome-antigo nome-novo
> 
> # Remover branch remota antiga (se já foi enviada)
> git push origin --delete nome-antigo
>
> # Enviar nova branch
> git push origin nome-novo
>
> Configurar tracking
> git branch --set-upstream-to=origin/nome-novo nome-novo
> ```

>[!CAUTION]
> **Problema**: Preciso atualizar minha branch com a dev.

> [!TIP]
>**Solução**:
>```bash
>git checkout dev
>git pull origin dev
>git checkout minha-branch
>git merge dev
> # Resolva conflitos se necessário
> git push
> ```

### Problemas com Commits

>[!CAUTION]
> **Problema**: Fiz commit com mensagem errada.

> [!TIP]
> **Solução** (para o último commit):
> ```bash
> git commit --amend -m "feat: #123 - Mensagem corrigida"
> git push --force-with-lease
> ```

>[!CAUTION]
> **Problema**: Fiz commit na branch errada.

> [!TIP]
> **Solução**:
> ```bash
> # Copie o hash do commit
> git log
> 
> # Crie nova branch a partir da branch atual
> git checkout -b branch-correta
> 
> # Volte para a branch original
> git checkout branch-original
> 
> # Reverta o commit localmente
> git reset HEAD~1 --hard
> 
> # Volte para a nova branch e faça push
> git checkout branch-correta
> git push origin branch-correta
> ```

### Problemas com Pull Requests

>[!CAUTION]
> **Problema**: Preciso atualizar um PR após receber comentários.

> [!TIP]
> **Solução**:
> ```bash
> # Faça as alterações necessárias
> git add .
> git commit -m "fix: #123 - Ajustes conforme revisão"
> git push
> # O PR será atualizado automaticamente
> ```

## 📚 Recursos Adicionais

- [Documentação oficial do Git](https://git-scm.com/doc)
- [Documentação do GitHub](https://docs.github.com/pt)
- [Documentação do GitHub Projects](https://docs.github.com/pt/issues/planning-and-tracking-with-projects)
- [Especificação de Commits Convencionais](https://www.conventionalcommits.org/pt-br/)
- [Guia de GitHub Projects](https://docs.github.com/pt/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)