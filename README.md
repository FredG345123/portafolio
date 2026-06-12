# Portafolio · Daniel Rafael Cruz Barbosa

Portafolio personal bilingüe (ES/EN), una sola página, sin dependencias de build.

## Subir a Vercel (3 formas)

### A) Arrastrar (lo más rápido)
1. Entra a https://vercel.com e inicia sesión.
2. Comprime esta carpeta o usa "Add New > Project".
3. Vercel detecta que es un sitio estático y lo publica. Listo.

### B) Con GitHub
1. Sube esta carpeta a un repositorio en GitHub.
2. En Vercel: Add New > Project > importa el repo.
3. Framework Preset: **Other** (es HTML estático). Deploy.

### C) Con la CLI
```
npm i -g vercel
vercel
```

## Antes de publicar — edita 3 cosas en `index.html`

Busca y reemplaza estos textos por tus datos reales:
- `TU-CORREO@ejemplo.com`  -> tu correo
- `https://www.linkedin.com/in/TU-USUARIO` -> tu LinkedIn
- `https://github.com/TU-USUARIO` -> tu GitHub

## Agregar imágenes a los proyectos
Mete tus capturas en la carpeta `img/` y pon el nombre del archivo en
el campo `image` del proyecto (dentro de `PROJECTS` en `index.html`).
Si lo dejas vacío, se muestra una ficha con los datos del proyecto.

## Idioma
El botón ES/EN arriba a la derecha cambia todo el contenido y recuerda
la preferencia.
