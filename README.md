## 📚 TUTORIAL COMPLETO: GIT E GITHUB PARA EQUIPES

## **PARTE 1: CONFIGURAÇÃO INICIAL**

### 1.1 Instalação do Git

**Windows:**
- Baixe o instalador em: https://git-scm.com/download/win
- Execute o instalador e siga as instruções padrão

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install git
```

**MacOS:**
```bash
brew install git
```

### 1.2 Configuração Inicial do Git

```bash
# Configurar nome de usuário
git config --global user.name "Seu Nome"

# Configurar email (use o mesmo do GitHub)
git config --global user.email "seu@email.com"

# Configurar editor padrão (opcional)
git config --global core.editor "code --wait"  # Para VS Code

# Verificar configurações
git config --list
```

### 1.3 Criar Conta no GitHub
1. Acesse https://github.com
2. Clique em "Sign up"
3. Siga as instruções de cadastro
4. Verifique seu email

### 1.4 Configurar Autenticação SSH (Recomendado)

```bash
# Gerar chave SSH
ssh-keygen -t ed25519 -C "seu@email.com"

# Copiar a chave pública
cat ~/.ssh/id_ed25519.pub
```

No GitHub:
1. Settings → SSH and GPG keys
2. "New SSH key"
3. Cole a chave e salve

---

## **PARTE 2: CRIANDO O REPOSITÓRIO**

### 2.1 Criar Repositório no GitHub

1. Clique no botão "+" no canto superior direito
2. Selecione "New repository"
3. Preencha:
   - Repository name: `meu-projeto`
   - Description: "Descrição do projeto"
   - Public ou Private
   - ✅ Add a README file
   - ✅ Add .gitignore (escolha a linguagem)
   - ✅ Choose a license (opcional)

### 2.2 Clonar o Repositório

```bash
# Via HTTPS
git clone https://github.com/usuario/meu-projeto.git

# Via SSH (recomendado)
git clone git@github.com:usuario/meu-projeto.git

# Entrar no diretório
cd meu-projeto
```

---

## **PARTE 3: CONFIGURAÇÃO DA EQUIPE**

### 3.1 Adicionar Colaboradores

No GitHub:
1. Repositório → Settings → Collaborators
2. "Add people"
3. Adicione os emails ou usuários dos membros da equipe

### 3.2 Estrutura de Branches Recomendada

```
main (produção)
├── develop (desenvolvimento)
    ├── feature/nova-funcionalidade
    ├── feature/outra-funcionalidade
    └── hotfix/correcao-urgente
```

### 3.3 Configurar Branches no Repositório

```bash
# Criar branch develop
git checkout -b develop
git push origin develop

# Proteger a branch main (opcional)
# Settings → Branches → Add rule
# - Require pull request reviews
# - Require status checks
```

---

## **PARTE 4: FLUXO DE TRABALHO EM EQUIPE**

### **Exemplo Prático: Desenvolvimento de um Site**

#### **Cenário:**
- **João** - Desenvolvedor Frontend
- **Maria** - Desenvolvedora Backend
- **Carlos** - Gerente de Projeto/Revisor

### **4.1 João - Trabalhando no Frontend**

```bash
# Atualizar repositório local
git checkout develop
git pull origin develop

# Criar branch para nova feature
git checkout -b feature/header-responsivo

# Fazer alterações no código
echo "<header>Meu Site</header>" > index.html

# Verificar status
git status

# Adicionar arquivos modificados
git add index.html
# ou
git add .  # Adiciona todos os arquivos

# Fazer commit
git commit -m "feat: adiciona header responsivo"

# Enviar para o GitHub
git push origin feature/header-responsivo
```

### **4.2 João - Criar Pull Request**

No GitHub:
1. Acesse o repositório
2. Clique em "Pull requests" → "New pull request"
3. Base: `develop` ← Compare: `feature/header-responsivo`
4. Título: "Feature: Header Responsivo"
5. Descrição detalhada das alterações
6. Atribuir revisores (Carlos)
7. "Create pull request"

### **4.3 Carlos - Revisar Código**

No GitHub:
1. Acessar Pull Request
2. Revisar as alterações
3. Adicionar comentários se necessário
4. Aprovar ou solicitar alterações

### **4.4 Maria - Trabalhando no Backend**

```bash
# Atualizar develop
git checkout develop
git pull origin develop

# Criar branch para feature
git checkout -b feature/api-usuarios

# Desenvolver código
mkdir api
echo "const express = require('express');" > api/server.js

# Commitar alterações
git add api/
git commit -m "feat: estrutura inicial da API de usuários"

# Resolver possível conflito (se houver)
git pull origin develop  # Atualizar com alterações de outros
# Resolver conflitos manualmente se necessário

