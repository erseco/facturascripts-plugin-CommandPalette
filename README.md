# CommandPalette para FacturaScripts

[![Probar en Playground](https://img.shields.io/badge/Playground-Probar%20ahora-007bff)](https://erseco.github.io/facturascripts-playground/?blueprint=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-CommandPalette%2Frefs%2Fheads%2Fmain%2Fblueprint.json)
[![Versión](https://img.shields.io/github/v/release/erseco/facturascripts-plugin-CommandPalette?label=versi%C3%B3n)](https://github.com/erseco/facturascripts-plugin-CommandPalette/releases/latest)
[![CI](https://github.com/erseco/facturascripts-plugin-CommandPalette/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/erseco/facturascripts-plugin-CommandPalette/actions/workflows/ci.yml)
[![Cobertura](https://codecov.io/gh/erseco/facturascripts-plugin-CommandPalette/branch/main/graph/badge.svg)](https://codecov.io/gh/erseco/facturascripts-plugin-CommandPalette)
[![FacturaScripts mínimo](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-CommandPalette%2Fmain%2Ffacturascripts.ini&search=min_version%5Cs*%3D%5Cs*(%5B%5Cd.%5D%2B)&replace=%E2%89%A5%20%241&label=FacturaScripts&color=007bff)](https://facturascripts.com)

Paleta de comandos moderna para FacturaScripts, inspirada en VS Code, GitHub y Cloudflare. Navega rápidamente por toda la aplicación usando el teclado.

<p align="center">
  <img src=".github/screenshot.png" alt="Paleta de comandos con los resultados de una búsqueda" width="700">
</p>

## Características

- **Paleta de comandos**: Pulsa `Ctrl+K` (Windows/Linux) o `Cmd+K` (Mac) para abrir el buscador
- **Búsqueda difusa**: Encuentra opciones escribiendo solo unas letras
- **Creación rápida**: Comandos automáticos "Nuevo Producto", "Nuevo Cliente", etc.
- **Atajos de teclado**: `Alt+N` para crear registro, `Alt+S` para guardar
- **Navegación con teclado**: Flechas arriba/abajo, Enter para seleccionar, Escape para cerrar

## Permisos y empresas

La paleta ofrece las páginas del menú de FacturaScripts. Para mostrar
**Nuevo Producto**, por ejemplo, se necesita tanto el listado de productos
en el menú como el permiso de actualización en `EditProducto`. Si no hay un
botón nativo de alta, `Alt+N` y `Alt+Insert` utilizan ese mismo conjunto de
atajos. Tener acceso de lectura al listado no habilita el alta.

Los atajos fijos
(ajustes, plugins, panel y búsqueda global) solo aparecen si el menú o el
buscador del usuario también los ofrece. La paleta no busca registros ni
importes. FacturaScripts comprueba los permisos al abrir la página.

Con [MultiCompany](https://github.com/erseco/facturascripts-plugin-MultiCompany)
(0.6 o posterior), el menú de un usuario restringido tampoco incluye las páginas
que MultiCompany le denegaría, y la paleta hereda ese filtro sin depender del
plugin.

## Atajos de teclado

| Acción | Windows/Linux | Mac |
|--------|---------------|-----|
| Abrir paleta | `Ctrl+K` | `Cmd+K` |
| Nuevo registro | `Alt+N` | `Option+N` |
| Guardar | `Alt+S` | `Option+S` |

## Instalación

1. Descarga el ZIP desde [Releases](../../releases/latest)
2. Ve a **Panel de Admin > Plugins** en FacturaScripts
3. Sube el archivo ZIP y activa el plugin

## Licencia

LGPL-3.0. Ver [LICENSE](LICENSE) para más detalles.
