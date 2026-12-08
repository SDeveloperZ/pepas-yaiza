# Pepas Yaiza — Web de pedidos por WhatsApp

Tienda online para Pepas Yaiza, un emprendimiento de pepas y galletitas artesanales que vendía solo por WhatsApp, mandando fotos sueltas y una lista de precios difícil de leer. La web reemplaza ese ida y vuelta: el cliente arma su pedido y lo envía ya escrito al WhatsApp del negocio. El pago es en efectivo al retirar.

## Funcionalidades

- Catálogo de 27 productos con fotos reales, agrupados en 5 categorías (Pepas Yaiza, Pepas Il Cuoco, Scones, Talitas y crackers, Alfajores y merengadas).
- Tarjetas inspiradas en las etiquetas de cada producto: sabor en tipografía manuscrita con el color de su etiqueta e ingredientes destacados.
- Filtros por categoría, buscador sin acentos y vista alternativa en lista (tipo lista de precios).
- Carrito con cantidades, subtotal por producto y total en pesos argentinos.
- Envío del pedido por WhatsApp con mensaje pre-armado (productos, cantidades, total, nombre, día de retiro y comentarios).
- El pedido y los datos del cliente se guardan en el navegador (localStorage).
- Galería de fotos por producto, modo claro/oscuro automático y diseño mobile-first.

## Tecnología

- HTML, CSS y JavaScript puro, sin frameworks ni build: un solo `index.html` + carpeta `img/`.
- Imágenes optimizadas en WebP.
- Deploy estático en Vercel: https://pepas-yaiza.vercel.app

## Configuración

Al inicio del script en `index.html`:

```js
const CONFIG = {
  nombre: "Pepas Yaiza",
  whatsapp: "5491137860967",   // 549 + área + número, sin espacios
  retiro: "a coordinar por WhatsApp"
};
```

Los productos y precios están en el array `P` del mismo archivo, y los colores de cada título en `COLOR`.

## Autor

Desarrollado por **Sergio Daniel López** — [SDeveloperZ](https://github.com/SDeveloperZ) · Desarrollador web y Community Manager.