git add .
git commit -m "merge: resolve conflitos com develop"
git push origin feature/api-usuarios
```

### **4.5 Trabalhando com Issues**

**Maria cria uma issue:**
No GitHub:
1. Issues → "New issue"
2. Título: "Implementar autenticação JWT"
3. Descrição detalhada da tarefa
4. Assignee: @joao
5. Labels: enhancement
6. "Submit new issue"

**João trabalha na issue:**
```bash
# Criar branch automaticamente pela issue
git checkout -b feature/autenticacao-jwt

# Fazer alterações
# ... desenvolvimento ...

git add .
git commit -m "feat: implementa autenticação JWT - closes #1"
git push origin feature/autenticacao-jwt
```

---

## **PARTE 5: COMANDOS ESSENCIAIS PARA EQUIPE**

### **5.1 Comandos Básicos do Dia a Dia**

```bash
# Verificar branch atual
git branch

# Verificar status das alterações
git status

# Ver histórico de commits
git log --oneline --graph --all

# Atualizar branch atual
git pull origin nome-da-branch

# Criar nova branch
git checkout -b nome-da-nova-branch

# Mudar de branch
git checkout nome-da-branch

# Adicionar arquivos específicos
git arquivo1.js arquivo2.js

# Fazer commit
git commit -m "mensagem descritiva"

# Enviar alterações
git push origin nome-da-branch

# Remover arquivo do controle de versão
git rm arquivo.txt

# Renomear arquivo
git mv arquivo.txt novo-nome.txt
```

### **5.2 Padrões de Commit (Conventional Commits)**

```bash
# Tipos de commit:
# feat:     Nova funcionalidade
# fix:      Correção de bug
# docs:     Documentação
# style:    Formatação de código
# refactor: Refatoração de código
# test:     Testes
# chore:    Tarefas de build/dependências

git commit -m "feat: adiciona botão de login"
git commit -m "fix: corrige erro de validação de email"
git commit -m "docs: atualiza README com instruções de instalação"
```

---

## **PARTE 6: RESOLVENDO CONFLITOS**

### **6.1 Cenário de Conflito**

**Maria e João modificam o mesmo arquivo:**

```bash
# João faz commit e push
git add app.js
git commit -m "feat: adiciona validação de formulário"
git push origin feature/validacao

# Maria também modificou o mesmo arquivo
git add app.js
git commit -m "feat: adiciona máscara de telefone"

# Ao tentar push, dá erro
git push origin feature/validacao
# ERROR: updates were rejected
```

### **6.2 Resolvendo o Conflito**

```bash
# Puxar alterações do repositório
git pull origin develop

# Git mostra arquivos em conflito
# Conflito em: app.js

# Editar app.js manualmente
# O conflito aparece assim:
<<<<<<< HEAD
function validarFormulario() { ... }
=======
function mascaraTelefone() { ... }
>>>>>>> develop

# Resolver escolhendo as alterações ou combinando
function validarFormulario() { ... }
function mascaraTelefone() { ... }

# Após resolver
git add app.js
git commit -m "merge: resolve conflitos em app.js"
git push origin feature/validacao
```

---

## **PARTE 7: BOAS PRÁTICAS EM EQUIPE**

### **7.1 Antes de Começar o Dia**

```bash
# Ir para develop
git checkout develop

# Atualizar develop
git pull origin develop

# Criar branch a partir de develop atualizada
git checkout -b feature/nova-funcionalidade
```

### **7.2 Durante o Desenvolvimento**

```bash
# Commits frequentes e descritivos
git add arquivo-modificado.js
git commit -m "feat: adiciona função de cálculo de frete"

# Atualizar branch com develop periodicamente
git fetch origin
git merge origin/develop
# ou
git rebase origin/develop
```

### **7.3 Antes do Pull Request**

```bash
# Verificar o que será enviado
git log --oneline origin/develop..HEAD

# Testar localmente
npm test  # ou comando de teste do projeto

# Fazer rebase interativo (opcional)
git rebase -i origin/develop

# Enviar branch
git push origin feature/nova-funcionalidade
```

---

## **PARTE 8: EXEMPLO COMPLETO DO DIA A DIA**

### **Cenário: Desenvolvimento de Nova Funcionalidade**

**Manhã - João:**

```bash
# Atualizar repositório
git checkout develop
git pull origin develop

# Criar branch para feature
git checkout -b feature/carrinho-compras

# Desenvolver
echo "class Carrinho { }" > carrinho.js
git add carrinho.js
git commit -m "feat: estrutura inicial do carrinho"

# Enviar para GitHub (backup)
git push origin feature/carrinho-compras
```

**Tarde - João:**

```bash
# Continuar desenvolvimento
echo "adicionarItem(item) { }" >> carrinho.js
git add carrinho.js
git commit -m "feat: adiciona método adicionarItem"

echo "removerItem(item) { }" >> carrinho.js
git add carrinho.js
git commit -m "feat: adiciona método removerItem"

# Atualizar com develop
git fetch origin
git merge origin/develop
# ou resolver conflitos se houver

