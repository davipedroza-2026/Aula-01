# Aula 01 - Introdução ao GitHub com VS Code e GitLens

## Objetivo

Nesta aula vamos conhecer os conceitos básicos de **Git**, **GitHub**, integração com o **Visual Studio Code** e a extensão **GitLens**.

Ao final desta aula, você será capaz de:

✅ Entender o que é Git e GitHub  
✅ Configurar o Git no Visual Studio Code  
✅ Criar e conectar um repositório local com o GitHub  
✅ Utilizar o GitLens para visualizar informações do código  
✅ Realizar os primeiros comandos de versionamento

---

# 1º Passo: Entendendo Git e GitHub

## O que é Git?

O **Git** é um sistema de controle de versão distribuído.

Ele permite:

- Registrar alterações no código
- Criar históricos de modificações
- Recuperar versões anteriores
- Trabalhar em equipe
- Controlar diferentes versões de um projeto

Exemplo:

Imagine que você possui um projeto e fez uma alteração que causou um erro.

Com o Git é possível voltar para uma versão anterior do projeto.

---

## O que é GitHub?

O **GitHub** é uma plataforma online que utiliza o Git para armazenar e compartilhar projetos.

Ele permite:

- Hospedar códigos na nuvem
- Compartilhar projetos
- Trabalhar em equipe
- Criar portfólios
- Controlar versões remotamente

Podemos pensar no Git como a ferramenta que controla as versões e no GitHub como o local onde armazenamos esses projetos.

---

# 2º Passo: Verificar a instalação do Git

Abra o terminal integrado do Visual Studio Code:

```
Terminal → Novo Terminal
```

Digite:

```bash
git --version
```

Se o Git estiver instalado, será exibida uma versão semelhante:

```text
git version 2.xx.x
```

Caso contrário, será necessário instalar o Git.

---

# 3º Passo: Configurar o Git

Antes de utilizar o Git, devemos configurar o usuário que será associado aos commits.

## Configurar nome:

```bash
git config --global user.name "Seu Nome"
```

Exemplo:

```bash
git config --global user.name "Cristiano de Paula"
```

---

## Configurar email:

```bash
git config --global user.email "seuemail@email.com"
```

Exemplo:

```bash
git config --global user.email "cristiano@email.com"
```

---

## Verificar configurações

Para visualizar as configurações atuais:

```bash
git config --list
```

---

# 4º Passo: Criando um Repositório Git

Dentro da pasta da aula:

```
Aula-01
```

Execute:

```bash
git init
```

Esse comando cria um repositório Git local.

Será criada uma pasta oculta:

```
.git
```

Essa pasta contém todas as informações de controle de versão do projeto.

---

# 5º Passo: Primeiro Commit

## Verificar arquivos modificados

Execute:

```bash
git status
```

O Git mostrará quais arquivos foram adicionados ou alterados.

---

## Adicionar arquivos ao controle de versão

Para adicionar todos os arquivos:

```bash
git add .
```

---

## Criar o primeiro commit

Um commit representa um ponto salvo na história do projeto.

Execute:

```bash
git commit -m "Criando projeto inicial"
```

Exemplo:

```text
Criando projeto inicial
```

---

# 6º Passo: Criando um Repositório no GitHub

Acesse o GitHub e crie um novo repositório.

Informações recomendadas:

Nome:

```
Aula-01-CSharp
```

Descrição:

```
Primeira aula de C# utilizando .NET, Git e GitHub
```

Após criar o repositório, o GitHub apresentará os comandos para conectar o projeto local.

---

# 7º Passo: Conectar o Projeto Local ao GitHub

Adicionar o endereço remoto:

```bash
git remote add origin URL_DO_REPOSITORIO
```

Exemplo:

```bash
git remote add origin https://github.com/usuario/Aula-01-CSharp.git
```

Verificar o repositório remoto:

```bash
git remote -v
```

---

# 8º Passo: Enviar o Projeto para o GitHub

Enviar os arquivos:

```bash
git push -u origin main
```

Após esse comando, o código estará disponível no GitHub.

---

# 9º Passo: Utilizando GitHub no Visual Studio Code

O Visual Studio Code possui integração nativa com Git.

Na lateral esquerda encontramos o menu:

```
Controle de Código-Fonte
```

Através dele podemos:

- Visualizar arquivos alterados
- Criar commits
- Fazer sincronização
- Enviar alterações para o GitHub

---

# 10º Passo: Instalação do GitLens

## O que é GitLens?

O **GitLens** é uma extensão para o Visual Studio Code que melhora a experiência com Git.

Ele permite visualizar:

- Quem alterou uma linha de código
- Data da alteração
- Histórico de arquivos
- Comparações entre versões
- Informações dos commits

---

## Instalando o GitLens

No Visual Studio Code:

1. Abra a aba:

```
Extensões
```

2. Pesquise:

```
GitLens
```

3. Instale a extensão:

```
GitLens — Git supercharged
```

---

# 11º Passo: Utilizando o GitLens

Após instalar, o GitLens adiciona recursos ao editor.

Exemplos:

## Informações da última alteração

Ao lado do código será exibido:

```
Última alteração realizada por usuário
```

---

## Histórico do arquivo

É possível visualizar:

- Lista de commits
- Alterações realizadas
- Comparação entre versões

---

# Principais comandos Git utilizados

## Verificar status

```bash
git status
```

## Adicionar arquivos

```bash
git add .
```

## Criar commit

```bash
git commit -m "Mensagem do commit"
```

## Enviar alterações

```bash
git push
```

## Baixar alterações

```bash
git pull
```

## Ver histórico

```bash
git log
```

---

# Fluxo básico de trabalho com Git

O ciclo principal será:

```
Alterar código
      ↓
git status
      ↓
git add .
      ↓
git commit -m "Mensagem"
      ↓
git push
      ↓
GitHub atualizado
```

---

# Conclusão

Nesta aula aprendemos:

✅ O conceito de Git e GitHub  
✅ Como configurar o Git no computador  
✅ Como criar um repositório local  
✅ Como criar commits  
✅ Como conectar um projeto ao GitHub  
✅ Como utilizar Git integrado ao VS Code  
✅ Como instalar e utilizar o GitLens  

Na próxima aula iremos continuar evoluindo o projeto utilizando boas práticas de desenvolvimento e controle de versão.