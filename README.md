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

Tukur se presenta como un estudio digital de Guatemala que diseña experiencias UX/UI y construye sitios web, sistemas y automatizaciones a la medida. La página explica los servicios, el proceso y dos proyectos publicados: FIPQ + Metáfora Editores y Witchu.

El recorrido se organiza en siete pantallas: inicio, servicios, proceso, una demo interactiva de muestra, dos casos y contacto. En escritorio, el ajuste suave acompaña cada pantalla completa; en móvil el desplazamiento queda libre. La navegación indica la sección activa y permite saltar directamente a servicios, proceso, demo, proyectos o contacto.

La demo de seguimiento permite avanzar por cinco estados de un flujo y se identifica como prototipo conceptual. Las capturas de FIPQ y Witchu enlazan a sus sitios publicados. El caso de sistemas no se presenta como un proyecto entregado: se describe como un servicio y su alcance se define con cada cliente. El patrón Truchet animado acompaña al logo en el hero; el control «Reducir movimiento» y la preferencia del sistema detienen las animaciones sin ocultar contenido ni bloquear la navegación.

El dominio oficial es `tukursolutions.com`; las URL canónicas y los metadatos sociales ya usan ese dominio.
