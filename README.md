# CommandPalette para FacturaScripts

[![codecov](https://codecov.io/gh/erseco/facturascripts-plugin-CommandPalette/branch/main/graph/badge.svg)](https://codecov.io/gh/erseco/facturascripts-plugin-CommandPalette)

<a href="https://erseco.github.io/facturascripts-playground/?blueprint=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-CommandPalette%2Frefs%2Fheads%2Fmain%2Fblueprint.json">
  <img src="https://raw.githubusercontent.com/erseco/facturascripts-playground/refs/heads/main/ogimage.png" alt="Try CommandPalette in your browser" width="220">
</a><br>
<small><a href="https://erseco.github.io/facturascripts-playground/?blueprint=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-CommandPalette%2Frefs%2Fheads%2Fmain%2Fblueprint.json">Try in your browser</a></small>

Paleta de comandos moderna para FacturaScripts, inspirada en VS Code, GitHub y Cloudflare. Navega rápidamente por toda la aplicación usando el teclado.

<p align="center">
  <img src=".github/screenshot.png" alt="CommandPalette Screenshot" width="600">
</p>

## Características

- **Paleta de comandos**: Pulsa `Ctrl+K` (Windows/Linux) o `Cmd+K` (Mac) para abrir el buscador
- **Búsqueda difusa**: Encuentra opciones escribiendo solo unas letras
- **Creación rápida**: Comandos automáticos "Nuevo Producto", "Nuevo Cliente", etc.
- **Atajos de teclado**: `Alt+N` para crear registro, `Alt+S` para guardar
- **Navegación con teclado**: Flechas arriba/abajo, Enter para seleccionar, Escape para cerrar

## Permisos y empresas

La paleta no consulta registros: solo ofrece las páginas del menú, que
FacturaScripts construye con los permisos del usuario. Los atajos fijos
(ajustes, plugins, panel y búsqueda global) solo aparecen si el menú o el
buscador del usuario también los ofrece. Por eso la paleta nunca muestra
números de documento, importes ni datos de otra empresa.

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
