# Apostila de CSS

Anotações de estudo sobre CSS, a linguagem que define a aparência das páginas web: cores, fontes, espaçamentos e a posição de cada elemento na tela. O texto é para quem já conhece o básico de HTML (se não for o seu caso, comece pela [apostila de HTML](../HTML/README.md)). Ao final, você vai saber escrever regras CSS, escolher os elementos que elas afetam, controlar a caixa que cada elemento ocupa e formatar textos, tabelas e formulários. A maioria dos exemplos é uma página completa, pronta para copiar e abrir no navegador, e várias seções apontam para pastas do repositório com mais exemplos.

## Índice

- [O que é CSS](#o-que-é-css)
- [Sintaxe da regra CSS](#sintaxe-da-regra-css)
- [Onde escrever o CSS](#onde-escrever-o-css)
  - [CSS inline](#css-inline)
  - [CSS interno](#css-interno)
  - [CSS externo](#css-externo)
- [Seletores](#seletores)
  - [Seletor de elemento](#seletor-de-elemento)
  - [Seletor de id](#seletor-de-id)
  - [Seletor de classe](#seletor-de-classe)
  - [Agrupamento de seletores](#agrupamento-de-seletores)
  - [Seletores de combinação](#seletores-de-combinação)
  - [Pseudoclasses](#pseudoclasses)
  - [Pseudoelementos](#pseudoelementos)
- [Box model: a caixa de cada elemento](#box-model-a-caixa-de-cada-elemento)
  - [Tipos de caixa](#tipos-de-caixa)
  - [As tags div e span](#as-tags-div-e-span)
  - [Tags semânticas de agrupamento](#tags-semânticas-de-agrupamento)
  - [Propriedade padding](#propriedade-padding)
  - [Propriedade margin](#propriedade-margin)
- [Posicionamento](#posicionamento)
- [Variáveis CSS](#variáveis-css)
- [Formatação de texto](#formatação-de-texto)
- [Tabelas](#tabelas)
- [Formulários](#formulários)
  - [Mesmo HTML, dois visuais](#mesmo-html-dois-visuais)
- [Outros temas com exemplos no repositório](#outros-temas-com-exemplos-no-repositório)

---

## O que é CSS

CSS (*Cascading Style Sheets*, ou folhas de estilo em cascata) é a linguagem que descreve como os elementos HTML aparecem na tela. O HTML organiza o conteúdo (este trecho é um título, aquele é uma lista); o CSS diz como cada parte deve ser exibida: cor, fonte, tamanho, espaçamento, posição. Trocando só o CSS, a mesma página ganha outro visual, como mostra a seção [Mesmo HTML, dois visuais](#mesmo-html-dois-visuais).

- Não é uma linguagem de programação. Em vez de dar ordens passo a passo ao computador, você descreve o resultado que quer, e o navegador se encarrega de desenhá-lo.
- O CSS é formado por regras. O navegador lê as regras, descobre a quais elementos do HTML cada uma se aplica e muda a aparência desses elementos.
- As regras costumam ficar num arquivo separado, com extensão `.css`. Várias páginas podem usar o mesmo arquivo, então o visual é escrito uma vez só e vale para o site inteiro.

---

## Sintaxe da regra CSS

Cada regra diz quais elementos estilizar e como. A Figura 1 mostra as partes de uma regra:

![Figura 1: sintaxe da regra CSS](imgens/1.jpeg)

- Seletor: indica quais elementos HTML recebem o estilo. Na figura, `p` escolhe todos os parágrafos.
- Bloco de declarações: fica entre chaves `{ }` e reúne as declarações da regra.
- Declaração: uma propriedade CSS e o valor dela, separados por dois-pontos (`:`) e terminados por ponto e vírgula (`;`). Na figura, `text-align: center;` centraliza o texto, e `color: blue;` o deixa azul.

---

## Onde escrever o CSS

As regras CSS podem ficar em três lugares:

1. Inline: dentro da própria tag HTML, no atributo `style`.
2. Interno: no cabeçalho do documento HTML, dentro da tag `<style>`.
3. Externo: num arquivo `.css` separado, ligado às páginas HTML.

As três formas funcionam, mas só a externa é considerada boa prática, pelos motivos explicados em cada uma. Para testar os exemplos, siga os passos de [Como testar os exemplos](../HTML/README.md#como-testar-os-exemplos), na apostila de HTML. Para ver quais estilos o navegador aplicou a um elemento, clique nele com o botão direito e escolha **Inspecionar** (ou aperte **F12**): a ferramenta de inspeção mostra as regras CSS que valem para aquele elemento.

### CSS inline

O CSS é escrito direto no elemento HTML, no atributo `style`:

```html
<p style="text-align: right;">texto</p>
```

Evite esta forma. Ela mistura HTML com CSS e impede o reaproveitamento do estilo: cada elemento carrega as próprias declarações, e mudar o visual exige editar tag por tag.

Exemplo completo:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Página HTML com CSS</title>
</head>
<body>
    <h1 style="color:rgb(17, 128, 35)">CSS inline</h1>
    <p  style="color:deepskyblue; font-family:Verdana; text-align:center">Texto 1.</p>
    <p  style="color:brown; font-family:'Courier New'; text-align:right">Texto 2. </p>
</body>
</html>
```

![Figura 2: HTML com CSS inline](imgens/2.jpeg)

### CSS interno

O CSS fica dentro de um elemento `<style>`, geralmente na seção `<head>`:

```html
<head>
   <title>Página HTML com CSS</title>
   <style>
      p {
         color: blue;
         font-family: Verdana;
      }
   </style>
</head>
```

Também evite esta forma. O CSS fica no mesmo arquivo do HTML e não pode ser usado por outras páginas: cada página repete as regras, e uma mudança precisa ser feita em todas elas.

Exemplo completo:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Página HTML com CSS</title>
    <style>
        p {
            color: deepskyblue;
            font-family: Verdana;
            text-align: center;
        }
        h1 {
            color: rgb(17, 128, 35);
        }
    </style>
</head>
<body>
    <h1>CSS interno</h1>
    <p>Texto 1.</p>
    <p>Texto 2.</p>
</body>
</html>
```

![Figura 3: HTML com CSS interno](imgens/3.jpeg)

### CSS externo

O CSS fica num arquivo `.css` separado. Para ligar esse arquivo à página, coloque uma tag `<link>` no `<head>`. O atributo `href` traz o caminho do arquivo CSS, a partir da pasta da página HTML:

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

Esta é a boa prática. HTML e CSS ficam separados, e um único arquivo de estilo serve a todas as páginas do site: o estilo é escrito uma vez, e qualquer mudança nele vale para todas as páginas.

No exemplo completo, o arquivo CSS fica numa subpasta `css`, por isso o `href` é `css/style.css`. A estrutura de pastas fica assim:

```text
minha-pagina/
├── index.html
└── css/
    └── style.css
```

Arquivo `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Página HTML com CSS</title>
    <link href="css/style.css" rel="stylesheet" type="text/css"/>
</head>
<body>
    <h1>CSS externo</h1>
    <p>Texto 1.</p>
    <p>Texto 2.</p>
</body>
</html>
```

Arquivo `css/style.css`:

```css
p {
    color: deepskyblue;
    font-family: Verdana;
    text-align: center;
}

h1 {
    color: rgb(17, 128, 35);
}
```

![Figura 4: HTML com CSS externo](imgens/4.jpeg)

[Mais exemplos das três formas de escrever o CSS](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/01-estilos).

---

## Seletores

Os seletores escolhem os elementos HTML que recebem o estilo. Os tipos mais usados:

- Os seletores de elemento, de id e de classe escolhem elementos pelo nome da tag, pelo atributo `id` ou pelo atributo `class`.
- O agrupamento aplica as mesmas declarações a vários seletores de uma vez.
- Os seletores de combinação escolhem elementos pela posição em relação a outros, como as células que estão dentro de uma tabela.
- As pseudoclasses escolhem elementos num estado especial, como um link com o mouse em cima.
- Os pseudoelementos estilizam uma parte de um elemento, como a primeira letra de um parágrafo.

Mais exemplos de seletores no repositório:

- [Curso em Vídeo](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/05-seletores)
- [Udemy: Desenvolvedor Web Completo](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvedor%20web%20completo/01-seletores)
- [Udemy: Desenvolvimento Web Completo](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/02-Seletores)

### Seletor de elemento

Escolhe elementos pelo nome da tag:

- `p` escolhe todos os elementos `<p>`.
- `*`, o seletor universal, escolhe todos os elementos da página.

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      * { /* formatação para qualquer elemento HTML */
         font-family: Cambria, serif;
         color: darkolivegreen;
      }
      p { /* formatação para elemento HTML <p> */
         text-align: center;
         color: red;
      }
   </style>
</head>
<body>
   <h2>H2 é afetado pelo seletor *</h2>
   <h3>H3 também é afetado pelo seletor *</h3>
   <p>Todo parágrafo é afetado por estilo próprio.</p>
   <p id="para1">Eu também!</p>
   <p>E eu idem!</p>
</body>
</html>
```

Os títulos `<h2>` e `<h3>` recebem a fonte e a cor do seletor `*`. Os parágrafos também recebem a fonte do `*`, mas ficam vermelhos e centralizados. As duas regras definem `color`, e a regra `p` vence porque é mais específica: escolhe só parágrafos, enquanto `*` escolhe tudo.

![Figura 5: seletor de elemento](imgens/5.jpeg)

### Seletor de id

Escolhe um elemento pelo atributo `id`. Como o `id` é único na página, esse seletor estiliza um único elemento. Escreva `#` seguido do id:

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      #para1 {
         text-align: center;
         color: red;
      }
   </style>
</head>
<body>
   <p id="para1">Olá mundo!</p>
   <p>Este parágrafo não é afetado pelo estilo.</p>
</body>
</html>
```

![Figura 6: seletor de id](imgens/6.jpeg)

### Seletor de classe

Escolhe os elementos que têm uma classe no atributo `class`. Escreva um ponto (`.`) seguido do nome da classe. Ao contrário do id, a mesma classe pode estar em quantos elementos você quiser:

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      .center {
         text-align: center;
         color: red;
      }
   </style>
</head>
<body>
   <h1 class="center">Cabeçalho vermelho e centralizado</h1>
   <p class="center">Parágrafo vermelho e centralizado.</p>
</body>
</html>
```

![Figura 7: seletor de classe](imgens/7.jpeg)

Um elemento também pode ter mais de uma classe: basta separar os nomes por espaço, como em `class="center large"`. No exemplo a seguir, o seletor `p.center` junta elemento e classe e escolhe só os `<p>` que têm a classe `center`. Por isso o `<h1>`, que também tem essa classe, não é afetado.

```html
<!DOCTYPE html>
<html>
   <head>
      <style>
         p.center {
         text-align: center;
         color: red;
         }
         p.large {
         font-size: 300%;
         }
      </style>
   </head>
   <body>
      <h1 class="center">Este cabeçalho não será afetado</h1>
      <p class="center">Este parágrafo será vermelho e centralizado. </p>
      <p class="center large">Este parágrafo será vermelho, centralizado e na fonte grande (large). </p>
   </body>
</html>
```

![Figura 8: elemento com duas classes](imgens/8.jpeg)

### Agrupamento de seletores

Para aplicar as mesmas declarações a vários seletores, escreva-os separados por vírgula. Assim o bloco de declarações aparece uma vez só, em vez de se repetir para cada seletor:

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      h1, h2, p {
         text-align: center;
         color: red;
      }
   </style>
</head>
<body>
   <h1>Olá mundo!</h1>
   <h2>Cabeçalho menor!</h2>
   <p>Este é um parágrafo.</p>
</body>
</html>
```

![Figura 9: agrupamento de seletores](imgens/9.jpeg)

### Seletores de combinação

Um seletor de combinação escolhe elementos pela relação com outros elementos. Os dois mais comuns:

| Seletor | O que escolhe | Exemplo |
| --- | --- | --- |
| `A B` (com espaço) | Os elementos B que estão dentro de A, em qualquer nível | `#clientes td`: as células da tabela que tem o id `clientes` |
| `A > B` | Só os elementos B que são filhos diretos de A | `ul > li`: os itens do primeiro nível de uma lista |

Os exemplos das seções [Tabelas](#tabelas) e [Formulários](#formulários) usam o primeiro tipo, em `#clientes td` e `.campo .tag`.

### Pseudoclasses

Uma pseudoclasse escolhe um elemento quando ele está num estado especial: um link já visitado, um elemento com o mouse em cima, um campo de formulário selecionado. Escreva o seletor, dois-pontos e o nome da pseudoclasse:

```css
seletor:pseudoclasse { propriedade: valor; }
```

O exemplo muda a cor de um link conforme o estado dele:

```html
<!DOCTYPE html>
<html>
   <head>
      <style>
         a:link {    /* pseudoclasse p/ link NÃO VISITADO */
         color: red;
         }
         a:visited { /* pseudoclasse p/ link VISITADO*/
         color: green;
         }
         a:hover {   /* pseudoclasse p/ MOUSE SOBRE o link */
         color: hotpink;
         }
         a:active {  /* pseudoclasse p/ link no momento do CLIQUE */
         color: blue;
         }
      </style>
   </head>
   <body>
      <h2>Estilo para link, dependendo do seu estado</h2>
      <p><b><a href="https://developer.mozilla.org/pt-BR/" target="_blank">Este é um link</a></b></p>
   </body>
</html>
```

A ordem das regras importa: `a:hover` precisa vir depois de `a:link` e `a:visited`, e `a:active`, depois de `a:hover`. As quatro regras têm o mesmo peso, então, quando mais de uma vale ao mesmo tempo (um link visitado com o mouse em cima, por exemplo), vence a que foi escrita por último. Na ordem errada, as cores de `:hover` e `:active` podem nunca aparecer.

### Pseudoelementos

Um pseudoelemento estiliza uma parte de um elemento que não tem tag própria no HTML, como a primeira letra de um parágrafo. Ele funciona como um elemento a mais, criado só no CSS (daí o "pseudo"), sem mudar o HTML.

A sintaxe usa dois-pontos duplos (`::`). Nos quatro pseudoelementos mais antigos (`::before`, `::after`, `::first-letter` e `::first-line`), os navegadores também aceitam um só `:`, por compatibilidade com versões antigas do CSS.

| Pseudoelemento | O que faz |
| --- | --- |
| `::before` | Insere conteúdo antes do conteúdo do elemento |
| `::after` | Insere conteúdo depois do conteúdo do elemento |
| `::first-letter` | Estiliza a primeira letra de um bloco de texto |
| `::first-line` | Estiliza a primeira linha visível de um parágrafo |
| `::selection` | Estiliza o trecho de texto que o usuário seleciona |
| `::placeholder` | Estiliza o texto de dica (*placeholder*) dentro de um campo de formulário |

#### `::before` e `::after`

```css
p::before {
  content: "→ ";
  color: red;
}
```

Coloca uma seta vermelha antes do texto de todos os parágrafos, sem mudar o HTML. O `::before` e o `::after` só aparecem quando a regra tem a propriedade `content`, que define o que será inserido.

#### `::first-letter`

```css
p::first-letter {
  font-size: 2em;
  color: blue;
}
```

Deixa a primeira letra de cada parágrafo com o dobro do tamanho e azul, como nos livros antigos.

#### `::selection`

```css
::selection {
  background: yellow;
  color: black;
}
```

Muda as cores do texto que o usuário seleciona com o mouse: fundo amarelo e letra preta. Sem nada antes do `::`, a regra vale para a página inteira.

---

## Box model: a caixa de cada elemento

Quase todo elemento HTML é desenhado como uma caixa (*box*, em inglês). As caixas ficam lado a lado, uma embaixo da outra ou uma dentro da outra, e boa parte do trabalho com CSS consiste em definir o tamanho, as bordas e os espaçamentos delas. Esse modelo se chama *box model*. A Figura 10 mostra as camadas de uma caixa:

![Figura 10: as camadas da caixa de um elemento HTML](imgens/10.jpg)

De dentro para fora:

- Conteúdo (*content*): o texto, a imagem ou os elementos que a caixa guarda. Na figura, é o "bla bla bla" do centro. As propriedades `width` (largura) e `height` (altura) definem o tamanho do conteúdo, em pixels (`80px`) ou em porcentagem do elemento que contém a caixa (`50%`).
- Preenchimento (`padding`): o espaço entre o conteúdo e a borda.
- Borda (`border`): a linha em volta do preenchimento. Tem espessura, estilo e cor, como em `border: 2px solid black`.
- Contorno (`outline`): uma linha desenhada por fora da borda. É pouco usado. Ao contrário da borda, não ocupa espaço: é desenhado por cima da margem.
- Margem (`margin`): o espaço externo, entre a borda e os elementos vizinhos.

Uma `<div>` sem estilo tem só o conteúdo, sem preenchimento, borda, contorno ou margem. Outros elementos já vêm com espaçamentos definidos pelo navegador: o `<body>` tem margem de 8px, parágrafos e títulos têm margem em cima e embaixo, e as listas têm preenchimento à esquerda, onde ficam os marcadores.

Por padrão, `width` e `height` medem só o conteúdo, e o espaço que a caixa ocupa na tela é a soma de tudo. Um elemento com `width: 200px`, `padding: 20px` e `border: 2px solid black` ocupa 200 + 2 × 20 + 2 × 2 = 244 pixels de largura, sem contar a margem (o preenchimento e a borda entram duas vezes, uma de cada lado). Com a declaração `box-sizing: border-box`, `width` e `height` passam a incluir o preenchimento e a borda, e o mesmo elemento ocupa exatamente 200 pixels. O exemplo da seção [Formulários](#formulários) usa esse recurso.

Mais exemplos no repositório:

- [Caixas (Curso em Vídeo)](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/06-caixas)
- [Box model (Udemy)](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/01-box)
- [box-sizing](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/05-boxsizing)

### Tipos de caixa

Conforme o comportamento da caixa, o elemento é de um de dois tipos:

- Bloco (*block-level*): sempre começa numa linha nova e ocupa toda a largura do elemento que o contém. Se não estiver dentro de outra caixa, ocupa 100% da largura do `<body>`. O mais conhecido é a `<div>`; as tags semânticas do HTML5, como `<main>`, `<section>` e `<aside>`, também são de bloco.
- Linha (*inline-level*): não começa numa linha nova. Aparece no ponto exato em que foi escrito, no meio do texto, e ocupa só a largura do próprio conteúdo.

Alguns elementos de bloco:

```html
<address> <article> <aside> <blockquote> <dd> <div>
<dl> <dt> <fieldset> <figcaption> <figure> <footer>
<form> <h1> - <h6> <header> <hr> <li> <main>
<nav> <ol> <p> <pre> <section> <table> <ul>
```

Alguns elementos de linha:

```html
<a> <abbr> <b> <bdo> <br> <button>
<canvas> <cite> <code> <dfn> <em> <i>
<img> <input> <kbd> <label> <map> <object>
<output> <q> <samp> <select> <small> <span>
<strong> <sub> <sup> <textarea> <var> <video>
```

A propriedade `display` muda o tipo de qualquer elemento. `display: block` faz um elemento de linha se comportar como bloco. `display: inline-block` mantém o elemento na linha, mas faz ele aceitar largura e altura, que os elementos de linha comuns ignoram. O exemplo da seção [Mesmo HTML, dois visuais](#mesmo-html-dois-visuais) usa `inline-block` para dar a mesma largura a todos os rótulos do formulário.

### As tags div e span

As tags `<div>` e `<span>` agrupam outros elementos e não têm aparência própria. Qualquer conteúdo pode ficar dentro delas, e elas servem de alvo para:

- o CSS, por meio dos atributos `class` ou `id`;
- o JavaScript, que pode manipular o grupo inteiro.

A diferença está no tipo de caixa:

- A `<div>` é de bloco: agrupa elementos em blocos que ocupam a largura toda.
- A `<span>` é de linha: agrupa um trecho dentro de uma linha de texto. Para destacar algumas palavras no meio de um parágrafo, use `<span>`.

No exemplo da Figura 11, duas `<div>` com classes diferentes viram duas caixas com cores, bordas e espaçamentos próprios:

![Figura 11: duas caixas formatadas com a tag div](imgens/11.jpeg)

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      .texto1 {
         font-family: Arial, Helvetica, sans-serif;
         background-color: LightSeaGreen;
         color: white;
         border: 2px solid black;
         margin: 20px;
         padding: 20px;
      }
      .texto2 {
         font-family: "Lucida Console", "Courier New", monospace;
         background-color: Chocolate;
         color: white;
         border: 4px solid black;
         margin: 40px;
         padding: 40px; /* um valor para os quatro lados */
      }
   </style>
</head>
<body>
   <div class="texto1">
      <h2>Box 1</h2>
      <p>Verde marinho claro, borda 2px, margem 20px e padding 20px.</p>
   </div>
   <div class="texto2">
      <h2>Box 2</h2>
      <p>Chocolate, borda 4px, margem 40px e padding 40px.</p>
   </div>
</body>
</html>
```

Aqui, `padding`, `margin` e `border` receberam um valor só, aplicado aos quatro lados da caixa (superior, direito, inferior e esquerdo). As seções [Propriedade padding](#propriedade-padding) e [Propriedade margin](#propriedade-margin) mostram como definir um valor para cada lado.

### Tags semânticas de agrupamento

Antes do HTML5, as únicas tags genéricas de agrupamento eram a `<div>`, de bloco, e a `<span>`, de linha. Elas agrupam elementos, mas não dizem nada sobre o grupo. O HTML5 trouxe as tags semânticas de agrupamento, que funcionam como a `<div>`, mas dizem qual parte da página cada grupo representa. Isso ajuda leitores de tela, sites de busca e quem lê o código. A `<div>` e a `<span>` não ficaram obsoletas: continuam sendo usadas quando nenhuma tag semântica descreve o grupo.

As principais:

- `<header>`: cabeçalho do site inteiro, de uma seção ou de um artigo. Costuma reunir títulos (`<h1>` a `<h6>`), logotipo, busca, login e, muitas vezes, o menu de navegação.
- `<nav>`: área com os links de navegação entre as páginas do site. Pode ficar dentro de um `<header>`.
- `<main>`: o conteúdo principal da página. Normalmente reúne as seções, os artigos e os conteúdos periféricos.
- `<section>`: uma seção da página. Segundo a documentação oficial do W3C, "uma seção é um agrupamento temático de conteúdos, tipicamente com um cabeçalho". Pode ter o conteúdo direto no corpo ou dividi-lo em artigos.
- `<article>`: um conteúdo que faz sentido lido sozinho, sobre um mesmo assunto, como um post de blog ou de fórum ou uma notícia.
- `<aside>`: conteúdo periférico, que complementa o conteúdo principal de um artigo ou seção. Costuma ficar ao lado do texto ou no meio dele.
- `<footer>`: rodapé do site, de uma seção ou de um artigo. Traz informações sobre o conteúdo, e não o conteúdo em si: autoria, links extras, mapa do site, documentos relacionados.

### Propriedade padding

O `padding` aceita de um a quatro valores. Com quatro, a ordem é a dos ponteiros do relógio, começando por cima: superior, direito, inferior, esquerdo. Com menos valores, os lados que faltam repetem outro lado: o esquerdo copia o direito, o inferior copia o superior, e um valor sozinho vale para os quatro lados.

| Declaração | Resultado |
| --- | --- |
| `padding: 25px 50px 75px 100px;` | superior 25px, direito 50px, inferior 75px, esquerdo 100px |
| `padding: 25px 50px 75px;` | superior 25px, direito e esquerdo 50px, inferior 75px |
| `padding: 25px 50px;` | superior e inferior 25px, direito e esquerdo 50px |
| `padding: 25px;` | 25px nos quatro lados |

```html
<!DOCTYPE html>
<html>
   <head>
      <style>
         div {
         border: 1px solid black;
         padding: 25px 50px 75px 100px;
         background-color: lightgreen;
         }
      </style>
   </head>
   <body>
      <h2>Propriedade Padding</h2>
      <div>O elemento div tem padding superior = 25px, padding direito = 50px, padding inferior = 75px, padding esquerdo = 100px. </div>
   </body>
</html>
```

![Figura 12: padding com um valor diferente para cada lado](imgens/12.jpeg)

Também dá para definir cada lado com uma propriedade própria. Elas podem ser usadas juntas ou sozinhas:

- `padding-top`
- `padding-right`
- `padding-bottom`
- `padding-left`

### Propriedade margin

A `margin` segue a mesma regra de um a quatro valores do `padding`:

| Declaração | Resultado |
| --- | --- |
| `margin: 25px 50px 75px 100px;` | superior 25px, direito 50px, inferior 75px, esquerdo 100px |
| `margin: 25px 50px 75px;` | superior 25px, direito e esquerdo 50px, inferior 75px |
| `margin: 25px 50px;` | superior e inferior 25px, direito e esquerdo 50px |
| `margin: 25px;` | 25px nos quatro lados |

No exemplo, a linha horizontal (`<hr>`) depois da `div` deixa ver a margem inferior de 75px:

```html
<!DOCTYPE html>
<html>
   <head>
      <style>
         div {
         border: 1px solid black;
         margin: 25px 50px 75px;
         background-color: lightgreen;
         }
      </style>
   </head>
   <body>
      <h2>Propriedade Margin</h2>
      <div>O elemento div tem margin superior = 25px, margin direito e esquerdo = 50px, margin inferior = 75px. </div>
      <hr>
   </body>
</html>
```

![Figura 13: margin com valores diferentes para os lados](imgens/13.jpeg)

Cada lado também tem a sua propriedade:

- `margin-top`
- `margin-right`
- `margin-bottom`
- `margin-left`

---

## Posicionamento

A propriedade `position` define como um elemento é posicionado na página: seguindo o fluxo normal do HTML, um elemento depois do outro, ou fora dele, em relação a outro elemento ou à janela do navegador. As propriedades `top`, `right`, `bottom` e `left` dizem para onde mover o elemento, e só funcionam quando `position` tem um valor diferente de `static`.

| Valor | Como o elemento se comporta | Uso típico |
| --- | --- | --- |
| `static` | O padrão. Segue o fluxo normal e ignora `top`, `right`, `bottom` e `left`. | Quase todos os elementos |
| `relative` | Continua no fluxo, com o espaço original reservado, mas pode ser deslocado em relação à posição em que estaria. Também passa a aceitar `z-index` (a ordem de empilhamento) e serve de referência para filhos com `absolute`. | Pequenos ajustes e referência para elementos `absolute` |
| `absolute` | Sai do fluxo: os outros elementos se comportam como se ele não existisse. É posicionado em relação ao ancestral posicionado mais próximo, isto é, o primeiro elemento acima dele com `position` diferente de `static`. Se não houver nenhum, a referência é a própria página. | Sobrepor um elemento a outro com precisão |
| `fixed` | Também sai do fluxo, mas é posicionado em relação à janela do navegador e fica parado mesmo quando a página rola. | Barras de menu fixas, botão "voltar ao topo" |
| `sticky` | Rola com a página até atingir a posição definida e então gruda ali. Precisa de pelo menos uma das propriedades `top`, `right`, `bottom` ou `left` (em geral, `top: 0`) e pode não funcionar se algum elemento acima dele tiver `overflow: hidden`. | Cabeçalhos que acompanham a rolagem |

No exemplo, o selo "Novo" vai para o canto superior direito do cartão. O cartão tem `position: relative` e por isso é o ancestral posicionado mais próximo do selo. Sem essa declaração, o selo iria para o canto superior direito da página.

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      .cartao {
         position: relative;
         width: 200px;
         height: 100px;
         border: 1px solid black;
      }
      .selo {
         position: absolute;
         top: 0;
         right: 0;
         background-color: gold;
      }
   </style>
</head>
<body>
   <div class="cartao">
      Cartão
      <span class="selo">Novo</span>
   </div>
</body>
</html>
```

[Mais exemplos de posicionamento](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvedor%20web%20completo/03-posicionamento).

---

## Variáveis CSS

As variáveis CSS, também chamadas de propriedades personalizadas (*custom properties*), guardam valores que se repetem no CSS, como cores, tamanhos e fontes. Se o valor mudar, você altera a variável num lugar só, e a mudança vale para todas as regras que a usam.

### Como criar uma variável

O nome da variável sempre começa com dois hífens (`--`). Em geral, as variáveis ficam no seletor `:root`, que escolhe o elemento raiz da página (o `<html>`); assim, valem para a página inteira:

```css
:root {
  --cor-principal: #3498db;
  --tamanho-fonte: 16px;
}
```

### Como usar uma variável

A função `var()` aplica o valor da variável:

```css
body {
  background-color: var(--cor-principal);
  font-size: var(--tamanho-fonte);
}
```

Um exemplo com três variáveis:

```css
:root {
  --fundo: #f0f0f0;
  --texto: #333;
  --padding: 20px;
}

.container {
  background: var(--fundo);
  color: var(--texto);
  padding: var(--padding);
}
```

Para trocar o tema dessa página, basta mudar os valores no `:root`.

### Valor padrão

A função `var()` aceita um segundo valor, usado quando a variável não existe:

```css
color: var(--cor-secundaria, blue);
```

Se `--cor-secundaria` não estiver definida, a cor será `blue`.

### Compatibilidade

As variáveis CSS funcionam em todos os navegadores atuais (Chrome, Firefox, Edge, Safari). O único que não as reconhecia era o Internet Explorer, aposentado pela Microsoft em 2022.

[Mais exemplos de variáveis](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/07-vari%C3%A1veis).

---

## Formatação de texto

Estas são as propriedades mais usadas para formatar texto:

| Propriedade | O que faz | Valores comuns |
| --- | --- | --- |
| `color` | Cor do texto | Nome (`white`), hexadecimal (`#3d5c5c`) ou `rgb(17, 128, 35)` |
| `background-color` | Cor de fundo do elemento | Os mesmos de `color` |
| `text-align` | Alinhamento horizontal do texto | `left`, `center`, `right`, `justify` |
| `text-decoration` | Linha de decoração no texto | `underline` (embaixo), `overline` (em cima), `line-through` (riscado), `none` (nenhuma) |
| `text-transform` | Maiúsculas e minúsculas | `uppercase` (tudo maiúsculo), `lowercase` (tudo minúsculo), `capitalize` (inicial maiúscula) |
| `font-family` | Fonte do texto | Uma lista, como `Arial, Helvetica, sans-serif` |

Em `font-family`, escreva várias fontes separadas por vírgula. O navegador usa a primeira que estiver instalada no computador do usuário. A última da lista costuma ser uma família genérica (`serif`, `sans-serif` ou `monospace`), que sempre existe. Nomes com espaço vão entre aspas, como `"Lucida Console"`.

```html
<!DOCTYPE html>
<html>
<head>
   <style>
      body {
         background-color: lightgrey;
         color: blue;
      }
      .p1 {
         font-family: "Lucida Console", "Courier New", monospace;
         text-transform: uppercase;
         text-decoration: overline underline;
         background-color: lightgreen;
         color: black;
      }
   </style>
</head>
<body>
   <h1>CSS Formatação de Texto</h1>
   <p class="p1">Parágrafo formatado.</p>
   <p>Parágrafo sem formatação própria.</p>
</body>
</html>
```

A regra `body` dá fundo cinza e texto azul à página toda. O parágrafo com a classe `p1` troca essas cores e ganha fonte monoespaçada, letras maiúsculas e duas linhas, uma acima e outra abaixo do texto. O outro parágrafo não tem regra própria e herda o azul do `body`.

![Figura 14: formatação de texto](imgens/14.jpeg)

Mais exemplos no repositório:

- [Cores](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/02-cores)
- [Tipografia e fontes](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/03-tipografia%28fontes%29)
- [Alinhamento](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/04-alinhamento)

---

## Tabelas

O exemplo formata uma tabela de clientes. Todas as regras começam pelo id `clientes`, então só essa tabela é afetada, e as tags da tabela (`<tr>`, `<th>`, `<td>`) não têm nenhum estilo no HTML. Para mudar o visual, basta editar o CSS.

```html
<!DOCTYPE html>
<html>
<head>
<style>
#clientes {
  font-family: Arial, Helvetica;
  border-collapse: collapse;
  width: 100%;
}
#clientes td, #clientes th {
  border: 1px solid #ddd;
  padding: 8px;
}

#clientes tr:nth-child(even) {
  background-color: #e0ebeb;
}
#clientes tr:hover {
  background-color: #ddd;
}
#clientes th {
  padding-top: 12px;
  padding-bottom: 12px;
  text-align: center;
  background-color: #3d5c5c;
  color: white;
}
</style>
</head>
<body>
<h1>Tabela Personalizada</h1>
<table id="clientes">
  <tr>
    <th>Nome</th>
    <th>País</th>
  </tr>
  <tr>
    <td>Maria Flores</td>
    <td>Brasil</td>
  </tr>
  <tr>
    <td>Caroline Summers</td>
    <td>EUA</td>
  </tr>
  <tr>
    <td>Francisco Lopez</td>
    <td>Argentina</td>
  </tr>
  <tr>
    <td>Arthur Wood</td>
    <td>Inglaterra</td>
  </tr>
</table>
</body>
</html>
```

O que cada regra faz:

- `border-collapse: collapse` junta as bordas de células vizinhas numa linha só. Sem essa declaração, cada célula tem a própria borda, e as linhas aparecem duplas.
- `#clientes td, #clientes th` agrupa dois [seletores de combinação](#seletores-de-combinação): as células de dados e as de cabeçalho dentro da tabela `clientes`.
- `tr:nth-child(even)` é uma pseudoclasse que escolhe as linhas pares (*even*, em inglês; `odd` escolhe as ímpares). Pintar uma linha sim, outra não facilita a leitura.
- `tr:hover` destaca a linha que está com o mouse em cima.

![Figura 15: tabela formatada com CSS](imgens/15.jpeg)

---

## Formulários

O CSS deixa os campos de formulário mais legíveis e fáceis de usar. O exemplo usa o seletor de atributo, que escolhe elementos pelo valor de um atributo: `input[type=text]` escolhe só os `<input>` do tipo texto, e `input[type=submit]`, só o botão de envio.

```html
<!DOCTYPE html>
<html>
<head>
<style>
input[type=text], select {
  width: 100%;
  padding: 12px 20px;
  margin: 8px 0;
  display: inline-block;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box;
}
input[type=submit] {
  width: 100%;
  background-color: #3d5c5c;
  color: white;
  padding: 14px 20px;
  margin: 8px 0;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
input[type=submit]:hover {
  background-color: #73978C;
}
div {
  border-radius: 5px;
  background-color: #f2f2f2;
  font-family: Arial, Helvetica;
  padding: 20px;
}
</style>
</head>
<body>
<h3>Usando CSS em Formulário</h3>
<div>
  <form action="action_page.php">
    <label for="nome">Nome</label>
    <input type="text" id="nome" name="nome" placeholder="Seu nome..">

    <label for="snome">Sobrenome</label>
    <input type="text" id="snome" name="snome" placeholder="Seu sobrenome..">

    <label for="pais">País</label>
    <select id="pais" name="pais">
      <option value="brasil">Brasil</option>
      <option value="eua">EUA</option>
    </select>
    <br><br>
    <input type="submit" value="Enviar">
  </form>
</div>
</body>
</html>
```

O que este exemplo traz de novo:

- `box-sizing: border-box` faz a largura de 100% incluir o preenchimento e a borda, como explicado em [Box model](#box-model-a-caixa-de-cada-elemento). Sem isso, os campos ficariam mais largos que a caixa cinza.
- `border-radius` arredonda os cantos da caixa.
- `cursor: pointer` mostra a mãozinha quando o mouse passa sobre o botão.
- `input[type=submit]:hover` junta um seletor de atributo e uma pseudoclasse: muda a cor do botão quando o mouse está sobre ele.

O arquivo `action_page.php`, indicado no `action`, não faz parte do exemplo: ao clicar em Enviar, o navegador mostra uma página de erro. O exemplo serve para mostrar o visual do formulário, e não o envio.

![Figura 16: formulário formatado com CSS](imgens/16.jpeg)

[Mais exemplos de formulários com CSS](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/03-formul%C3%A1rios).

### Mesmo HTML, dois visuais

Quando toda a formatação fica num CSS externo, dá para trocar o visual inteiro de uma página sem mexer no HTML. O HTML só estrutura os elementos e marca com o atributo `class` os grupos que o CSS vai estilizar (`formulario`, `campo` e `tag`). As Figuras 17 e 18 mostram o mesmo formulário com dois arquivos CSS diferentes:

![Figura 17: formulário com o primeiro arquivo CSS](imgens/17.jpeg)

![Figura 18: o mesmo formulário com o segundo arquivo CSS](imgens/18.jpeg)

O exemplo tem duas páginas e dois arquivos de estilo:

```text
formulario/
├── form.html          ← o formulário
├── form_action.html   ← a página aberta depois do envio
└── css/
    ├── styleForm1.css ← visual da Figura 17
    └── styleForm2.css ← visual da Figura 18
```

As duas páginas começam ligadas ao `styleForm1.css`. Para ver o outro visual, troque, nas duas, o `href` do `<link>` de `css/styleForm1.css` para `css/styleForm2.css`.

Ao clicar em Enviar, o navegador abre a página do `action`, `form_action.html`. Como o formulário não define o `method`, o envio usa GET, e os dados aparecem no fim da URL. Todos os campos têm o atributo `required`: o navegador não envia o formulário enquanto algum deles estiver vazio.

Arquivo `form.html`:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="css/styleForm1.css">
    <title>Formulário com CSS</title>
</head>

<body>
    <div class="formulario">
        <h2>Formatação de Formulário</h2>
        <form action="form_action.html">
            <div class="campo">
                <span class="tag"><label for="nome">Nome:</label></span>
                <input type="text" id="nome" name="nome" placeholder="Seu nome.." required>
            </div>
            <div class="campo">
                <span class="tag"><label for="s_nome">Sobrenome:</label></span>
                <input type="text" id="s_nome" name="s_nome" placeholder="Seu sobrenome.." required>
            </div>
            <div class="campo">
                <span class="tag"><label for="pais">País:</label></span>
                <select id="pais" name="pais" required>
                    <option value="" disabled selected>Seu país.. </option>
                    <option value="brasil">Brasil</option>
                    <option value="eua">EUA</option>
                    <option value="argentina">Argentina</option>
                    <option value="outro">Outro</option>
                </select>
            </div>
            <div class="campo">
                <span class="tag"><label for="email">E-mail:</label></span>
                <input type="email" id="email" name="email" placeholder="nome@email.com" required>
            </div>
            <div class="campo">
                <span class="tag"><label for="senha">Senha:</label></span>
                <input type="password" id="senha" name="senha" placeholder="Sua senha..." required>
            </div>
            <div class="campo">
                <input type="submit" value="Enviar">
            </div>
        </form>
    </div>

</body>

</html>
```

Arquivo `form_action.html`:

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="css/styleForm1.css">
    <title>Formulário com CSS</title>
</head>
<body>
    <div class="formulario">
        <h2>Formatação de Formulário</h2>
            <div class="campo">
                <h4>Parabéns, você preencheu o formulário!</h4>
            </div>
    </div>
</body>
</html>
```

Arquivo `css/styleForm1.css` (Figura 17):

```css
* {
    margin: 2px;
    padding: 2px;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
body {
    background-color: #eeeeee;
    justify-content: center;
}
h2 {
    color: #697b98;
    text-align: center;
}
input[type=submit] {
    width: 100%;
    background-color: #697b98;
    color: white;
    padding: 14px 20px;
    margin: 8px 0;
    border: none;
    border-radius: 8px;
    text-transform: uppercase;
    text-align: center;
    font-weight: 700;
    letter-spacing: 1px;
    cursor: pointer;
}
.formulario {
    position: relative;
    width: 100%;
    max-width: 500px;
    min-height: 300px;
    margin: 50px;
    background: #fff;
    box-shadow: 0 35px 55px rgba(0, 0, 0, 0.3);
}
.campo {
    margin: 10px;
}
.campo .tag {
    width: 100px;
    display: inline-block;
    background: rgb(210, 230, 244);
    margin-left: 30px;
    font-weight: 500;
}
```

Arquivo `css/styleForm2.css` (Figura 18):

```css
* {
    margin: 2px;
    padding: 2px;
    font-family: 'Courier New', Courier, monospace;
    font-size: medium;
}
body {
    background-color: #efd5d5;
    justify-content: center;
}
h2 {
    color: #753636;
    font-size: xx-large;
    text-align: center;
}
input {
    padding: 6px 6px;
    background-color: #f7eded;
    border: none;
    border-bottom: solid 2px #753636;
}
select {
    padding: 6px 6px;
    background-color: #f7eded;
    border: none;
    border-bottom: solid 2px #753636;
}
input[type=submit] {
    width: 60%;
    background-color: #753636;
    color: white;
    padding: 15px 15px;
    margin: 8px 0;
    border: none;
    border-radius: 30px;
    text-align: center;
    font-weight: 500;
    letter-spacing: 10px;
    margin-left: 70px;
}
.formulario {
    position: relative;
    width: 100%;
    max-width: 500px;
    min-height: 300px;
    margin: 50px;
    background: #fff;
    box-shadow: 0 35px 55px rgba(0, 0, 0, 0.3);
}
.campo {
    margin: 10px;
}
.campo .tag {
    width: 100px;
    padding: 6px 6px;
    display: inline-block;
    background: rgb(212, 141, 141);
    color: white;
    margin-left: 70px;
    font-weight: 700;
    border: none;
    border-radius: 20px;
}
```

Os dois arquivos estilizam as mesmas classes (`formulario`, `campo` e `tag`). O segundo também tem regras para `input` e `select`, que trocam a caixa dos campos por uma linha embaixo deles. O resto da diferença está nos valores: cores, fonte, cantos arredondados (`border-radius`) e o espaçamento entre as letras do botão (`letter-spacing`).

---

## Outros temas com exemplos no repositório

Estes temas ainda não têm texto nesta apostila, mas têm exemplos prontos nas pastas do repositório:

- [Responsividade](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/08-responsividade): a capacidade de a página se adaptar ao tamanho e ao formato da tela.
- [Media queries](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/10-mediaquery): regras que só valem em certas condições, como uma largura mínima de tela. Inclui um menu responsivo e uma tela de login.
- [Imagens de fundo](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Curso_em_V%C3%ADdeo/09-imagens-fundo): imagem atrás do conteúdo, com posicionamento e centralização.
- [Layout em colunas](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvedor%20web%20completo/02-colunas): página em três colunas, montada com `float`.
- [Overflow](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvedor%20web%20completo/04-overflow): o que fazer com o conteúdo que não cabe na caixa.
- [Normalize](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/04-normalize): um CSS que elimina as diferenças de exibição entre navegadores.
- [Animação](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/06-anima%C3%A7%C3%A3o): animações com `@keyframes`.
- [Flexbox](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/07-flexbox): layout que distribui os elementos em linha ou em coluna.
- [Bootstrap 4](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/CSS/material_didatico/Udemy/Desenvolvimento%20Web%20Completo%202022/BOOTSTRAP-4): biblioteca de componentes prontos, em 20 lições, do texto ao carrossel.
