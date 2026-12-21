# actividad21-1A · Apuntes de IAW

Blog Jekyll (tema Minima) del ejercicio 1A de la Actividad 2.1.

- **GitHub Pages:** [https://vosko2049.github.io/actividad21-1A/](https://vosko2049.github.io/actividad21-1A/) (GitHub Actions compila y despliega desde `main`; en Settings → Pages la fuente debe ser **GitHub Actions**).
- **Amazon S3 (ejercicio 1B):** compilar con
  `bundle exec jekyll build --config _config.yml,_config.s3.yml`
  y subir el contenido de `_site/` al bucket `iaw-actividad21-1b-perez-bosco`.
- **Servidor del laboratorio:** subir el contenido de `_site/` compilado al
  sitio por defecto de Nginx/Apache del nodo-1.
