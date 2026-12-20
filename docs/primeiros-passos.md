# Primeiros passos

Este guia prepara o ambiente no Windows e mostra como fazer o primeiro commit no repositório `wedding-website`.

## 1. Instalar as ferramentas

Abra o PowerShell e rode:

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
winget install Microsoft.VisualStudioCode
winget install GitHub.cli
```

Feche e abra o terminal de novo. Confira as versões:

```powershell
node -v
npm -v
git --version
gh --version
```

O Node.js instala as dependências de cada projeto dentro da pasta `node_modules`, isolada por projeto. Você não precisa de ambiente virtual.

## 2. Configurar sua identidade no Git

Use o e-mail da sua conta do GitHub:

```powershell
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@exemplo.com"
git config --global init.defaultBranch main
```

## 3. Conectar o GitHub

```powershell
gh auth login
```

Escolha GitHub.com, HTTPS e a autenticação pelo navegador.

## 4. Abrir o projeto

```powershell
cd C:\Repositorios\wedding-website
code .
```

## 5. Testar o servidor

Quando o projeto tiver `server/server.js`, `package.json` e a pasta `public/`, rode no terminal integrado do VS Code:

```powershell
npm install
npm start
```

Abra http://localhost:3000 no navegador. Para parar o servidor, pressione `Ctrl+C`.

Se o PowerShell mostrar "a execução de scripts está desabilitada neste sistema", rode uma vez:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## 6. Primeiro commit

Confira o que será enviado antes de commitar:

```powershell
git status
```

Nenhum destes arquivos deve aparecer na lista: `node_modules/`, `.env`.

```powershell
git add .
git commit -m "docs: primeiros passos do ambiente"
git push
```

Confirme que o commit chegou ao GitHub:

```powershell
git log --oneline
```

## Cuidados

- Nunca coloque chaves de API no código. Elas ficam só no arquivo `.env`, que não deve ser commitado.
- Se uma chave for commitada por engano, troque-a no painel do gateway. Apagar o commit não basta, porque o histórico pode já ter sido copiado.
- As decisões do projeto ficam em `docs/decisoes/`.
