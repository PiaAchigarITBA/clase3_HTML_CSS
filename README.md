# Clase 3 — HTML semántico + CSS (inline/interno/externo) + Flex/Grid + Media Queries

Objetivo de la clase: Poder armar el esqueleto de una de las páginas de un e-commerce
(header + nav + galería de productos + footer), estilarla de las 3 formas posibles, y hacerla
responsive con flex, grid y media queries. Todo lo que se arme hoy es el punto de partida real
del proyecto final (MERN e-commerce).

Archivo principal: **catalogo.html**( lo cambié a index.html) — un catálogo de productos que fuimos construyendo en vivo, capa por capa, usando cada tema como una capa nueva sobre la anterior.

---

## 1. Repaso rápido 

- HTML = estructura y contenido. CSS = como se ve. (No mezclar responsabilidades.)
- Todo documento HTML arranca igual: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`.
  - `<head>`: metadata, no se ve (title, meta charset, links a CSS).
  - `<body>`: todo lo que se renderiza.

---

## 2. HTML semántico vs no semántico 

Una etiqueta semántica le dice al navegador (y a un lector de
pantalla, y a Google) *qué es* ese contenido, no solo cómo se ve. `<div>` no dice nada;
`<header>` sí(soy el encabezado)

Etiquetas a trabajar:

1. **Estructurales/semánticas de layout**: `header`, `nav`, `main`, `footer`
   - `header`: logo + branding (arriba de todo).
   - `nav`: los links de navegación (Inicio, Productos, Contacto...).
   - `main`: el contenido único de la página (una sola vez por página).
   - `footer`: datos de contacto, redes, copyright.
   - También  `section` y `article`.
2. **Contenido**: `p` (párrafo), `strong` (importancia semántica, no solo negrita visual — contrastar con `<b>`).
3. **Listas**: `ul` (no ordenada, para el nav) vs `ol` (ordenada, para pasos/ranking). Repasar `li`.
4. **Imágenes**: `img` con `src` y `alt` obligatorio (accesibilidad + SEO + fallback si no carga).

### Etiquetas de Bloque(block-level):Ocupan todo el ancho disponible del contenedor padre (aunque el contenido sea corto):
```
<div>       <p>         <h1>...<h6>   <ul>  <ol>  <li>
<header>    <nav>       <main>        <footer>
<section>   <article>   <aside>
<form>      <table>     <blockquote>  <hr>
```

### Etiqueta Línea (inline):

```
<span>   <a>      <img>    <strong>   <em>
<b>      <i>      <label>  <input>    <button>*
<small>  <code>   <br>
```

### Inline-block: se comporta como inline (no corta la línea, se acomoda al lado de otros) pero sí respeta width, height y margin/padding completos como un bloque.

```
<button> e <input>
```

---

## 3. CSS: las 3 formas de aplicarlo (15 min)

Vimos las tres sobre el mismo elemento para que se vea la diferencia de una:

1. **Inline** (`style="..."` en la etiqueta):
   ```html
   <p style="color: red; font-weight: bold;">Oferta</p>
   ```
   Funciona, pero: no se reutiliza, ensucia el HTML, y tiene la prioridad más alta en la cascada
   (difícil de sobreescribir después). Mostrar como "existe, pero casi nunca se usa".

2. **Interno** (`<style>` dentro de `<head>`):
   - Sirve para ejemplos sueltos o páginas de una sola vista, pero no escala a un proyecto con
     varias páginas.

3. **Externo** (archivo `.css` aparte, enlazado con `<link>`):
   ```html
   <head>
     <link rel="stylesheet" href="estilos.css">
   </head>
   ```
   - Esta es la forma que van a usar en el proyecto final: separa completamente estructura de
     estilo, se reutiliza entre páginas, y es la que van a ver en cualquier proyecto React/MERN
     real (donde además se importan módulos CSS).

---

## 4. Flexbox 

Vimos:

- `display: flex` en el contenedor padre.
- Eje principal: `flex-direction` (`row` default, `column`).
- `justify-content` (alineación en el eje principal): `flex-start`, `center`, `space-between`, `space-around`.
- `align-items` (alineación en el eje cruzado): `stretch`, `center`, `flex-start`/`flex-end`.
- `flex-wrap: wrap` — clave para que no se rompa en pantallas chicas.
- `flex: 1` en los hijos — ya está en el ejemplo, explicar que reparte el espacio disponible.

**Caso de uso real**: el `nav` del header (íconos/links en fila) y una galería de productos que se van acomodando uno al lado del otro y "empujando" a los siguientes.


---

## 5. CSS Grid

- `display: grid`, `grid-template-columns`, `gap`.
- `1fr` = una fracción del espacio disponible (repasar con el ejemplo que ya tienen comentado).
- `repeat(auto-fill, minmax(150px, 1fr))` vs `repeat(auto-fit, minmax(150px, 1fr))`:
  - `auto-fill`: crea todas las columnas que entren, aunque queden vacías (deja huecos).
  - `auto-fit`: colapsa las columnas vacías y estira las que tienen contenido.

**Cuándo usar grid vs flex** : flex es 1 dimensión (fila O columna),
grid es 2 dimensiones (filas Y columnas a la vez). Para una grilla de productos tipo e-commerce,
grid suele ser más natural que flex.

---

## 6. Media Queries

- Sintaxis base:
  ```css
  @media (max-width: 600px) {
    .grid-container {
      grid-template-columns: 1fr;
    }
  }
  ```
- Vimos mobile-first vs desktop-first brevemente (para el proyecto final conviene pensar
  mobile-first).

---

## 7. rem vs em

Ejempo en **rem_em.html** : En proyectos reales conviene usar `rem` (relativo al `html`, predecible) en vez de `em` (relativo al padre, se puede ir acumulando sin querer).

---

## 8. Para practicar:

Páginas interactivas:

- **Flexbox Froggy** (flexboxfroggy.com): juego para practicar flexbox resolviendo niveles.
- **CSS Grid Garden** (cssgridgarden.com): mismo formato pero para grid.
- **CSS Diner** (flukeout.github.io): para reforzar selectores CSS.

Los tres son gratis, sin login, y se resuelven en el navegador.

---

Gracias por ser parte del proyecto ❤️
