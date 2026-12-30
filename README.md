# 🫙 Mi lacena

App web instalable (PWA) para llevar el stock de la lacena y la heladera desde el celular.

**Probala:** https://gregoruttimaxi24.github.io/Mi-lacena/

## Funciones

- Estantes por categoría, con tres estados por producto: **Hay**, **Poco** y **No**.
- Alta de productos con nombre, categoría y foto opcional.
- Buscador.
- Lista de compras automática con lo que falta o queda poco.
- Sugerencias de comidas según los ingredientes disponibles.
- Opción de deshacer al quitar un producto o marcar una comida como cocinada.
- Modo claro y oscuro.

## Tecnologías

- HTML, CSS y JavaScript, sin frameworks.
- `localStorage` para guardar los datos.
- Web App Manifest y Service Worker para instalarla y usarla sin conexión.
- GitHub Pages como hosting.

## Instalación en el celular

- **Android (Chrome):** menú ⋮ → *Instalar app* o *Agregar a la pantalla principal*.
- **iPhone (Safari):** *Compartir* → *Agregar a inicio*.

## Ejecutar en tu computadora

```bash
git clone https://github.com/GregoruttiMaxi24/Mi-lacena.git
cd Mi-lacena
python -m http.server 8000
```

Después abrí `http://localhost:8000`.

## Privacidad

Los productos y las fotos se guardan solo en el navegador de cada dispositivo. No hay cuentas ni sincronización, y si borrás los datos del navegador se pierden.

## Próximas mejoras

- [ ] Editar productos
- [ ] Más recetas
- [ ] Exportar e importar la lacena
- [ ] Escaneo de código de barras
- [ ] Lacena compartida entre varias personas

## Créditos

Desarrollada por **Máximo Gregorutti** ([@GregoruttiMaxi24](https://github.com/GregoruttiMaxi24)).

Imágenes: [Fluent Emoji](https://github.com/microsoft/fluentui-emoji), de Microsoft, con licencia MIT.
