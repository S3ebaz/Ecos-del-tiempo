# Ecos del tiempo

Una página que muestra, cada vez que la recargas o pulsas **Otra voz**, un mensaje alentador de un filósofo o filósofa distinto — desde Sócrates hasta bell hooks, pasando por Lao Tsé, Rumi, Marco Aurelio, Camus o Desmond Tutu. Una línea de tiempo marca el año en que vivió cada pensador, así que ves de un vistazo cuántos siglos separan cada voz.

- 30 frases reales, de tono esperanzador, de tradiciones filosóficas de Europa, Asia, África y América.
- Nunca repite el mismo mensaje dos veces seguidas.
- Sin dependencias ni build: un solo archivo HTML con CSS y JavaScript vanilla.
- Responsive, con soporte de teclado y respeto a `prefers-reduced-motion`.

## Ver la página localmente

Descarga `index.html` y ábrelo directamente en el navegador. No necesita servidor ni instalación.

## Publicarla en GitHub Pages

1. Crea un repositorio nuevo en GitHub (público) y sube este `index.html` (y este `README.md` si quieres) — arrastrándolos en la web de GitHub o con:
   ```
   git init
   git add index.html README.md
   git commit -m "Ecos del tiempo"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   git push -u origin main
   ```
2. En el repositorio, entra a **Settings → Pages**.
3. En "Build and deployment", elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guarda.
4. En un par de minutos tu página estará en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.

## Añadir o editar mensajes

Los mensajes viven en el arreglo `philosophers` dentro de la etiqueta `<script>` de `index.html`. Cada entrada tiene `name`, `years` (texto a mostrar), `year` (número, negativo si es a.C., usado para ubicar el punto en la línea de tiempo), `origin` y `quote`.

## Licencia

El código de esta página es de dominio público / úsalo como quieras. Las citas son de figuras históricas y de dominio público; las traducciones al español son propias.
