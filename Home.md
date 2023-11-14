<h1>Estilização dos Links com CSS</h1>
<h2>Etapa 79</h2>
<p>A cor padrão de um link que ainda não foi clicado normalmente é azul. 
A cor padrão de um link que já foi visitado em uma página normalmente 
é roxa.</p>
<p>Para deixar os links de rodapé da mesma cor, independentemente de um 
link ter sido visitado, use um seletor de tipo para o elemento âncora 
(a) e use o valor preto para a propriedade color.</p>

```css
a{  
  color: black;
}
```

<h2>Etapa 80</h2>
<p>Você altera as propriedades de um link quando o link foi realmente 
visitado usando um pseudo-seletor que se parece com <strong>a:visited { propertyName: propertyValue; }.</strong>
Alterar a cor do rodapé Visite nosso site para ficar cinza quando 
um usuário visitar o link.</p>

```css
a:visited {  
  color: grey;
}
```

<h2>Etapa 81</h2>
<p>Você altera as propriedades de um link quando o mouse passa sobre eles 
usando um pseudo-seletor que se parece com a:hover { propertyName: propertyValue; }.
Alterar a cor do rodapé Visite nosso site para ficar marrom quando um 
usuário passar o mouse sobre ele.</p>

```css
a:hover {  
  color: brown;
}
```

<h2>Etapa 82</h2>
<p>Você altera as propriedades de um link quando o link está sendo clicado 
usando um pseudo-seletor que se parece com a:active { propertyName: propertyValue; }.
Alterar a cor do rodapé Visite nosso site para ficar branco quando clicado.</p>

```css
a:active {  
  color: white; 
}
```

<h2>Etapa 83</h2>
<p>Para manter o mesmo tema de cores que você já usa (preto e marrom), 
mude a cor de quando o link é visitado para preto e use marrom para 
quando o link for realmente clicado.</p>

```css
a:visited {  
  color: black;
}

a:hover {  
  color: brown;
}

a:active {  
  color: brown;
}
```

<h1>Inserir e Centralizar Imagens com CSS</h1>
<h2>Etapa 88</h2>
<p>O menu parece bom, mas além da imagem de fundo dos grãos de café, 
é principalmente apenas texto.
No título Café, adicione uma imagem usando o URL 
https://cdn.freecodecamp.org/curriculum/css-cafe/coffee.jpg. Dê à imagem 
um valor alternativo de ícone de café.</p>

```html
          <h2>Coffee</h2>
          <img src="https://cdn.freecodecamp.org/curriculum/css-cafe/coffee.jpg" alt="coffee icon">
```

<h2>Etapa 89</h2>
<p>A imagem que você adicionou não está centralizada horizontalmente como o título 
Café acima dela. Os elementos img são elementos embutidos "semelhantes".
Para fazer a imagem se comportar como elementos de título (que são no nível do 
bloco), crie um seletor de tipo img e use o bloco de valor para a propriedade 
display e use os valores margin-left e margin-right aplicáveis ​​para 
centralizá-lo horizontalmente.</p>

```css
img{
  display: block;
  margin-left: auto;
  margin-right: auto;
}
```

<h2>Etapa 90</h2>
<p>Adicione uma última imagem sob o título Sobremesas usando o 
URL https://cdn.freecodecamp.org/curriculum/css-cafe/pie.jpg. 
Dê à imagem um valor alternativo de ícone de torta.</p>

```html
          <h2>Desserts</h2>
          <img src="https://cdn.freecodecamp.org/curriculum/css-cafe/pie.jpg" alt="pie icon"/>

```

<h2>Etapa 91</h2>
<p>Seria bom se o espaço vertical entre os elementos h2 e seus ícones associados 
fosse menor. Os elementos h2 têm espaço de margem superior e inferior padrão, 
então você pode alterar a margem inferior dos elementos h2 para 0 ou outro número.
Existe uma maneira mais fácil: basta adicionar uma margem superior negativa 
aos elementos img para retirá-los de suas posições atuais. Valores negativos 
são criados usando um - na frente do valor. Para concluir este projeto, vá em 
frente e use uma margem superior negativa de 25px no seletor de tipo img.</p>

```css
img {
  display: block;
  margin-left: auto;
  margin-right: auto;
  margin-top: -25px;
}
```