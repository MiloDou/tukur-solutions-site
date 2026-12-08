# Tukur Solutions — sitio de marca

Sitio estático responsive, hecho en HTML, CSS y JavaScript sin dependencias de compilación. La dirección visual usa blanco, tinta azul oscuro y cobalto, Manrope y el PNG transparente original del logo, sin alterarlo. Las reglas de marca están en `DESIGN.md`.

## Vista previa local

Abrí `index.html` en un navegador. Para probarlo con un servidor local, desde esta carpeta ejecutá:

```sh
python3 -m http.server 8000
```

Después visitá `http://localhost:8000`.

## Publicar con Cloudflare Pages desde GitHub

1. Subí esta carpeta a un repositorio propio.
2. En Cloudflare, abrí **Workers & Pages → Create → Pages → Connect to Git** y seleccioná el repositorio.
3. Para este sitio estático, dejá vacíos el comando de compilación y la carpeta de salida en la raíz del proyecto.
4. Cloudflare asignará una dirección `*.pages.dev`; luego podés agregar tu dominio en **Custom domains**.

## Portafolio

Tukur se presenta como un estudio digital de Guatemala que crea páginas web, herramientas para organizar el trabajo y reportes de datos fáciles de entender. La página explica los servicios con palabras sencillas, muestra el proceso y presenta dos proyectos publicados: el Festival Internacional de Poesía de Quetzaltenango y Witchu.

El recorrido se organiza en siete pantallas: inicio, servicios, proceso, una demo interactiva de muestra, dos casos y contacto. En escritorio, el ajuste suave acompaña cada pantalla completa; en móvil el desplazamiento queda libre. La navegación indica la sección activa y permite saltar directamente a servicios, proceso, demo, proyectos o contacto.

La demostración permite explorar las vistas de solicitudes, proyectos y reportes, y cambiar entre cinco etapas de una solicitud. Todos sus datos son ficticios. Los proyectos enlazan a sus sitios publicados; el caso del Festival Internacional de Poesía de Quetzaltenango describe la portada actual, con accesos al festival, el manifiesto, el programa y Metáfora Editores. El logo original permanece despejado en el inicio. Las transiciones de sección y el control «Reducir movimiento» respetan la preferencia del sistema.

El dominio oficial es `tukursolutions.com`; las URL canónicas y los metadatos sociales ya usan ese dominio.
