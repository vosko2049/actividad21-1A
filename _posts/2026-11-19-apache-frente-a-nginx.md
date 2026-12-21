---
layout: post
title: "Apache frente a Nginx"
date: 2026-11-19 12:30:00 +0200
categories: servidores
tags: [apache, nginx, comparativa]
author: Bosco Pérez Sañudo
image: /assets/images/nginx.svg
---

Comparamos los dos servidores web más usados en Linux.
| Característica | Apache | Nginx |
|------------------------|-------------------------------|------------------------|
| Modelo | Procesos / hilos (MPM) | Eventos, asíncrono |
| Configuración | `.htaccess` por carpeta | Centralizada |
| Contenido estático | Bueno | Muy eficiente |
Si aún no tienes Apache instalado, sigue el
[post anterior]({% post_url 2026-10-01-instalar-apache-en-ubuntu %}).

![Comparativa Apache frente a Nginx]({{ "/assets/images/nginx.svg" | relative_url }})
