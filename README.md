# Spotify (Imersão Front-End)

> Recriação da página inicial do Spotify, com busca de artistas.

| | |
|---|---|
| **Origem** | Curso: Imersão Front-End, da Alura |
| **Situação** | Concluído (2024) |
| **Tecnologias** | HTML · CSS (Flexbox e Grid) · JavaScript · JSON Server |
| **Versão em React** | [alura-spotify-react](https://github.com/iProHugoo/alura-spotify-react) |
| **Projeto base** | [alura-cursos/spotify-imersao](https://github.com/alura-cursos/spotify-imersao) |

<img src="docs/print.jpg" alt="Página inicial" width="760">

*Página inicial.*

## Sobre o projeto

Recriar uma página conhecida é um bom treino: o resultado certo já existe, e o desafio é chegar nele. Aqui, a página inicial do Spotify foi refeita com HTML, CSS e JavaScript puros, durante a Imersão Front-End da Alura.

É um projeto de estudo, sem ligação com o Spotify. Não toca música.

## Funcionalidades

- Menu lateral, topo com busca e rodapé, como no original.
- Cartões por gênero, que se reorganizam conforme o tamanho da tela.
- Busca de artistas enquanto se digita: os cartões dão lugar ao artista encontrado e voltam quando o campo fica vazio.

## Tecnologias

| Tecnologia | Para que serve aqui |
|---|---|
| HTML | Estrutura da página |
| CSS Flexbox | Menu lateral, topo e rodapé |
| CSS Grid e media queries | Cartões e adaptação à tela |
| Variáveis do CSS | Cores num lugar só |
| JavaScript (`fetch`) | Busca de artistas |
| JSON Server | API de exemplo a partir de um arquivo JSON |

## Como a busca funciona

```mermaid
flowchart LR
    A[Campo de busca] --> B{Tem texto?}
    B -- não --> C[Mostra os cartões]
    B -- sim --> D[Pede os artistas à API]
    D --> E[Mostra foto e nome]
```

O pedido vai para `http://localhost:3000/artists?name_like=<texto>`. O `name_like` é um recurso do JSON Server que acha o texto em qualquer parte do nome.

## Estrutura de pastas

```
index.html                 a página
script.js                  busca de artistas
src/styles/                um arquivo de CSS para cada parte
api-artists/artists.json   artistas de exemplo
docs/                      imagem deste README
```

## Como rodar

**Só a página:** abra o `index.html` no navegador.

**Com a busca:** precisa do Node.js. Deixe a API de exemplo ligada:

```bash
npx json-server@0.17 api-artists/artists.json -p 3000
```

## Limitações

- Os botões e links do menu são só visuais.
- Se a busca encontra mais de um artista, a tela mostra apenas o último.

## Material do curso

[Guia da imersão](https://grupoalura.notion.site/Imers-o-Front-End-Guia-de-Mergulho-53f23a8a959e43608524e08b22c585b9)

## O que vi no curso

<details>
<summary>Conteúdo por aula</summary>

Aula 01: Revisão: HTML, CSS e JS na Prática

Nesta aula, vamos começar o nosso projeto da recriação da página inicial do Spotify por meio do HTML e do CSS, aprenda atalhos, recursos e as diferenças entre os códigos.

Nesta aula, você vai:
Entrar no VSCode;
Revisar as diferenças entre HTML, CSS e JavaScript;
Fazer a sidebar navigation;
Aprender dicas de atalho no VSCode para escrever HTML;
Introduzir as propriedades de estilo do CSS no projeto, com truques no Devtools.

-

Aula 02: Estilo Avançado e Posicionamento: Transformando Layouts

Nesta aula, vamos abordar o código do menu lateral e aprofundar-nos em CSS, explorando posicionamento, layouts e a técnica do Flexbox

Nesta aula, você vai:
Criar todo menu lateral da página;
Aprender os fundamentos do CSS Flexbox;
Saber mais sobre posicionamentos no CSS.

-

Aula 03: Nesta aula, nos concentraremos na estrutura do código, além de irmos mais a fundo no CSS, mexendo com as variáveis; entendendo conceitos de responsividade e, também, criando o menu superior.

Nesta aula, você vai:
Estruturar melhor o projeto;
Refatorar o código;
Fazer o layout flexbox;
Aprender conceitos de responsividade;
Criar o menu superior.

-

Aula 04: Nesta aula, iremos utilizar o CSS Grid no projeto, para os cards da página inicial, aprendendo as medias queries, além de introduzir o JavaScript com o conceito DOM e o método promises.

Nesta aula, você vai:
Criar os cards da página inicial;
Aprender a usar o CSS Grid Layout;
Utilizar media queries para responsividade;
Instalar do Node.js;
Introduzir o JavaScript no projeto;
Utilizar o conceito DOM;
Conhecer o método Promises do JavaScript.

-

Aula 05: Nesta última aula, iremos utilizar frameworks de JavaScript React no projeto

Nesta aula, você vai:
Dar introdução a um projeto React;
Utilizar o framework React para criar os componentes;
Aprender as diferenças entre Angular e React.

</details>

## Autor

Hugo Coelho · [GitHub](https://github.com/iProHugoo)
