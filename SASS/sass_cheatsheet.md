# Guía Rápida de SASS (Cheatsheet)

Este documento es una guía de referencia rápida de las características de SASS, generada a partir de tus propios archivos `.scss` en `/Users/benji/Documents/CSS/SASS/scss/`.

## 1. Variables

Las variables permiten almacenar valores reutilizables, como colores o tamaños de fuente. Se definen con `$`.

**Ejemplo de `sintaxis.scss`:**
```scss
// variables
$colorFondo: #ccc;
$colorPrincipal: crimson;


body{
    background: $colorFondo;
}

.articulo{
     border: 2px solid $colorPrincipal;
}
```

## 2. Anidamiento (Nesting)

Sass permite anidar selectores CSS de la misma manera que anidas HTML, lo que hace el código más limpio y legible.

**Ejemplo de `_nav.scss`:**
```scss
nav{
     a{
          color: #FFF;
          transition: all .3s;
     
          &:hover{
               color: crimson;
          }
     }
}
```

**Anidamiento de propiedades (`font`, `text`):**
```scss
.titulo{
    font: {
        size: 45px;
        weight: bold;
        style: italic;
    }
    text: {
           align: center;
           transform: uppercase;
           shadow: 0 0 5px rgba(#000000, .5);
    }
}
```

## 3. Parciales e `@import`

Puedes dividir tu CSS en archivos más pequeños y manejables llamados "parciales" (nombrados con un guion bajo al inicio, ej: `_header.scss`). Luego, los puedes importar en un archivo principal.

**Ejemplo de `modulos.scss`:**
```scss
@import "generales";
@import "nav";
@import "header";
@import "principal";
@import "footer";
@import "mediq";
```

## 4. Mixins

Los mixins permiten reutilizar bloques de declaraciones CSS. Son como funciones que pueden aceptar argumentos.

**Definición de un Mixin en `mixin.scss`:**
```scss
@mixin estilosTexto($color, $fontSize, $fontWeigth){
     text-transform: uppercase;
     text-align: center;
     color: $color;
     font-size: $fontSize;
     font-weight: $fontWeigth;
}
```

**Uso del Mixin con `@include`:**
```scss
h1{
    @include estilosTexto(lightseagreen, 40px , 500 )
}
h2{
    @include estilosTexto(lightskyblue, 30px, 600)
}
```

**Mixins para Media Queries en `mediaq.scss`:**
```scss
@mixin phone {
    @media screen and #{$phones}{
        @content;
    }
}

p{
    @include phone(){
        font-size: 40px;
        color: lightcoral;
    }
}
```
La directiva `@content` permite pasar un bloque de estilos al mixin.

## 5. Extend (`@extend`)

Permite que un selector herede los estilos de otro, ayudando a mantener el código DRY (Don't Repeat Yourself).

**Ejemplo de `extend.scss`:**
```scss
.contenedor{
    display: inline-block;
     width: 300px;
     border: 1px solid #000;
}

.contenedor-blue{
    @extend .contenedor;
    border-color: blue;
}
```

## 6. Operaciones Matemáticas

Sass puede realizar operaciones matemáticas directamente en tu archivo `.scss`.

**Ejemplo de `operaciones.scss`:**
```scss
.container {
    width: 600px;

    section {
        // Convierte un ancho en píxeles a porcentaje
        width: 200px / 600px * 100%;
    }
}
```

## 7. Condicionales (`@if`, `@else if`, `@else`)

Permiten aplicar estilos solo si se cumplen ciertas condiciones.

**Ejemplo de `condicionales.scss`:**
```scss
$color: azul;

h1{
    @if ($color == azul){
        color: blue;
    }
    @else if ($color == verde){
        color: green;
    }
    @else{
        color: purple;
    }
}
```

## 8. Bucles (`@for`, `@while`, `@each`)

Generan CSS repetitivo de forma automática.

**`@for`:** Itera un número de veces.
```scss
// Genera selectores h1, h2, h3...
@for $i from 1 through 9 {
    h#{$i}{
        font-size: 16px;
    }
}
```

**`@while`:** Se ejecuta mientras una condición sea verdadera.
```scss
$i: 6;
@while $i > 0 {
    h#{$i} {
        font-size: $i * 2em;
    }
    $i: $i - 1;
}
```

**`@each`:** Itera sobre los elementos de una lista o un mapa.
```scss
$colores: (#0000ff, azul),
           (#00ff00, verde),
           (#ff0000, rojo);

@each $clave, $valor in $colores {
    .text-#{$valor} {
        color: $clave;
    }
}
```

## 9. Listas

Son conjuntos de valores separados por comas o espacios. Sass tiene funciones para manipularlas.

**Ejemplo de `listas.scss`:**
```scss
// Definición de una lista
$colores: blue, red, green, yellow, orange, pink;

// Obtener un elemento (nth)
h1 {
    color: nth($colores, 4); // -> yellow
}

// Unir listas (join)
$colores2: indigo, black, white;
$coloreTotales: join($colores, $colores2, comma);

// Añadir un elemento (append)
$agregarElemento : append($coloreTotales, silver , comma );
```

## 10. Mapas

Son pares de clave-valor, similares a los objetos en JavaScript.

**Ejemplo de `mapas.scss`:**
```scss
// Definición de un mapa
$titulos: (
    h1:40px,
    h2: 30px, 
    h3: 20px
);

// Obtener un valor (map-get)
h1{
    font-size: map-get($titulos, h1);
}

// Unir mapas (map-merge)
$colores: (
    azul: #3490dc,
    rojo: #e74c3c
);
$titulosColores: map-merge($map1: $titulos, $map2: $colores);

// Remover claves (map-remove)
$nuevoTitulo: map-remove($titulosColores, h1, h2, h3);
```
