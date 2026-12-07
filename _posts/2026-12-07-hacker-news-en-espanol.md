---
layout: post
title: "Hacker News en Español: una webapp ligera con traducción automática y caché local"
date: "2026-12-06 16:00:00"
image: /assets/img/hacker-news-es.jpg
categories: [web, proyectos, herramientas]
tags: [hacker-news, javascript, localstorage, github-pages, traducción]
excerpt: "Webapp ligera de Hacker News en español con traducción automática, caché local, modo oscuro y despliegue en GitHub Pages."
---

Hace unos días me planteé tener una forma cómoda de leer Hacker News directamente en español sin depender de extensiones pesadas ni de suscripciones: una webapp sencilla, en un único archivo `index.html`, que tirara de la API oficial y tradujera tanto los titulares como los hilos de comentarios sobre la marcha.

El resultado es un lector ligero que funciona en el navegador, respeta el aire clásico de Hacker News y añade varias cosas prácticas para el uso diario.

![Hacker News en Español]({{ '/assets/img/hacker-news-es.jpg' | relative_url }})

### Qué hace la aplicación

* **Categorías en tiempo real:** Permite alternar entre Destacadas, Nuevas, Mejores, Preguntas (Ask HN), Proyectos (Show HN) y Empleos consultando la API oficial de Hacker News.
* **Traducción con alternancia instantánea:** Traduce titulares y comentarios al español conservando enlaces y fragmentos de código, pero manteniendo siempre a mano la opción de ver el texto original en inglés.
* **Hilos anidados y colapsables:** Abre la discusión de cualquier noticia respetando la jerarquía de respuestas, con posibilidad de plegar o desplegar ramas para no perderse en hilos largos.
* **Caché en `localStorage`:** Guarda traducciones ya resueltas en el navegador para no repetir peticiones innecesarias y acelerar la lectura.
* **Modo claro/oscuro y filtro rápido:** Adapta la paleta al entorno y permite filtrar por palabras clave sobre lo cargado.

### Detalles técnicos y ajustes sobre la marcha

Montar algo que parezca simple en un solo archivo tiene sus pequeños retos cuando pasa de ser un boceto a algo usable:

1. **Evitar bloqueos en la carga:** Al principio la página podía quedarse atascada en el estado de carga si fallaba alguna llamada o había un error de sintaxis al iterar cambios. Separar el pintado inicial de la traducción y añadir timeouts con `AbortController` —junto con un respaldo hacia la API de Algolia HN si Firebase no responde— hace que los titulares aparezcan enseguida.
2. **Control de peticiones de traducción:** Los servicios gratuitos en navegador aplican límites de tasa si lanzas decenas de frases a la vez. Limitar la concurrencia, reintentar con proveedores de respaldo si hay un 429 o error de red y apoyarse en la caché local evita que los hilos a medias se queden sin traducir.
3. **Identidad visual propia:** En lugar de usar el emblema de Y Combinator, la cabecera y el favicon usan un cuadrado naranja con las iniciales HN y una nota al pie aclarando que es un cliente no oficial.

### Publicación en GitHub Pages

Al ser una aplicación estática sin backend propio, subirla a GitHub Pages es cuestión de minutos: basta con crear un repositorio público, colocar `index.html` en la raíz y activar Pages desde la rama principal. Toda la lógica de red y almacenamiento queda del lado del cliente.

Si te gusta leer tecnología y programación en español sin salir de una interfaz rápida y directa, es un proyecto pequeño pero muy agradecido de usar —y fácil de adaptar o ampliar si quieres añadirle atajos o ajustes propios.

[Abrir Hacker News en Español →](/hacker-news-es/)
