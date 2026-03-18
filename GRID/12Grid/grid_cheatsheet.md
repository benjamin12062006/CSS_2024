# 🎨 Guía Rápida de CSS Grid

## 🖼️ Propiedades del Contenedor Grid

> Propiedades aplicadas al contenedor de la cuadrícula.

---

### 📐 Definiendo la Estructura de la Cuadrícula
- **`display`**: `grid | inline-grid;`
- **`grid-template-columns`**: `<tamaño-pista> ... | <nombre-línea> <tamaño-pista> ...;`
- **`grid-template-rows`**: `<tamaño-pista> ... | <nombre-línea> <tamaño-pista> ...;`
- **`grid-template-areas`**: `"<nombre-area> ..." "...";`
- **`grid-template`**: `none | <grid-template-rows> / <grid-template-columns>;`

### ✨ Subgrid
- **`subgrid`**: Un valor para `grid-template-columns` y `grid-template-rows` que permite a un item de grid anidado adoptar la definición de pistas de su padre.

### 📏 Espaciado
- **`gap`**: `<espacio-fila> <espacio-columna>;`
- **`row-gap`**: `<longitud-porcentaje>;`
- **`column-gap`**: `<longitud-porcentaje>;`

### 🎯 Alineando Items dentro de su Área
- **`justify-items`**: `start | end | center | stretch;` (inicio | fin | centro | estirar)
- **`align-items`**: `start | end | center | stretch;` (inicio | fin | centro | estirar)
- **`place-items`**: `<align-items> <justify-items>;`

### 🌐 Alineando la Cuadrícula dentro del Contenedor
- **`justify-content`**: `start | end | center | stretch | space-around | space-between | space-evenly;`
- **`align-content`**: `start | end | center | stretch | space-around | space-between | space-evenly;`
- **`place-content`**: `<align-content> <justify-content>;`

### 💡 Grid Implícita vs. Explícita
> La cuadrícula explícita es la que defines con `grid-template-*`. La implícita se crea automáticamente cuando se colocan más items de los que caben en la cuadrícula explícita.
- **`grid-auto-columns`**: `<tamaño-pista>;` (Define el tamaño de las columnas creadas implícitamente)
- **`grid-auto-rows`**: `<tamaño-pista>;` (Define el tamaño de las filas creadas implícitamente)
- **`grid-auto-flow`**: `row | column | dense | row dense | column dense;` (Controla cómo se colocan los items en la cuadrícula implícita)

### ✍️ Atajos (Shorthands)
- **`grid`**: `<grid-template>;`
- **`grid-gap`**: `<espacio-fila> <espacio-columna>;` (Antiguo - usar `gap`)

---

## 🧩 Propiedades de los Items del Grid

> Propiedades aplicadas a los items individuales de la cuadrícula.

---

### 📍 Posicionamiento
- **`grid-column-start`**: `<número> | <nombre> | span <número> | span <nombre> | auto;`
- **`grid-column-end`**: `<número> | <nombre> | span <número> | span <nombre> | auto;`
- **`grid-row-start`**: `<número> | <nombre> | span <número> | span <nombre> | auto;`
- **`grid-row-end`**: `<número> | <nombre> | span <número> | span <nombre> | auto;`
- **`grid-column`**: `<línea-inicio> / <línea-fin>;`
- **`grid-row`**: `<línea-inicio> / <línea-fin>;`
- **`grid-area`**: `<nombre> | <fila-inicio> / <columna-inicio> / <fila-fin> / <columna-fin>;`

### 📏 Alineación
- **`justify-self`**: `start | end | center | stretch;`
- **`align-self`**: `start | end | center | stretch;`
- **`place-self`**: `<align-self> <justify-self>;`

### 🔢 Orden y Apilamiento
- **`order`**: `<entero>;`
- **`z-index`**: `auto | <entero>;`

---

## 🛠️ Funciones y Unidades Comunes

### 🔢 Unidades
- **`fr`**: Unidad fraccional que representa una fracción del espacio disponible en el contenedor grid.

### ⚙️ Funciones
- **`repeat()`**: Repite un patrón de pistas. `repeat(3, 1fr)` es igual a `1fr 1fr 1fr`. También se puede usar con `auto-fill` o `auto-fit` para crear un número flexible de pistas.
- **`minmax()`**: Define un rango de tamaño, `minmax(100px, 1fr)` significa que la pista tendrá al menos 100px y como máximo 1fr.
- **`fit-content()`**: Usa el espacio disponible, pero nunca menos que el contenido mínimo. `fit-content(200px)`.