# Enviar alterações
git push origin feature/carrinho-compras

# Criar Pull Request no GitHub
```

**Carlos revisa:**

```bash
# Testar branch localmente
git checkout feature/carrinho-compras
npm test
# Se tudo ok, aprova PR
```

**Maria faz merge:**

```bash
# No GitHub, clicar em "Merge pull request"
# Opcional: deletar branch após merge
```

---

## **PARTE 9: TRABALHANDO COM RELEASES**

### **9.1 Criando uma Release**

```bash
# A partir de develop, criar branch release
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# Ajustes finais (versão, documentação)
echo "Versão 1.0.0" > version.txt
git add version.txt
git commit -m "chore: prepara release v1.0.0"

# Merge para main
git checkout main
git merge release/v1.0.0
git tag -a v1.0.0 -m "Primeira versão estável"
git push origin main --tags

# Merge de volta para develop
git checkout develop
git merge release/v1.0.0
git push origin develop

# Deletar branch release
git branch -d release/v1.0.0
```

### **9.2 Hotfix (Correção Urgente)**

```bash
# Criar a partir da main
git checkout main
git pull origin main
git checkout -b hotfix/corrige-bug-login

# Corrigir bug
git add login.js
git commit -m "fix: corrige erro de autenticação"

# Merge para main
git checkout main
git merge hotfix/corrige-bug-login
git tag -a v1.0.1 -m "Hotfix: correção de login"
git push origin main --tags

# Merge para develop também
git checkout develop
git merge hotfix/corrige-bug-login
git push origin develop

# Deletar hotfix
git branch -d hotfix/corrige-bug-login
```

---

## **PARTE 10: COMANDOS ÚTEIS PARA EQUIPE**

### **10.1 Visualização**

```bash
# Ver histórico com graph
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit

# Ver branches remotas
git branch -r

# Ver branches locais e remotas
git branch -a

# Ver quem modificou cada linha
git blame arquivo.js
```

### **10.2 Desfazer Alterações**

```bash
# Desfazer git add
git reset HEAD arquivo.js

# Desfazer último commit (manter alterações)
git reset --soft HEAD~1

# Desfazer último commit (perder alterações)
git reset --hard HEAD~1

# Desfazer alterações não commitadas
git checkout -- arquivo.js
```

### **10.3 Stash (Guardar Alterações Temporariamente)**

```bash
# Guardar alterações atuais
git stash save "alterações em andamento"

# Listar stashes
git stash list

# Aplicar último stash
git stash pop

# Aplicar stash específico
git stash apply stash@{2}

# Remover stash
git stash drop stash@{0}
```

---

## **PARTE 11: DICAS E SOLUÇÃO DE PROBLEMAS**

### **11.1 Problemas Comuns**

**Erro: "failed to push some refs"**
```bash
# Solução: puxar alterações primeiro
git pull origin nome-branch
# Resolver conflitos se houver
git push origin nome-branch
```

**Erro: "commit your changes or stash them"**
```bash
# Opção 1: Commit
git add .
git commit -m "wip"

# Opção 2: Stash
git stash
git pull
git stash pop
```

**Esqueceu de criar branch para feature**
```bash
# Criar branch com alterações atuais
git checkout -b feature/nova-funcionalidade
git add .
git commit -m "feat: implementa funcionalidade"
```

### **11.2 Boas Práticas**

1. **Commits atômicos**: Cada commit deve fazer uma única alteração lógica
2. **Mensagens claras**: Use Conventional Commits
3. **Pull antes de push**: Sempre atualize antes de enviar
4. **Branches atualizadas**: Faça merge de develop regularmente
5. **Pull Requests pequenos**: Facilita revisão
6. **Testes**: Execute testes antes de criar PR
7. **Documentação**: Atualize README e documentação

### **11.3 Workflow Diário Resumido**

```bash
# 1. Atualizar develop
git checkout develop
git pull origin develop

# 2. Criar branch
git checkout -b feature/minha-feature

# 3. Desenvolver
# ... código ...
git add .
git commit -m "feat: descrição"

# 4. Atualizar com develop
git fetch origin
git merge origin/develop

# 5. Enviar
git push origin feature/minha-feature
# Criar Pull Request no GitHub
```

---

## **CONCLUSÃO**

Este tutorial cobriu os principais aspectos do trabalho em equipe com Git e GitHub:

✅ Configuração inicial
✅ Criação de repositório
✅ Fluxo de trabalho em equipe
✅ Resolução de conflitos
✅ Pull Requests e revisão
✅ Releases e hotfixes
✅ Boas práticas

**Lembre-se:**
- Comunicação é fundamental
- Mantenha os commits organizados
- Revise código dos colegas
- Documente decisões importantes
- Pratique regularmente

Com este guia, sua equipe estará pronta para colaborar efetivamente usando Git e GitHub! 🚀

