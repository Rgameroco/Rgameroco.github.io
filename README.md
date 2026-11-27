# rgameroco.github.io

Portafolio personal de **Ricardo Gamero**, Senior Data Engineer (AWS · Python · Fintech &amp; Banca).

🌐 **Sitio:** https://rgameroco.github.io

## Contenido

- Perfil, experiencia con resultados medibles y stack técnico.
- Proyectos destacados, entre ellos el
  [pipeline de contrataciones públicas del Perú](https://github.com/Rgameroco/peru-procurement-data-pipeline).
- CV descargable en español e inglés (`assets/`). La versión pública no incluye datos de contacto sensibles.

## Tecnología

Una sola página en HTML y CSS, sin dependencias ni proceso de build:

- diseño adaptable a celular y escritorio;
- modo claro u oscuro según la preferencia del sistema;
- publicada con **GitHub Pages** desde la rama `main`.

## Desarrollo local

Abre `index.html` en el navegador, o sírvela con un servidor estático:

```bash
python -m http.server 8000
```

y visita http://localhost:8000.

## Flujo de trabajo

Se usa **Git Flow**: los cambios entran por ramas `feature/*` hacia `develop`, y cada versión
se publica uniendo `develop` en `main` con un tag (`v1.0.0`, `v1.1.0`…).
