# Etapa 66
<p>Você pode usar um elemento hr para exibir um divisor entre seções de 
conteúdo diferente.
Primeiro, adicione um elemento hr entre o elemento p com a classe 
estabelecida e o primeiro elemento de seção. Observe que os elementos 
hr fecham automaticamente.
Seu elemento hr deve estar entre o elemento p e o elemento da seção.</p>

```html
      <main>
        <h1>CAMPER CAFE</h1>
        <p class="established">Est. 2020</p>
        <hr>
        <section>
          <h2>Coffee</h2>
          <article class="item">
            <p class="flavor">French Vanilla</p><p class="price">3.00</p>
          </article>
```

# Etapa 67
<p>As propriedades padrão de um elemento hr farão com que ele apareça 
como uma linha fina cinza claro. Você pode alterar a altura da linha 
especificando um valor para a propriedade height.
Altere a altura do elemento hr para 3px.</p>

```css
hr{
  height: 3px;
}
```

# Etapa 68
<p>Altere a cor de fundo do elemento hr para marrom para que corresponda 
à cor dos grãos de café.</p>

```css
hr{
  height: 3px;
}
```

# Etapa 69
<p>Observe a cor cinza ao longo das bordas da linha. Essas arestas são 
conhecidas como fronteiras. Cada lado de um elemento pode ter uma cor 
diferente ou podem ser todos iguais.
Faça com que todas as bordas do elemento hr tenham a mesma cor do plano 
de fundo usando a propriedade border-color.</p>

```css
hr {
  height: 3px;
  background-color: brown;
  border-color: brown;
}
```

# Etapa 70
<p>Observe como a espessura da linha parece maior? O valor padrão de uma 
propriedade chamada border-width é 1px para todas as bordas dos 
elementos hr. Ao alterar a borda para a mesma cor do fundo, a altura 
total da linha é de 5px (3px mais a largura da borda superior e 
inferior de 1px).
Altere a propriedade de altura de hr para 2px, de modo que a altura 
total dele se torne 4px.</p>

```css
hr {
  height: 2px;
  background-color: brown;
  border-color: brown;
}
```

# Etapa 71
<p>Vá em frente e adicione outro elemento hr entre o elemento principal 
e o elemento de rodapé.</p>