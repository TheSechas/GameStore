# GameStore

Tienda de videojuegos ficticia desarrollada como proyecto académico para la asignatura de Implantación de Aplicaciones Web (IAW), correspondiente al Grado Superior de Administración de Sistemas Informáticos en Red (ASIR).

El proyecto consiste en una aplicación web que simula la experiencia de una tienda digital mediante un catálogo interactivo, fichas de videojuegos y un carrito de compra.

🎮 [**Ver demo online**](https://thesechas.github.io/GameStore/) · [Ver código fuente](https://github.com/TheSechas/GameStore)

## Funcionalidades

- **Página principal:** juegos destacados, slider de imágenes y carrusel de ofertas.
- **Catálogo:** listado de 25 videojuegos con imágenes, precios e información.
- **Filtros:** selección de juegos por categoría y plataforma.
- **Detalles de videojuegos:** fichas individuales con descripciones, plataformas, tráileres y puntuaciones.
- **Carrito de compra:** añadir, eliminar y gestionar productos mediante `localStorage`.
- **Usuarios:** páginas de registro e inicio de sesión con código PHP de carácter demostrativo.
- **Contacto:** formulario con validación básica mediante JavaScript.
- **Diseño responsive:** interfaz adaptable a diferentes tamaños de pantalla.

## Tecnologías utilizadas

- **HTML5:** estructura y contenido de las páginas.
- **CSS3:** diseño, estilos y adaptación responsive.
- **JavaScript:** interactividad, filtros, carruseles y gestión del carrito.
- **PHP:** desarrollo de las páginas de registro, inicio de sesión y gestión de sesiones.
- **MySQL / PDO:** código de conexión y consultas previsto para la gestión de usuarios.
- **Font Awesome:** iconografía de la interfaz.

## Demo online

La aplicación está publicada mediante GitHub Pages como demostración de la interfaz y las funcionalidades desarrolladas en el frontend.

**Limitaciones de la versión publicada:**

- GitHub Pages no ejecuta código PHP ni proporciona un servidor MySQL, por lo que el registro, el inicio de sesión y la gestión de sesiones no están disponibles.
- El formulario de contacto valida los campos y muestra una confirmación simulada, pero no envía mensajes.
- El proceso de compra es simulado y no incluye pasarela de pago ni gestión real de pedidos.
- El carrito utiliza `localStorage`, por lo que los datos se almacenan localmente en el navegador.

El repositorio conserva los archivos PHP desarrollados durante el proyecto, aunque su funcionamiento requiere un entorno de servidor compatible.

## Estructura del proyecto

```text
GameStore/
│
├── CSS/
│   └── estilos.css
│
├── IMG/
│   └── Imágenes y recursos gráficos
│
├── JS/
│   ├── carrito.js
│   ├── carrusel.js
│   ├── filtrado.js
│   ├── form.js
│   ├── main.js
│   └── slider.js
│
├── PHP/
│   ├── config.php
│   ├── login.php
│   └── register.php
│
├── index.html
├── catalogo.html
├── detalle-juego.html
├── carrito.html
├── contacto.html
├── sobre.html
├── inicio.php
├── bienvenido.php
├── logout.php
└── README.md
```

## Notas del proyecto

- Proyecto académico de carácter demostrativo.
- El catálogo utiliza datos definidos en HTML y JavaScript, sin conexión a una API externa.
- El carrito almacena los productos en el almacenamiento local del navegador (`localStorage`).
- El proceso de compra es simulado y no incluye pasarela de pago ni gestión real de pedidos.
- El formulario de contacto valida los campos, pero no realiza un envío real.
- Las páginas de usuarios incluyen código PHP de prueba; su funcionamiento requiere un entorno PHP y una base de datos correctamente configurados.

## Autor

**Sergio González García**

Proyecto académico — Administración de Sistemas Informáticos en Red (ASIR).

