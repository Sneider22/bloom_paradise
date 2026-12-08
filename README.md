<div align="center">

# Bloom Paradise

Sitio web de presentación y ventas para **Bloom Paradise**, una tienda de arreglos florales y regalos artesanales ubicada en Madeira, Portugal. La página actúa como catálogo visual interactivo y canal directo de contacto con clientes a través de WhatsApp.

[![Ver sitio](docs/badges/ver-sitio-bloom-paradise.svg)](https://bloom-paradise.vercel.app)
[![Instagram](docs/badges/instagram-bloom-paradise27.svg)](https://www.instagram.com/bloom_paradise27/)

![React](docs/badges/react-19.svg)
![Vite](docs/badges/vite-8.svg)
![Tailwind CSS](docs/badges/tailwind-css-4.svg)
![Framer Motion](docs/badges/framer-motion.svg)

</div>

---

## Propósito

Bloom Paradise ofrece arreglos elaborados con flores frescas, cajas regalo, bouquets y decoraciones para todo tipo de ocasión especial. El objetivo del sitio es presentar el catálogo de productos de forma atractiva, transmitir la identidad de la marca y reducir la fricción entre el cliente y el pedido, redirigiendo directamente a una conversación de WhatsApp con un mensaje preformateado.

---

## Funcionalidades

- **Hero con carrusel de productos** — Presenta los arreglos destacados mediante un slider con transición cruzada automática y efecto tilt 3D al mover el cursor.
- **Catálogo paginado** — Galería completa de arreglos en formato polaroid con 6 productos por página. Cada tarjeta enlaza directamente a WhatsApp con el nombre del producto incluido en el mensaje.
- **Sección de categorías** — Agrupa los arreglos por ocasión (cumpleaños, aniversario, navidad, amor y amistad, entre otras). Cada categoría redirige también al canal de WhatsApp.
- **Cómo funciona** — Explica el proceso de compra en tres pasos simples: elegir el arreglo, escribir por WhatsApp y recibir el pedido.
- **Footer con contacto directo** — Acceso rápido a Instagram y WhatsApp, junto con un botón de llamada a la acción.

---

## Estructura del proyecto (Versión 1)

```
src/
├── components/
│   ├── Navbar.jsx          # Navegación principal
│   ├── Hero.jsx            # Sección inicial con carrusel y texto de bienvenida
│   ├── CollageSection.jsx  # Catálogo paginado de arreglos
│   ├── Categories.jsx      # Tarjetas de categorías por ocasión
│   ├── HowItWorks.jsx      # Proceso de compra paso a paso
│   └── Footer.jsx          # Pie de página con redes sociales y CTA
├── App.jsx                 # Composición principal de la página
├── index.css               # Variables de diseño y estilos base
└── main.jsx                # Punto de entrada de React
```

---

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| React 19 | Framework de UI |
| Vite 8 | Bundler y servidor de desarrollo |
| Tailwind CSS 4 | Utilidades de estilos |
| Framer Motion | Animaciones e interacciones |

---

## Autores

Desarrollado por **Sneider Araque** y **Freddy Alemán**.

[![GitHub](docs/badges/github-sneider22.svg)](https://github.com/Sneider22)
[![GitHub](docs/badges/github-freddyalemaan.svg)](https://github.com/FreddyAlemaan)
