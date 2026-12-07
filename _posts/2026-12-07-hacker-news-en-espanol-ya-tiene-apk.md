---
layout: post
title: "Hacker News en Español ya tiene APK para Android"
date: "2026-12-06 18:00:00"
image: /assets/img/hacker-news-es-android.jpg
categories: [web, proyectos, herramientas]
tags: [hacker-news, android, pwa, javascript, github-pages]
excerpt: "Cómo empaqueté la webapp de Hacker News en Español como TWA para Android y configuré assetlinks.json en GitHub Pages para abrirla a pantalla completa."
---

Hace poco publiqué **Hacker News en Español**, un lector web minimalista y no oficial con traducción automática al español, caché local y modo oscuro. El siguiente paso era llevarlo al móvil como una aplicación instalable en Android, sin depender de abrir el navegador cada vez ni usar envoltorios pesados.

## 1. Empaquetar la PWA en un APK (TWA)

Como la aplicación web ya contaba con `manifest.json` y *Service Worker* (`sw.js`), el empaquetado con **PWABuilder** fue directo. El resultado es una **TWA** (*Trusted Web Activity*) bajo el paquete `io.github.xosmar.twa`: una app ligera que carga directamente la webapp alojada en [GitHub Pages](https://xosmar.github.io/hacker-news-es/) y se actualiza sola cada vez que subo mejoras al repositorio.

## 2. El detalle de la barra de direcciones y `assetlinks.json`

Al probar el primer APK en Android, la aplicación abría bien, pero mostraba la barra de direcciones superior. Para que Android confíe en el paquete y lo muestre a pantalla completa como app nativa, hace falta verificar la relación entre el dominio y la firma del APK mediante **Digital Asset Links**.

Los ajustes clave fueron:
* Subir `.well-known/assetlinks.json` en la raíz del dominio (`https://xosmar.github.io/.well-known/assetlinks.json`) indicando el `package_name` (`io.github.xosmar.twa`) y la huella `sha256_cert_fingerprints`
* Añadir `include: [.well-known]` en `_config.yml` para que Jekyll incluyera la carpeta oculta al generar el sitio (ya que por defecto ignora rutas que empiezan por punto)
* Comprobar que la clave del JSON estuviera exactamente como `"relation"` en inglés (y no traducida al español en la vista del navegador)

## 3. Instalarlo en Android y descargarlo desde GitHub

Con el archivo publicado y verificado, bastó con borrar los datos de la aplicación en Android (o reinstalar el APK) para forzar una nueva comprobación del dominio: desde ese momento la app abre a pantalla completa sin barra de URL.

<img src="{{ '/assets/img/hacker-news-es-android.jpg' | relative_url }}" alt="Hacker News en Español funcionando en Android a pantalla completa" class="post-img-mobile" />

* **Webapp:** [https://xosmar.github.io/hacker-news-es/](https://xosmar.github.io/hacker-news-es/)
* **APK para Android:** Disponible en las [Releases del repositorio en GitHub](https://github.com/xosmar/hacker-news-es/releases/latest) (permite instalar el `.apk` directamente en Android tras autorizar la instalación desde el navegador o gestor de archivos)
