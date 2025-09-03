# El Universo del Currículum — Micrositio

Micrositio estático (HTML/CSS/JS) para explorar dimensiones, tradiciones y debates contemporáneos del currículum.

## Estructura
- `index.html`: sitio completo (navbar, secciones, preguntas de reflexión con almacenamiento local).
- `.nojekyll`: desactiva el procesamiento de Jekyll en GitHub Pages.
- `LICENSE`: licencia MIT.

## Subir a GitHub
1. Crea un repositorio nuevo, por ejemplo: **universo-curriculum-site**.
2. Descarga y descomprime este paquete o sube los archivos vía web.
3. Sube/commitea `index.html`, `.nojekyll`, `LICENSE` y este `README.md`.

```bash
git init
git add .
git commit -m "Micrositio: Universo del Currículum"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/universo-curriculum-site.git
git push -u origin main
```

## Publicar con GitHub Pages
1. En el repo: **Settings → Pages**.
2. **Source**: *Deploy from a branch*.
3. **Branch**: `main` y **Folder**: `/ (root)` → **Save**.
4. La URL quedará: `https://<tu-usuario>.github.io/universo-curriculum-site/`.

> El sitio guarda las respuestas de las preguntas de reflexión en `localStorage` del navegador y permite exportarlas como JSON.
