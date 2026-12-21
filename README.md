<p align="center">
  <img src="nodejs-dark-icon.png" alt="Logo Node.js Full Pack" width="128">
</p>

<h1 align="center">Node.js Full Pack</h1>

<p align="center">As extensões essenciais para desenvolver em Node.js, instaladas de uma vez.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.2-0078D4"></a>
  <a href="https://github.com/estevam5s/nodejs-full-pack/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/nodejs-full-pack/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.10.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nodejs-full-pack">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/nodejs-full-pack/issues">Problemas</a>
</p>

Lint, npm, autocompletar de módulos e caminhos, `.env`, EditorConfig e GraphQL em uma instalação só.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [O que vem no pacote](#o-que-vem-no-pacote)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **Node.js Full Pack** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.nodejs-full-pack
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/nodejs-full-pack/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nodejs-full-pack) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Instale o pacote.
2. As extensões da lista abaixo são instaladas junto e continuam ligadas a ele: para tirar uma, desinstale antes o pacote.

## O que vem no pacote

| Extensão | Identificador |
|---|---|
| [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) | `dbaeumer.vscode-eslint` |
| [JavaScript (ES6) Snippets](https://marketplace.visualstudio.com/items?itemName=xabikos.javascriptsnippets) | `xabikos.javascriptsnippets` |
| [Search node_modules](https://marketplace.visualstudio.com/items?itemName=jasonnutter.search-node-modules) | `jasonnutter.search-node-modules` |
| [npm](https://marketplace.visualstudio.com/items?itemName=eg2.vscode-npm-script) | `eg2.vscode-npm-script` |
| [npm IntelliSense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.npm-intellisense) | `christian-kohler.npm-intellisense` |
| [Path IntelliSense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense) | `christian-kohler.path-intellisense` |
| [Node TDD](https://marketplace.visualstudio.com/items?itemName=prashaantt.node-tdd) | `prashaantt.node-tdd` |
| [DotENV](https://marketplace.visualstudio.com/items?itemName=mikestead.dotenv) | `mikestead.dotenv` |
| [EditorConfig](https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig) | `EditorConfig.EditorConfig` |
| [Apollo GraphQL](https://marketplace.visualstudio.com/items?itemName=apollographql.vscode-apollo) | `apollographql.vscode-apollo` |

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/nodejs-full-pack.git
cd nodejs-full-pack
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension nodejs-full-pack-0.0.2.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.2 && git push origin v0.0.2`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/nodejs-full-pack/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O pacote parte do Node.js Extension Pack, da Microsoft (MIT). O aviso original está no arquivo de licença.
