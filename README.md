# Dekálogos

Viaje 3D interactivo (Three.js r128) por los ocho grandes géneros bíblicos y paisajes inspirados en Colombia, contenido en un único archivo liviano (`index.html`, ~2.3 MB) sin imágenes externas pesadas.

## Ejecutar en local

```bash
npm install
npm run dev
```

Abre la URL que muestra Vite (por defecto `http://localhost:3000`). También puedes abrir `index.html` directamente en un navegador moderno.

## Compilar para producción

```bash
npm run build
npm run preview
```

## Estructura principal

- `index.html` — Motor 3D, mundos, clima, nubes volumétricas, sombras suaves, fauna/flora regional, audio procedural y sistema modular (`window.DEKALOGOS_MODS`).
- `vite.config.ts` / `package.json` — Configuración de desarrollo y compilación.
