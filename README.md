# CICD For Real

Projeto ajustado para rodar com **NPM**.

## Requisitos

- Node.js 20 LTS recomendado
- Node.js 18.17+ também funciona
- NPM 9+

> Evite Node.js 22 se alguma dependência antiga reclamar de OpenSSL. O projeto foi preparado para Next.js 14 e deve funcionar em Node 18/20/22, mas Node 20 LTS é o mais seguro.

## Como rodar o frontend

Na raiz do projeto:

```bash
npm run install:frontend
npm run dev:frontend
```

Ou diretamente dentro da pasta `frontend`:

```bash
cd frontend
npm install
npm run dev
```

A aplicação abrirá em:

```txt
http://localhost:3000
```

## Scripts úteis

Na raiz:

```bash
npm run dev:frontend       # inicia o Next.js em modo desenvolvimento
npm run build:frontend     # gera build de produção
npm run start:frontend     # executa build de produção
npm run test:frontend      # executa testes
npm run reinstall:frontend # remove node_modules, .next, package-lock e instala novamente
```

Dentro de `frontend`:

```bash
npm run dev
npm run build
npm run start
npm run test
npm run reinstall
```

## Caso apareça "next não é reconhecido"

Isso significa que as dependências ainda não foram instaladas. Rode:

```bash
cd frontend
npm install
npm run dev
```

## Caso queira trocar a versão do Node no Windows

Recomendado usar NVM for Windows:

```bash
nvm install 20
nvm use 20
node -v
```
