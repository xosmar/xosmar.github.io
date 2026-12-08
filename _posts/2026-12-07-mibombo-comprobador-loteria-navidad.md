---
layout: post
title: "MiBombo: cómo crear un comprobador de Lotería de Navidad gratis con GitHub Pages y GitHub Actions"
date: 2026-12-07 22:30:00 +0100
categories: [proyectos, desarrollo-web]
tags: [github-pages, github-actions, javascript, python, loteria-navidad]
excerpt: "Descubre cómo funciona MiBombo, una webapp gratuita y sin anuncios para gestionar tus décimos de la Lotería de Navidad con cálculo de impuestos y actualización automática mediante GitHub Actions."
image: /assets/img/mibombo-portada.png
---

Cada 22 de diciembre se repite la misma historia: webs saturadas, anuncios invasivos o tener que ir comprobando uno por uno los décimos de la familia, el trabajo y las peñas. Para solucionarlo, he creado **[MiBombo](https://xosmar.github.io/mibombo/)**, una aplicación web gratuita, sin publicidad y alojada al 100 % en GitHub Pages, que también cuenta con versión instalable para Android (.apk) y soporte PWA para iPhone.

En este artículo te cuento qué hace la herramienta y cómo está resuelta su arquitectura técnica para funcionar sin servidor propio y sin bloqueos de navegador (CORS).

## ¿Qué es MiBombo?

**MiBombo** es una cartera personal pensada para llevar el control de tus décimos y participaciones del Sorteo Extraordinario de Navidad:

* **Gestión de múltiples décimos:** permite guardar cualquier número de 5 cifras junto con el importe jugado (un décimo completo de 20 € o cualquier participación) y una nota identificativa (*Familia*, *Oficina*, *Bar*...).
* **Persistencia en el dispositivo:** todos los números se guardan en el `localStorage` del navegador. Puedes cerrar la app o apagar el móvil y tus datos seguirán ahí el día del sorteo.
* **Cálculo automático de Hacienda:** si toca un premio grande, la web aplica directamente la normativa fiscal vigente en España (exención de los primeros 40.000 € por décimo —2.000 € por cada euro jugado— y retención del 20 % sobre el exceso) para mostrar tanto el premio bruto como el neto real.
* **Diseño App Shell y multiplataforma:** cuenta con cabecera y pie fijos para sentirse como una aplicación nativa en el móvil, se puede añadir a la pantalla de inicio en iOS como PWA y dispone de paquete `.apk` nativo (TWA) para Android.
* **Balance y compartir:** resume el total invertido frente al total ganado y permite enviar el resultado por WhatsApp con un toque.

![MiBombo]({{ '/assets/img/mibombo-portada.jpg' | relative_url }})

## El reto técnico: evitar bloqueos CORS y comprobar todo el sorteo

Al alojar una web estática en **GitHub Pages**, todo el código se ejecuta en el navegador del usuario. Si intentas consultar una API externa directamente desde JavaScript en el cliente, te encuentras con dos problemas:

1. **Bloqueos CORS:** muchos servidores rechazan peticiones directas desde dominios externos.
2. **Seguridad y límites de cuota:** exponer claves privadas en el código HTML o hacer miles de peticiones individuales desde cada navegador puede agotar cualquier plan gratuito.

### La solución: GitHub Actions como recolector automático

Para esquivar ambos problemas sin pagar un servidor, **MiBombo** divide el trabajo en dos piezas:

1. **Un robot en Python (`scripts/actualizar.py`):** ejecutado automáticamente mediante **GitHub Actions** cada **5 minutos** durante la mañana del 22 de diciembre. Este script descarga el listado completo de números premiados del sorteo desde fuentes abiertas (con respaldo adicional mediante [Loteria API](https://loteriasapi.com/) protegido con *GitHub Secrets*) y guarda un archivo estático `premios.json` dentro del propio repositorio.
2. **Una interfaz ligera (`index.html`):** la web pública y la app Android nunca hablan con servicios externos; simplemente leen su propio archivo `./premios.json`. Esto permite que cualquier usuario compruebe cualquier número de España al instante, con cero errores de CORS y resistencia total ante picos de tráfico.

## Pruébalo tú mismo o descarga la App

Puedes usar **MiBombo** directamente desde cualquier navegador (y añadirla a la pantalla de inicio en iPhone o Android) o descargar el instalador nativo para Android:

* 🌐 **Versión Web / PWA (iOS, Android y PC):** [Abrir MiBombo](https://xosmar.github.io/mibombo/)
* 📱 **App Android (.apk):** [Descargar última versión desde GitHub Releases](https://github.com/xosmar/mibombo/releases/latest)

*(Nota: al instalar el archivo `.apk` fuera de Google Play, Android te pedirá confirmar el permiso de instalación desde orígenes desconocidos. Recuerda contrastar siempre cualquier premio con la lista oficial de Loterías y Apuestas del Estado).*
