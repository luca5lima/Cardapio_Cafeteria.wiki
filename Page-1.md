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
