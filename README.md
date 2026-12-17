# Pokedex

Aplicação web que lista os 20 primeiros Pokémon, permite buscá-los pelo nome e mostra os detalhes de cada um. Os dados vêm da [PokéAPI](https://pokeapi.co/), e as telas usam animações em CSS.

**[Ver demonstração online](https://lucascordeiroserafim.github.io/PokedexAngular/)**

## Imagens

| Lista de Pokémon | Busca por nome | Detalhes |
| --- | --- | --- |
| ![Lista de Pokémon em cartões com nome, tipos e imagem](docs/images/lista.png) | ![Busca por "pid" mostrando Pidgey, Pidgeotto e Pidgeot](docs/images/busca.png) | ![Detalhes do Bulbasaur com imagem e estatísticas](docs/images/detalhes.png) |

## Funcionalidades

- Lista dos 20 primeiros Pokémon, com nome, tipos e imagem.
- Busca pelo início do nome, atualizada enquanto você digita.
- Página de detalhes com imagem, nome em japonês e estatísticas.
- Imagem de erro quando a PokéAPI não responde.

## Tecnologias

- [Angular](https://angular.io/) 11
- TypeScript 4.1
- RxJS 6
- SCSS
- [PokéAPI](https://pokeapi.co/)

## Como executar

Você precisa do [Git](https://git-scm.com/) e do [Node.js](https://nodejs.org/) 17 ou superior (testado com a versão 22.17.1), além de acesso à internet para carregar os dados.

```bash
git clone https://github.com/LucasCordeiroSERAFIM/PokedexAngular.git
cd PokedexAngular
npm install
npm start
```

Depois, abra <http://localhost:4200>.

Use `npm start` em vez de `ng serve`. O Angular 11 depende de um algoritmo que o Node.js 17 e superiores bloqueiam por padrão, e os scripts do projeto já incluem a opção que resolve isso (`--openssl-legacy-provider`). Sem ela, aparece o erro `ERR_OSSL_EVP_UNSUPPORTED`.

### Outros comandos

| Comando | O que faz |
| --- | --- |
| `npm run build` | Gera os arquivos da aplicação em `dist/pokedex` |
| `npm test` | Executa os testes unitários com Karma |

## Demonstração online

A aplicação está publicada no GitHub Pages, a partir da branch `gh-pages`: <https://lucascordeiroserafim.github.io/PokedexAngular/>
