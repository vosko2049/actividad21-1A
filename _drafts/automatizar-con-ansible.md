---
layout: post
title: "Automatizar la instalación con Ansible"
categories: automatización
tags: [ansible, automatizacion, servidores]
author: Bosco Pérez Sañudo
---

Borrador en curso: automatizar con Ansible la instalación de Apache que hicimos
a mano en la primera práctica.

## Objetivo

Que un solo playbook deje el servidor web instalado y en marcha, sin repetir
los comandos en cada máquina.

```yaml
- name: Instalar Apache
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: true
```

Pendiente: completar el playbook, probarlo en el laboratorio y añadir capturas.
