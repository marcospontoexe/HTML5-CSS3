# Apostila de HTML

Anotações de estudo sobre HTML, a linguagem que organiza o conteúdo das páginas web. O texto foi escrito para quem está começando: parte da estrutura de um documento e chega aos formulários e ao envio de dados com GET e POST. Os temas vêm com exemplos para copiar, salvar e abrir no navegador, e a maioria das seções termina com um link para a pasta do repositório que tem mais exemplos do mesmo tema.

## Índice

- [O que é HTML](#o-que-é-html)
- [Como testar os exemplos](#como-testar-os-exemplos)
- [Estrutura do documento](#estrutura-do-documento)
- [Comentários](#comentários)
- [Títulos](#títulos)
- [Imagens](#imagens)
- [Links](#links)
- [Listas](#listas)
- [Tabelas](#tabelas)
- [Formatação de texto](#formatação-de-texto)
- [Formulários](#formulários)
  - [Atributos da tag form](#atributos-da-tag-form)
  - [Tipos de campo input](#tipos-de-campo-input)
  - [Envio dos dados: GET e POST](#envio-dos-dados-get-e-post)

---

## O que é HTML

HTML (*HyperText Markup Language*, ou linguagem de marcação de hipertexto) é a linguagem que estrutura as páginas web. Ela diz ao navegador o que é cada parte do conteúdo: um título, um parágrafo, uma imagem, uma lista, uma tabela, um formulário. A aparência (cores, fontes, espaçamentos) fica por conta do CSS, assunto da [apostila de CSS](../CSS/README.md).

Hipertexto é um texto de leitura não linear. Em vez de seguir do começo ao fim, o leitor salta para outros textos, imagens, vídeos e áudios por meio de links. A web (*World Wide Web*), proposta pelo cientista britânico Tim Berners-Lee em 1989, é um enorme conjunto de hipertextos ligados entre si. Ela funciona sobre a internet, a rede que conecta computadores do mundo inteiro, no modelo cliente-servidor: o navegador (o cliente) pede uma página, e o computador que guarda essa página (o servidor) a envia de volta.

O que define o HTML:

- Não é uma linguagem de programação. Não tem condicionais (*if/else*), laços de repetição (*for/while*) nem funções: só marca o conteúdo.
- É uma linguagem de marcação. Cada trecho do conteúdo fica entre marcações chamadas *tags* (etiquetas, em inglês), que indicam o papel daquele trecho.
- Quem interpreta o HTML é o navegador. Ele lê o código e renderiza a página, isto é, transforma as tags no que aparece na tela.

---

## Como testar os exemplos

Um documento HTML é um arquivo de texto com extensão `.html`, então qualquer editor de texto serve, até o Bloco de Notas. Ainda assim, compensa usar um ambiente de desenvolvimento (IDE, do inglês *Integrated Development Environment*): ele colore o código, completa as tags, aponta erros e serve também para as linguagens que costumam vir depois, como JavaScript, PHP e SQL. A recomendação desta apostila é o [Visual Studio Code](https://code.visualstudio.com/download), gratuito.

Para testar um exemplo:

1. Crie uma pasta para os testes e abra essa pasta no VS Code (menu **File > Open Folder**).
2. Crie um arquivo com extensão `.html`, por exemplo `teste.html`, e cole nele o código do exemplo.
3. Salve o arquivo e abra-o no navegador com dois cliques. A página deve aparecer como na figura da seção.
4. Para ver o efeito de uma mudança, altere o código, salve e recarregue a página no navegador (tecla **F5**).

Para ficarem curtos, alguns exemplos não têm o `<head>`. Se os acentos aparecerem trocados na tela (`Ã©` no lugar de `é`, por exemplo), acrescente o `<head>` com a linha `<meta charset="UTF-8">`, explicada na seção seguinte.

---

## Estrutura do documento

Um documento HTML é formado por elementos. Cada elemento começa com uma tag de abertura e termina com uma tag de fechamento, e o conteúdo fica entre as duas. As tags são escritas entre os sinais `<` e `>`, e a de fechamento leva uma barra antes do nome: `<p>` abre um parágrafo e `</p>` o fecha.

![Figura 1: elemento HTML](imagens/1.jpeg)

> **Figura 1:** Elemento HTML.

Todo documento HTML segue a mesma estrutura básica, mostrada na Figura 2.

![Figura 2: estrutura fundamental de um documento HTML](imagens/2.jpeg)

> **Figura 2:** Estrutura fundamental de um documento HTML.

O código a seguir é um documento completo com essa estrutura:

```html
<!DOCTYPE html>
<html lang="pt-br">
  <head>
    <meta charset="UTF-8">
    <title>Minha primeira página HTML</title>
  </head>
  <body>
    <h1>Primeiro cabeçalho da página</h1>
    <p>Primeiro parágrafo.</p>
    <p>Segundo parágrafo.</p>
  </body>
</html>
```

O que cada parte faz:

- `<!DOCTYPE html>`: a declaração do tipo de documento (*doctype*). Avisa ao navegador que o arquivo usa HTML5. Fica na primeira linha, antes de tudo.
- `<html>` e `</html>`: abrem e fecham o documento; todas as outras tags ficam entre elas. O `lang="pt-br"`, que não aparece na Figura 2, é um atributo: uma informação extra escrita dentro da tag de abertura, no formato `nome="valor"`. Este informa o idioma da página e ajuda leitores de tela e tradutores automáticos.
- `<head>` e `</head>`: delimitam o cabeçalho do documento, que guarda informações sobre a página e não aparece no corpo dela. Vem logo depois de `<html>`.
- `<meta charset="UTF-8">`: uma tag de metadados, ou seja, de informações sobre a página, invisíveis para quem a visita. Esta indica a codificação de caracteres do arquivo. A UTF-8 (*UCS Transformation Format 8*) é a mais usada na web e mostra corretamente acentos e cedilha. Os metadados ficam sempre dentro do `<head>`.
- `<title>` e `</title>`: o título da página, que aparece na aba do navegador e é usado pelos sites de busca para indexar a página. Também fica dentro do `<head>`.
- `<body>` e `</body>`: delimitam o corpo do documento, com tudo o que aparece na tela. O `</body>` vem logo antes do `</html>`.
- `<h1>` e `<p>`: um título e dois parágrafos, o conteúdo propriamente dito. As próximas seções apresentam esses e outros elementos.

Mais exemplos no repositório:

- [Sintaxe básica](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/1-sintaxe)
- [Emojis](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/3-emoji)
- [iframe, o elemento que mostra outra página dentro da página atual](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/10-Iframe)

---

## Comentários

Comentários explicam o código sem interferir nele: o navegador os ignora. Cada linguagem tem os próprios delimitadores:

- No HTML, o comentário fica entre `<!--` e `-->`.
- No CSS, entre `/*` e `*/`.
- No JavaScript, entre `/*` e `*/` quando ocupa várias linhas, ou depois de `//` até o fim da linha.

```html
<!-- Este comentário não aparece na página -->
<p>Este parágrafo aparece.</p>
```

O exemplo da seção [Tabelas](#tabelas) usa comentários de HTML e de CSS no mesmo arquivo.

---

## Títulos

Os títulos (*headings*) vão de `<h1>` a `<h6>`. O `<h1>` é o título de nível mais alto, o mais importante da página, e o `<h6>` é o de nível mais baixo. O navegador mostra cada nível com uma fonte menor que a do anterior.

```html
<!DOCTYPE html>
<html>
   <body>
      <h1>Este é o heading 1</h1>
      <h2>Este é o heading 2</h2>
      <h3>Este é o heading 3</h3>
      <h4>Este é o heading 4</h4>
      <h5>Este é o heading 5</h5>
      <h6>Este é o heading 6</h6>
   </body>
</html>
```

![Figura 3: títulos de h1 a h6 no navegador](imagens/3.jpeg)

> **Figura 3:** Títulos de `<h1>` a `<h6>`.

[Mais exemplos de títulos](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/4-T%C3%ADtulos).

---

## Imagens

A tag `<img>` insere uma imagem na página. Ela não tem tag de fechamento: tudo o que precisa vai nos atributos.

- `src`: o caminho do arquivo da imagem.
- `alt`: um texto alternativo que descreve a imagem. Aparece no lugar dela quando o arquivo não carrega e é lido em voz alta pelos leitores de tela, usados por pessoas cegas ou com baixa visão.
- `width` e `height`: a largura e a altura da imagem, em pixels.

![Figura 4: atributos da tag img](imagens/4.jpeg)

> **Figura 4:** Atributos da tag `<img>`.

No exemplo, as imagens ficam numa subpasta `figuras`, ao lado do arquivo HTML. Para testar, crie essa pasta e coloque nela duas imagens com os nomes `cavalos.jpg` e `praia.jpg`.

```html
<!DOCTYPE html>
<html>
   <body>
      <h2>HTML Image</h2>
      <img src="figuras/cavalos.jpg" alt="Passeio a cavalo." width="289" height="192">
      <h2>HTML Image</h2>
      <img src="figuras/praia.jpg" alt="Férias na praia." width="289" height="192">
   </body>
</html>
```

Para ver o `alt` funcionando, troque o nome de um dos arquivos no `src` por um que não existe: o navegador não encontra a imagem e mostra o texto alternativo no lugar dela, como no lado direito da Figura 5.

![Figura 5: as imagens no navegador e o texto alternativo de uma imagem não encontrada](imagens/5.jpeg)

> **Figura 5:** À esquerda, as duas imagens carregadas. À direita, o texto alternativo no lugar da imagem que não foi encontrada.

Mais exemplos no repositório:

- [Imagens](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/2-imagens)
- [Imagens dinâmicas, áudio e vídeo](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/8-m%C3%ADdias)

---

## Links

Links ligam a página a outros documentos. São criados com a tag `<a>` (de *anchor*, âncora em inglês): quando o usuário clica no link, o navegador abre o documento indicado.

![Figura 6: atributos da tag a](imagens/6.jpeg)

> **Figura 6:** Atributos da tag `<a>`.

| Atributo | O que faz |
| --- | --- |
| `href` | O destino do link. É o atributo principal: sem ele, a tag `<a>` não leva a lugar nenhum. |
| `title` | Texto de dica que aparece quando o mouse passa sobre o link. |
| `target` | Onde abrir o destino. `_self`, o padrão, abre na mesma janela ou aba. `_blank` abre numa nova janela ou aba. |

O destino do `href` pode ser escrito de três jeitos, e o exemplo usa os três:

- URL absoluta: o endereço completo, com protocolo e domínio, como `https://google.com/`.
- URL relativa: só o caminho a partir da pasta da página atual. `images.html` aponta para um arquivo que está na mesma pasta.
- Link de e-mail, que começa com `mailto:`: abre o programa de e-mail do usuário com uma mensagem nova para o endereço indicado.

```html
<!DOCTYPE html>
<html>
  <body>
    <h2>URLs absolutas</h2>
    <p><a href="https://google.com/" target="_blank" title="Google">Site do Google</a></p>
    <p><a href="https://pucpr.br/" target="_blank" title="PUCPR">Site da PUCPR</a></p>
    <h2>URL relativas</h2>
    <p><a href="images.html" title="Teste de imagens">Images</a></p>
    <p><a href="headings.html" title="Teste de cabeçalhos">Headings</a></p>
    <h2>Link para e-mail</h2>
    <p><a href="mailto:nome.sobrenome@example.com">Envie um e-mail</a></p>
  </body>
</html>
```

Os dois links relativos só funcionam se existirem os arquivos `headings.html` e `images.html` na mesma pasta. Salve com esses nomes os exemplos das seções [Títulos](#títulos) e [Imagens](#imagens) para testá-los.

![Figura 7: os três tipos de link no navegador](imagens/7.jpeg)

> **Figura 7:** URLs absolutas, URLs relativas e link de e-mail.

[Mais exemplos de links](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/7-Links).

---

## Listas

Uma lista agrupa itens relacionados. O HTML tem três tipos:

- Lista não ordenada (*unordered list*): fica entre `<ul>` e `</ul>`, e cada item, entre `<li>` e `</li>`. O navegador marca os itens com bolinhas.
- Lista ordenada (*ordered list*): fica entre `<ol>` e `</ol>`, com itens também em `<li>`. O navegador numera os itens.
- Lista de descrição (*description list*): fica entre `<dl>` e `</dl>`. Cada termo vai entre `<dt>` e `</dt>`, e a descrição dele, entre `<dd>` e `</dd>`.

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Lista Não Ordenadas</h2>
    <ul>
        <li>Café</li>
        <li>Chá</li>
        <li>Leite</li>
    </ul>
    <h2>Lista Ordenadas</h2>
    <ol>
        <li>Café</li>
        <li>Chá</li>
        <li>Leite</li>
    </ol>
    <h2>Lista de Definição</h2>
    <dl>
        <dt>Café</dt>
        <dd>- Bebida quente, produzida a partir dos grãos torrados do café.</dd>
        <dt>Chá</dt>
        <dd>- Bebida quente, preparada pela infusão de folhas.</dd>
        <dt>Leite</dt>
        <dd>- Bebida gelada branca.</dd>
    </dl>
</body>
</html>
```

![Figura 8: os três tipos de lista no navegador](imagens/8.jpeg)

> **Figura 8:** Lista não ordenada, lista ordenada e lista de descrição.

[Mais exemplos de listas](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/6-listas).

---

## Tabelas

Uma tabela organiza dados em linhas e colunas. As tags principais são:

- `<table>`: a tabela inteira.
- `<tr>` (*table row*): uma linha.
- `<th>` (*table header*): uma célula de cabeçalho. O navegador a mostra em negrito e centralizada.
- `<td>` (*table data*): uma célula comum, de dados.

As células `<th>` e `<td>` podem se estender por mais de uma coluna ou linha:

| Atributo | O que faz |
| --- | --- |
| `colspan="n"` | A célula ocupa `n` colunas, unindo células lado a lado. |
| `rowspan="n"` | A célula ocupa `n` linhas, unindo células uma embaixo da outra. |

Por padrão, a tabela não tem bordas. A aparência dela (bordas, cores, espaçamento) é definida com CSS (*Cascading Style Sheets*, ou folhas de estilo em cascata), a linguagem que cuida do visual das páginas. O exemplo usa um trecho curto de CSS, dentro da tag `<style>`, para desenhar uma borda preta de 1 pixel em volta da tabela e de cada célula:

```html
<head>    <!-- Comentário HTML: Abre seção <head> -->
  <style> /*   Comentário CSS: tags "table", "th" e "td" terão como formatação:  */
    table, th, td {
      border: 1px solid black; /* borda de 1 pixel, em linha cheia e na cor preta*/
    }
  </style> <!-- Fecha a seção </style> -->
</head> <!-- Fecha a seção </head> -->
```

O exemplo completo tem duas tabelas. Na segunda, a célula "Meses" usa `rowspan="3"` e ocupa as três primeiras linhas; na última linha, o valor total usa `colspan="2"` e ocupa as duas colunas da direita.

```html
<!DOCTYPE html>
<html>
<head>    <!-- Comentário HTML: SPOILER de CSS: formatando o visual de uma tabela -->
  <style> /*   Comentário CSS: Os elementos HTML: */
    table,                     /* "table" (tag para iniciar tabela),   */
    th,                        /* "th"    (tag para célula de cabeçalho) e */
    td {                       /* "td"    (tag para célula comum), terão como formatação: */
      border: 1px solid black; /* borda de 1 pixel, em linha cheia e na cor preta*/
    }
  </style> <!-- Fecha a seção </style>, dentro da seção de cabeçalho do HTML -->
</head>
<body>
<h2>Tabela Exemplo 1</h2>
<table width="60%"> <!-- Atributo width (largura) = % da largura da página. -->
  <tr>
    <th>Itens/Mês</th>
    <th>Janeiro</th>
    <th>Fevereiro</th>
  </tr>
  <tr>
    <th>Usuarios</th>
    <td>80</td>
    <td>93</td>
  </tr>
  <tr>
    <th>Linhas</th>
    <td>3</td>
    <td>9</td>
  </tr>
</table>
<h2>Tabela Exemplo 2: atributos colspan e rowspan</h2>
<table>
  <tr>
    <th rowspan="3">Meses</th> <!-- Faz a união de 3 LINHAS (row)  -->
    <th>Mês</th>
    <th>Economia</th>
  </tr>
  <tr>
    <td>Janeiro</td>
    <td>R$ 100,00</td>
  </tr>
  <tr>
    <td>Fevereiro</td>
    <td>R$ 80,00</td>
  </tr>
  <tr>
    <td>Total</td>
    <td colspan="2"> R$ 180,00</td> <!-- Faz a união de 2 COLUNAS (col) -->
  </tr>
</table>
</body>
</html>
```

![Figura 9: as duas tabelas no navegador, com rowspan e colspan](imagens/9.jpeg)

> **Figura 9:** As duas tabelas do exemplo. Na segunda, `rowspan` une três células na vertical e `colspan` une duas na horizontal.

O atributo `width` da primeira tabela ainda funciona, mas é um recurso antigo do HTML: hoje a largura também é definida no CSS. A [apostila de CSS](../CSS/README.md#tabelas) mostra como formatar uma tabela só com CSS.

[Mais exemplos de tabelas](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/9-tabela).

---

## Formatação de texto

O HTML tem elementos para marcar tipos especiais de texto. Alguns só mudam a aparência. Outros, chamados semânticos, dizem o que o texto significa: leitores de tela e sites de busca usam esse significado, mesmo quando a aparência é igual. É o caso de `<b>` e `<strong>`, que deixam o texto em negrito, mas só o `<strong>` diz que ele é importante.

| Tag | Para que serve | Aparência padrão |
| --- | --- | --- |
| `<b>` | Destaque visual, sem importância especial | Negrito |
| `<strong>` | Texto importante | Negrito |
| `<i>` | Texto em outro tom, como um termo estrangeiro ou técnico | Itálico |
| `<em>` | Ênfase, a palavra que muda o sentido da frase | Itálico |
| `<small>` | Observações e letras miúdas | Fonte menor |
| `<sub>` | Subscrito, como o 2 de H₂O | Abaixo da linha |
| `<sup>` | Sobrescrito, como o 2 de m² | Acima da linha |
| `<address>` | Dados de contato do autor ou do dono da página: endereço, e-mail, telefone | Itálico |

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Formatação básica de texto</h2>
    <p>Este é um texto normal.</p>
    <p><b>Este é um texto negrito.</b></p>
    <p><strong>Este é um texto importante!</strong></p>
    <p><i>Este é um texto em itálico.</i></p>
    <p><em>Este é um texto enfatizado.</em></p>
    <p><small>Este é um texto em uma fonte menor.</small></p>
    <p>Este é um texto <sub>subscrito</sub>.</p>
    <p>Este é um texto <sup>sobrescrito</sup>.</p>
</body>
</html>
```

![Figura 10: formatação de texto no navegador](imagens/10.jpeg)

> **Figura 10:** Formatação de texto no navegador.

[Mais exemplos de formatação e semântica](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/5-sem%C3%A2ntica%20%28formata%C3%A7%C3%A3o%29).

---

## Formulários

O elemento `<form>` cria um formulário, a parte da página onde o usuário digita ou escolhe informações. Ele é um contêiner, ou seja, um elemento que agrupa outros: caixas de texto, botões de opção, caixas de marcar, botão de envio e outros campos.

Três atributos aparecem em quase todo campo:

- `id`: identifica o campo na página. Cada `id` precisa ser único.
- `name`: o nome com que o valor do campo é enviado (veja [Envio dos dados: GET e POST](#envio-dos-dados-get-e-post)).
- `value`: o valor inicial do campo ou, nos botões de opção e nas caixas de marcar, o valor enviado quando a opção está marcada.

Cada campo costuma vir com um `<label>`, o rótulo que diz o que preencher. O atributo `for` do `<label>` precisa ter o mesmo valor do `id` do campo: assim, um clique no rótulo seleciona o campo, e o leitor de tela anuncia o nome certo. Os botões de opção (`radio`) com o mesmo `name` formam um grupo, em que só um pode ficar marcado.

```html
<!DOCTYPE html>
<html>
<body>
    <h2>Campos de entrada do tipo TEXT</h2>
    <form>
        <label for="pnome">Primeiro nome:</label><br>
        <input type="text" id="pnome" name="pnome" value="João"><br>
        <label for="unome">Último nome:</label><br>
        <input type="text" id="unome" name="unome" value="Silva">
    </form> <br>
    <b>Observe 1</b>: o formulário em si não é visível. <br>
    <b>Observe 2</b>: a largura padrão do campo de texto = <b>20</b> caracteres. <br>
    <br> <hr>
    <h2>Campos de entrada do tipo RADIO BUTTON</h2>
    <p>Escolha sua linguagem web favorita:</p>
    <form>
        <input type="radio" id="html" name="fav_linguagem" value="HTML">
        <label for="html">HTML</label><br>
        <input type="radio" id="css" name="fav_linguagem" value="CSS">
        <label for="css">CSS</label><br>
        <input type="radio" id="javascript" name="fav_linguagem" value="JavaScript">
        <label for="javascript">JavaScript</label>
    </form>
    <br> <hr>
    <h2>Campos de entrada do tipo CHECKBOX</h2>
    <form>
        <input type="checkbox" id="veiculo1" name="veiculo1" value="Bicicleta">
        <label for="veiculo1"> Eu tenho uma bicicleta.</label><br>
        <input type="checkbox" id="veiculo2" name="veiculo2" value="Carro">
        <label for="veiculo2"> Eu tenho um carro</label><br>
        <input type="checkbox" id="veiculo3" name="veiculo3" value="Barco">
        <label for="veiculo3"> Eu tenho um barco.</label>
    </form>
    <br> <hr>
    <h2>Campo de entrada do tipo SUBMIT BUTTON</h2>
    <form action="https://www.w3schools.com/action_page.php" target="_self">
        <label for="pnome2">Primeiro nome:</label><br>
        <input type="text" id="pnome2" name="pnome" value="Maria"><br>
        <label for="unome2">Último nome:</label><br>
        <input type="text" id="unome2" name="unome" value="Flores"><br><br>
        <input type="submit" value="Submit">
    </form>
    <p>Ao clicar no botão "Submit", os dados do formulário serão enviados para uma página do W3Schools: "action_page.php".</p>
</body>
</html>
```

![Figura 11: campos de texto, botões de opção, caixas de marcar e botão de envio no navegador](imagens/11.jpeg)

> **Figura 11:** Tipos de campo no navegador.

No último formulário, os campos usam os ids `pnome2` e `unome2` porque os ids `pnome` e `unome` já estão em uso no primeiro formulário da mesma página. O `name` pode se repetir, já que cada formulário envia só os próprios campos.

[Mais exemplos de formulários](https://github.com/marcospontoexe/HTML5-CSS3/tree/main/HTML/Material%20did%C3%A1tico/Curso%20em%20v%C3%ADdeo/11-formulario).

### Atributos da tag form

| Atributo | O que faz |
| --- | --- |
| `action` | Para onde os dados vão quando o formulário é enviado: o endereço da página ou do programa que vai recebê-los. |
| `target` | Onde abrir a resposta do envio. `_self`, o padrão, abre na mesma janela ou aba; `_blank`, numa nova. |
| `method` | O método HTTP usado no envio: `get`, o padrão, ou `post`. A diferença está em [Envio dos dados: GET e POST](#envio-dos-dados-get-e-post). |
| `autocomplete` | Liga (`on`) ou desliga (`off`) o preenchimento automático do navegador. |

### Tipos de campo input

O `<input>` muda de forma conforme o valor do atributo `type`. Quando o `type` não é informado, o campo é de texto.

| `type` | Campo |
| --- | --- |
| `checkbox` | Caixa de marcar. Num grupo de caixas, o usuário pode marcar várias. |
| `color` | Seletor de cor. |
| `date` | Data. |
| `datetime-local` | Data e hora. |
| `email` | Endereço de e-mail. O navegador confere o formato antes de enviar. |
| `file` | Escolha de um arquivo para envio (*upload*), com o botão "Procurar". |
| `hidden` | Campo invisível para o usuário, enviado junto com os outros. |
| `image` | Uma imagem que funciona como botão de envio. |
| `month` | Mês e ano. |
| `number` | Número. |
| `password` | Senha. Os caracteres digitados ficam ocultos. |
| `radio` | Botão de opção. Num grupo com o mesmo `name`, só uma opção fica marcada. |
| `range` | Controle deslizante. |
| `reset` | Botão que volta todos os campos do formulário aos valores iniciais. |
| `search` | Texto para busca. |
| `submit` | Botão que envia o formulário. |
| `tel` | Telefone. |
| `text` | Texto de uma linha só. |
| `time` | Horário. |
| `url` | Endereço web (URL). |

Além do `<input>`, os formulários usam o `<select>`, uma lista de opções (há um exemplo na [apostila de CSS](../CSS/README.md#formulários)), e o `<textarea>`, para textos de várias linhas.

### Envio dos dados: GET e POST

Dois conceitos explicam o que acontece no envio:

- HTTP (*Hypertext Transfer Protocol*) é o protocolo, isto é, o conjunto de regras que o navegador e o servidor usam para conversar. Funciona por pedido e resposta: o navegador faz uma requisição ("me mande a página X"), e o servidor devolve uma resposta. Digitar um endereço na barra do navegador já é fazer uma requisição HTTP.
- HTTPS é o HTTP com uma camada de segurança (o S vem de *secure*, seguro em inglês). As mensagens trafegam criptografadas, ou seja, codificadas, pelo protocolo TLS, sucessor do antigo SSL (*Secure Sockets Layer*). A criptografia garante a confidencialidade (ninguém no caminho lê os dados) e a autenticidade (o site é quem diz ser), e impede que alguém altere as mensagens entre o navegador e o servidor.

Quando o usuário clica no botão de envio (*submit*), o navegador faz uma requisição HTTP para o endereço do `action`. Os dados vão em pares `nome=valor`, em que o nome vem do atributo `name` de cada campo. O atributo `method` define onde esses pares viajam:

```mermaid
sequenceDiagram
    actor U as Usuário
    participant N as Navegador
    participant S as Servidor
    U->>N: Preenche o formulário e clica em Enviar
    alt method="get"
        N->>S: GET /teste/demo_form.php?nome1=valor1&nome2=valor2
    else method="post"
        N->>S: POST /teste/demo_form.php, com os dados no corpo da mensagem
    end
    S-->>N: Resposta com uma página HTML
    N-->>U: Mostra a página de resposta
```

Leia o diagrama de cima para baixo: cada seta é uma mensagem entre os participantes. O bloco do meio mostra as duas alternativas de envio. Com GET, os dados vão colados na própria URL; com POST, vão dentro da mensagem. Nos dois casos, o servidor responde com uma página.

**GET.** Os dados vão no fim da URL, depois de um `?`, separados por `&`:

```text
/teste/demo_form.php?nome1=valor1&nome2=valor2
```

- A URL com os dados fica no histórico do navegador e pode ser salva nos favoritos.
- Não serve para dados sensíveis, como senhas, que ficariam visíveis na barra de endereço e no histórico.
- O tamanho é limitado, porque os dados precisam caber na URL.
- É o método padrão do formulário e o mais indicado para buscas e filtros.

**POST.** Os dados vão no corpo da mensagem HTTP, e não na URL:

```http
POST /teste/demo_form.php HTTP/1.1
Host: www.example.com

nome1=valor1&nome2=valor2
```

- Os dados não ficam no histórico nem na barra de endereço.
- É o método para dados sensíveis, sempre junto com HTTPS. O POST tira os dados da URL, mas quem os protege no caminho é a criptografia do HTTPS.
- Não tem o limite de tamanho da URL, então serve para textos longos e para o envio de arquivos.

Para receber um POST, o servidor precisa de um programa que leia os dados. Sites estáticos, como os publicados no GitHub Pages, não têm esse programa e respondem ao POST com o erro 405 (método não permitido). Por isso, os formulários dos projetos deste repositório publicados no site usam GET.
