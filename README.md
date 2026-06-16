# EQUIPAMIENTOCLINICOHHHAV3

## Editor de Diagramas de Flujo

Aplicación web para crear **diagramas de flujo** directamente en el navegador.
Está contenida en un único archivo (`index.html`) sin dependencias externas:
solo HTML, CSS y JavaScript. Funciona offline.

### Cómo usarlo

Abre `index.html` en cualquier navegador moderno (doble clic en el archivo).
No requiere instalación ni servidor.

### Funcionalidades

- **5 tipos de formas**: Inicio/Fin (terminador), Proceso, Decisión (rombo),
  Entrada/Salida (datos) y Documento.
- **Añadir**: haz clic en una forma de la barra superior.
- **Mover**: arrastra cualquier nodo por el lienzo.
- **Conectar**: arrastra desde uno de los puntos azules del borde de un nodo
  hasta otro nodo para crear una flecha.
- **Editar texto**: doble clic en un nodo para escribir; doble clic en una
  flecha para ponerle etiqueta (p. ej. *Sí* / *No*).
- **Propiedades**: panel lateral para cambiar el texto, el color de relleno y
  el color de borde del elemento seleccionado.
- **Lienzo infinito**: arrastra el fondo para desplazarte y usa la rueda del
  ratón (o los botones de zoom) para acercar/alejar. Botón "ajustar a pantalla".
- **Cuadrícula** con ajuste automático (activable/desactivable).
- **Deshacer / Rehacer** (`Ctrl+Z` / `Ctrl+Y`).
- **Guardado automático** en el navegador (localStorage).
- **Importar / Exportar** el diagrama como archivo `.json`.
- **Exportar** la imagen como **PNG** o **SVG**.

### Atajos de teclado

| Atajo | Acción |
|-------|--------|
| `Supr` / `Retroceso` | Eliminar elemento seleccionado |
| `Ctrl/Cmd + Z` | Deshacer |
| `Ctrl/Cmd + Y` o `Ctrl/Cmd + Shift + Z` | Rehacer |
| `Ctrl/Cmd + S` | Guardar |
| `Esc` | Cancelar conexión / deseleccionar |
