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

La galería de FIPQ y Witchu usa fondo oscuro, capturas reales y una entrada escalonada al desplazarse. Cada captura hace un paneo sutil en bucle, muestra un enlace directo al sitio publicado y lleva una descripción breve de su recorrido UX/UI. Los colores propios de cada proyecto aparecen dentro de su captura; la interfaz de Tukur mantiene su paleta de blanco, tinta y cobalto.

El inicio usa el logo original como centro del engranaje, con tres etapas que avanzan solas y también se pueden elegir manualmente. El engranaje y sus órbitas acompañan el movimiento del cursor y del desplazamiento. Al recorrer la página, las secciones aparecen por etapas, la franja tipográfica y los trazos acompañan la lectura y las vistas de proyecto se mueven suavemente. El botón «Reducir movimiento» y la preferencia del sistema detienen las animaciones; las etapas siguen disponibles para elegir manualmente. Los enlaces de la galería abren las experiencias publicadas para explorarlas en vivo.

La oferta principal publicada se concentra en sitios web, portafolios y dirección digital. Las necesidades de automatización, integraciones y análisis de datos se evalúan según alcance y equipo, como expresa el cuestionario de Tukur.

El dominio oficial es `tukursolutions.com`; las URL canónicas y los metadatos sociales ya usan ese dominio.
