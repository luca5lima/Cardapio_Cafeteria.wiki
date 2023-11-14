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