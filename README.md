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

- [Em números](#em-números)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [O que vem no pacote](#o-que-vem-no-pacote)
- [Como funciona](#como-funciona)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Extensões no pacote | 10 |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | não, só arquivos de dados |
| VS Code mínimo | 1.10.0 |
| Versão | 0.0.2 |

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

## Como funciona

O pacote é uma lista. Quem baixa, instala e atualiza cada extensão é o VS Code.

```mermaid
flowchart LR
  A[Você instala o pacote] --> B[VS Code lê a lista]
  B --> C[Baixa cada extensão do Marketplace]
  C --> D[Cada uma se atualiza sozinha]
```

## Estrutura do repositório

```text
nodejs-full-pack/
├── .github/               integração e publicação (1 arquivo)
├── scripts/               conferência antes de publicar (1 arquivo)
├── CHANGELOG.md           o que mudou em cada versão
├── LICENSE                licença MIT
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| Uma extensão da lista não veio | Ela pode ter saído do Marketplace ou não existir para a sua versão do VS Code. As outras funcionam sem ela. |

## Perguntas frequentes

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/nodejs-full-pack/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.nodejs-full-pack`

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

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) · [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) · [Emoji Programming Languages Badges](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/nodejs-full-pack/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). O pacote parte do Node.js Extension Pack, da Microsoft (MIT). O aviso original está no arquivo de licença.
