# 🌐 Trabajo Práctico: Tu Primer Sitio Web en HTML

> **Objetivo:** Construir tu primer sitio web multipágina utilizando exclusivamente los fundamentos de **HTML5** semántico y estructurado, **sin utilizar etiquetas `<meta>`**.

---

## 🎯 Descripción del Proyecto

Vas a diseñar y desarrollar un **sitio web funcional de dos páginas enlazadas** sobre un tema a tu elección: puede ser un portafolio personal, un emprendimiento ficticio, un club, una guía de lugares, un proyecto creativo o un hobby.

El propósito de este trabajo no es solo escribir etiquetas aisladas, sino **conectar documentos reales** para lograr una navegación fluida entre archivos, manteniendo un código limpio, ordenado y accesible.

---

## 📁 Estructura de Archivos Requerida

Organiza tu proyecto dentro de una carpeta principal respetando la siguiente estructura:

```text
mi-primer-sitio/
├── index.html       # Página principal (portada, presentación y destacados)
├── explorar.html    # Segunda página (contenido ampliado, tabla de datos y formulario)
└── img/             # Carpeta para tus imágenes locales
    └── portada.jpg  # Ejemplo de imagen local
```

---

## 📋 Requisitos Técnicos

### 1. Estructura Base del Documento *(en ambos archivos)*
* Inicia cada archivo con la declaración `<!DOCTYPE html>`.
* Utiliza la etiqueta raíz `<html lang="es">` (o el idioma correspondiente a tu contenido).
* Incluye las secciones `<head>` y `<body>`.
* Dentro de `<head>`, define únicamente un `<title>` descriptivo y distinto para cada página (por ejemplo: `Inicio - Nombre del Sitio` y `Explorar - Nombre del Sitio`).
* 🚫 **Restricción clave:** **No utilices ninguna etiqueta `<meta>`** en ningún archivo del proyecto.

### 2. Navegación Compartida
* Crea un encabezado `<header>` en ambas páginas con el título del sitio (`<h1>` en `index.html`).
* Incorpora una barra de navegación `<nav>` con enlaces (`<a>`) que permitan:
  * Navegar de ida y vuelta entre `index.html` y `explorar.html`.
  * Saltar hacia secciones internas dentro de la misma página utilizando anclas (`href="#id-seccion"`).

### 3. Semántica y Jerarquía de Texto *(en `index.html`)*
* Estructura el contenido utilizando etiquetas semánticas: `<main>`, `<section>`, `<article>`, `<aside>` y `<footer>`.
* Respeta la jerarquía lógica de encabezados (`<h1>`, `<h2>`, `<h3>`).
* Redacta contenido usando párrafos (`<p>`), saltos de línea puntuales (`<br>`) y separadores temáticos (`<hr>`).
* Aplica énfasis semántico en el texto con `<strong>`, `<em>`, `<mark>` y `<small>`.
* Incluye una cita textual con `<blockquote>` o `<q>`.

### 4. Listas, Enlaces e Imágenes
* **Listas:** incluye al menos una lista desordenada (`<ul>`) y una lista ordenada (`<ol>`) con un mínimo de 3 ítems (`<li>`) cada una.
* **Enlaces (`<a>`):** además de la navegación interna, agrega:
  * Un enlace externo hacia un sitio real que se abra en una pestaña nueva (`target="_blank"` y `rel="noopener noreferrer"`).
  * Un enlace de correo electrónico (`href="mailto:..."`).
* **Imágenes:** inserta al menos una imagen local con `<img>` (incluyendo `src`, `alt` descriptivo, `width` y `height`) dentro de un contenedor `<figure>` con su correspondiente `<figcaption>`.

### 5. Tabla de Datos *(en `explorar.html`)*
Crea una tabla (`<table>`) de al menos **3 columnas y 3 filas de datos** relacionada con tu temática (horarios, planes, precios, estadísticas, etc.) que incluya:
* `<caption>` con el título descriptivo de la tabla.
* `<thead>` y `<tbody>`.
* Celdas de encabezado (`<th>`) y celdas de datos (`<td>`).

### 6. Formulario Interactivo *(en `explorar.html`)*
Construye un `<form>` (de contacto, suscripción o reserva) que contenga:
* Etiquetas `<label>` correctamente vinculadas a cada campo mediante los atributos `for` e `id`.
* Al menos **4 tipos de controles distintos**, por ejemplo:
  * Campo de texto (`<input type="text">`) con `placeholder` o `required`.
  * Campo de correo (`<input type="email">`).
  * Menú desplegable (`<select>` con `<option>`), opciones únicas (`<input type="radio">`) o casillas de verificación (`<input type="checkbox">`).
  * Área de texto multilínea (`<textarea>`).
  * Botón de envío (`<button type="submit">`).

### ⭐ Bonus Opcional
* Incorpora un elemento multimedia nativo (`<audio>` o `<video>`) con el atributo `controls` y un mensaje de respaldo en caso de que el navegador no lo soporte.

---

## 🧩 Plantilla Base de Referencia (`index.html`)

Puedes tomar este esqueleto inicial como punto de partida para tus archivos:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <title>Mi Primer Sitio - Inicio</title>
</head>
<body>
  <header>
    <h1>Mi Primer Sitio</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="explorar.html">Explorar</a>
      <a href="#destacado">Destacado</a>
    </nav>
  </header>

  <main>
    <section id="destacado">
      <h2>Bienvenido</h2>
      <p>Presentación principal con <strong>conceptos clave</strong> y <em>énfasis</em>.</p>

      <figure>
        <img src="img/portada.jpg" alt="Descripción detallada de la imagen" width="600" height="350">
        <figcaption>Descripción visible al pie de la imagen.</figcaption>
      </figure>
    </section>

    <aside>
      <h3>Dato complementario</h3>
      <p><small>Información adicional o nota breve relacionada con el tema.</small></p>
    </aside>
  </main>

  <footer>
    <p>Desarrollado por [Tu Nombre] · 2026 · <a href="mailto:contacto@ejemplo.com">Enviar correo</a></p>
  </footer>
</body>
</html>
```

---

## ✅ Criterios de Evaluación

| Criterio | Qué se revisará |
| :--- | :--- |
| **Estructura y Regla `<meta>`** | Presencia de `<!DOCTYPE html>`, `<html>`, `<head>`, `<title>` y `<body>` en ambos archivos, **sin ninguna etiqueta `<meta>`**. |
| **Navegación y Rutas** | Todos los enlaces entre páginas, anclas internas e imágenes locales funcionan correctamente sin rutas rotas. |
| **HTML Semántico** | Uso correcto de `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` y jerarquía de títulos. |
| **Tablas y Formularios** | Tabla bien estructurada (`<thead>`/`<tbody>`) y formulario con `<label>` asociados y controles variados. |
| **Calidad y Accesibilidad** | Código indentado, etiquetas cerradas correctamente, textos `alt` útiles en imágenes y buena ortografía. |

---

## 🚀 Entrega

1. Verifica que ambos archivos `.html` funcionen correctamente abriéndolos en tu navegador.
2. Comprime la carpeta completa del proyecto (`mi-primer-sitio.zip`).