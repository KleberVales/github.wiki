# 1. Introduction to Git GitHub

## 1.1 What is Git?
## 1.2 What is GitHub?

# 2. Main commands

## 2.1 git init
## 2.2 git clone
## 2.3 git add
## 2.4 git commit
## 2.5 git log
## 2.6 git branch
## 2.7 git checkout
## 2.8 git switch
## 2.9 git pull
## 2.10 git push
## 2.11 git remote
## 2.12 git fetch
## 2.13 git reset
## 2.14 git rm
## 2.15 git diff

# 3. Collaborative work

## 3.1 Repositório
## 3.2 branch
## 3.3 pull request
## 3.4 tag
## 3.5 realese
## 3.6 gist
## 3.7 issue
## 3.8 wikis
## 3.9 pesquisas e referencias

# 4. Formatting with Markdown



---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---


# Introduction to Git GitHub

### O que é o Git?

Git é um sistema de controle de versão distribuído (DVCS) que vários desenvolvedores e outros colaboradores podem usar para trabalhar em um projeto. Ele fornece uma maneira de trabalhar com uma ou mais filiais locais e, em seguida, enviá-las por push para um repositório remoto.

Um fluxo de trabalho basico do git seria: Clonar o repositório, Criar uma nova branch, Fazer alterações e salvar, Sincronizar com a branch principal, Enviar para o repositório remoto, Abrir um Pull Request, Revisão e mesclagem, Deletar a branch e Deploy (opcional)

### O que é o GitHub?

O GitHub é uma plataforma na cloud que utiliza o Git como tecnologia principal. O GitHub simplifica o processo de colaboração em projetos e fornece um site, mais ferramentas de linha de comando e fluxo geral que desenvolvedores e usuários podem usar para trabalhar juntos. O GitHub atua como o repositório remoto mencionado anteriormente.

# Main commands

### git init
* torna uma pasta comum em um repositório do git. 
* Cria uma pasta oculta chamada .git no diretório atual.
* Essa pasta armazena todo o histórico de versões, configurações e metadados do repositório.
* A partir daí, você pode começar a usar comandos como git add, git commit, git push, etc.

### git clone

* o comando git clone é como tirar uma fotocópia completa de um repositório remoto (como no GitHub) e trazer para o seu computador — com todo o histórico, branches e arquivos.
* Mantém o vínculo com o repositório original (chamado de origin).
* Permite que você contribua, teste ou apenas explore o projeto.

**🛠️ Como usar:**
```brash
git clone https://github.com/usuario/repositorio.git
```
### git add
 * o comando git add é como dizer ao Git: “Ei, quero incluir essas mudanças no próximo commit!”
 * Move arquivos modificados ou novos para a staging area (área de preparação).
 * Só os arquivos que estão nessa área serão incluídos no próximo git commit.
 * Permite que você escolha quais alterações quer salvar no histórico — super útil pra organizar melhor seus commits.

**🛠️ Exemplos práticos:**
```bash
git add arquivo.txt         # adiciona um arquivo específico
git add .                   # adiciona todas as mudanças no diretório atual
git add pasta/              # adiciona todos os arquivos dentro de uma pasta
git add -p                  # adiciona interativamente partes específicas de arquivos

```
### git commit
* git commit é como tirar uma foto oficial do seu projeto naquele momento — ele registra as mudanças que você preparou com git add e salva no histórico do repositório.
* Cria um ponto de restauração com as alterações que estão na staging area.
* Associa essas mudanças a uma mensagem descritiva, que ajuda você (e outros) a entender o que foi feito.
* Gera um hash único (como uma digital) para identificar esse commit.

**🛠️ Como usar:**
```bash
git commit -m "Mensagem explicando o que foi alterado"
```
* Se quiser escrever uma mensagem mais longa, basta usar:
```bash
git commit
```
Isso abrirá seu editor de texto padrão para você escrever uma mensagem com título e descrição detalhada.

* Se quiser pular o git add para arquivos já rastreados, use:
```bash
git commit -a -m "Mensagem"
```
### git log
* é como o diário de bordo do seu repositório Git — ele mostra todo o histórico de commits que foram feitos, com detalhes como autor, data e mensagem.

**🔍 O que o git log exibe:**
* Hash (ID único) de cada commit
* Nome e e-mail do autor
* Data e hora do commit
* Mensagem associada ao commit

**Tipos de git log**
* git log
* git log --oneline
* git log -p
* git log nome-do-arquivo.txt
* git log --graph --oneline --decorate --all

### git branch
* git branch é o que você usa para criar, listar, renomear ou excluir ramificações (branches) no seu repositório Git — ou seja, diferentes linhas de desenvolvimento do seu projeto.

**Tipos de git branch mais usados**
```brash
git branch	                # Lista todos os branches locais
git branch nome-do-branch	# Cria um novo branch
git branch -d nome-do-branch	# Deleta um branch local
git branch -m novo-nome	        # Renomeia o branch atual
```

### git checkout
* o comando git checkout permite alternar entre branches
* Restaura arquivos: desfaz alterações em arquivos específicos.
* Checkout de commits: permite navegar para um ponto específico da história do projeto (modo "detached HEAD").

**🛠️ Exemplos práticos:**
```bash
git checkout main                 # Vai para a branch main
git checkout -b nova-feature      # Cria e muda para a branch nova-feature
git checkout 123abc4              # Vai para um commit específico (modo detached)
git checkout -- arquivo.txt       # Restaura o arquivo para a última versão confirmada
```
### git switch
 * Troca de branch: muda para outra linha de desenvolvimento.
 * Cria e troca para uma nova branch com a opção -c.
 * Permite modo detached (sem branch ativa) com --detach.

**tipos de switch**
```bash
git switch main               # Troca para a branch main
git switch -c nova-feature    # Cria e já muda para a branch nova-feature
git switch --detach 123abc4   # Vai para um commit específico sem estar em uma branch

```

### git pull
* trazer todas as atualizações do repositório remoto e aplique aqui no meu projeto local!
* Ele é, na verdade, uma combinação de dois comandos: git fetch → Baixa as atualizações do repositório remoto. git merge → Junta essas atualizações com a sua branch atual.


### git push
### git remote
### git fetch
### git reset
### git rm
### git diff

# Collaborative work

### Repositório

### branch

### pull request

### tag

### realese

### gist

### issue

### wikis

### pesquisas e referencias

# Formatting with Markdown

