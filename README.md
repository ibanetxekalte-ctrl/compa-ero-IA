# Compañero · Siempre a su lado

Web del proyecto **Compañero**, un asistente de voz con IA para personas mayores que viven solas. Es un sitio estático (HTML + CSS, sin build) listo para publicar en Netlify.

## Contenido

```
.
├── index.html            Página principal
├── simulacion.html       Simulación interactiva (10 situaciones, con voz)
├── 404.html              Página de error
├── favicon.svg
├── robots.txt
├── netlify.toml          Configuración de Netlify (publica la raíz, cabeceras, 404)
└── assets/
    ├── docs/             PDFs: dossier, presentación, plan de negocio, diseño del dispositivo
    └── video/            Vídeo del proyecto (dossier.mp4, comprimido a 720p) y póster
```

## Colores y estilos

La paleta azul-verde está definida con variables CSS al principio de `index.html`, `simulacion.html` y `404.html`:

- `--acc`: azul principal (enlaces, bordes y botones).
- `--acc2`: verde secundario (acentos, cifras y detalles).
- `--bg`, `--bg2`, `--surface`: fondos claros con degradado suave.
- `--text`, `--muted`, `--line`: texto y bordes.

Cada página incluye modo claro y modo oscuro automático (`prefers-color-scheme`). Si cambias un color, cámbialo en los tres archivos y en `favicon.svg` para que todo siga igual.

## Ver la web en local

Abre `index.html` en el navegador, o desde la carpeta:

```bash
python3 -m http.server 8000
```

y visita http://localhost:8000

## Subir a GitHub

```bash
git init
git add .
git commit -m "Web inicial de Compañero"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/companero-web.git
git push -u origin main
```

(Crea antes el repositorio vacío `companero-web` en github.com, sin README ni .gitignore.)

## Publicar en Netlify

1. Entra en [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**.
2. Elige **GitHub** y autoriza el acceso al repositorio `companero-web`.
3. Deja **Build command** vacío y **Publish directory** en `.` (ya lo define `netlify.toml`).
4. Pulsa **Deploy**. Cada `git push` a `main` publicará la web de nuevo.
5. Opcional: en **Site configuration → Domain management** cambia el nombre del sitio o añade tu dominio.

## Notas

- Los precios, cifras de mercado y la simulación son hipótesis y bocetos pendientes de validar (ver «Pendiente de completar» en la web y en el dossier).
- Comprobar la disponibilidad del nombre «Compañero» y del dominio antes de publicar con dominio propio.
- Para cambiar un documento, sustituye el PDF en `assets/docs/` manteniendo el mismo nombre.
