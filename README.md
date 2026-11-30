# Espacio Androide · tienda de láminas

Web estática de la tienda de láminas de Espacio Androide, publicada en Netlify.

- `index.html`: la tienda (inicio, láminas, ficha, carrito, pedido, sobre mí, contacto).
- `content/laminas.json` y `content/ajustes.json`: láminas, precios, envíos y Bizum. Se editan desde `/admin`.
- `img/laminas/`: fotos de las láminas (las sube el panel).
- `admin/`: panel de gestión (Decap CMS, entra con GitHub).

Pedidos, contacto y boletín llegan por Netlify Forms (Site configuration › Forms › Form notifications para recibirlos por email).
Pago: Bizum. Al hacer el pedido, el cliente ve el importe, el móvil y el número de pedido para el concepto.
