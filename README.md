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

La galería de FIPQ y Witchu usa fondo oscuro, capturas reales y optimizadas, marcos amplios con esquinas redondeadas y una entrada escalonada al desplazarse. Cada captura tiene una acción visible para explorar el sitio publicado y responde al cursor o al foco con un movimiento leve. El aporte y la entrega de cada proyecto están visibles antes de abrir los detalles. Los colores propios de cada proyecto aparecen dentro de su captura; la interfaz de Tukur mantiene su paleta de blanco, tinta y cobalto.

El botón «Ver el proceso» está sobre cada captura: revela necesidad y decisión, y en escritorio aparecen dos anotaciones en la imagen. La entrega permanece visible en los datos del caso. El inicio presenta el titular por líneas y convierte el logo en una demostración de tres etapas: escuchar, diseñar y construir. La secuencia avanza sola y permite elegir cada etapa. El engranaje y las órbitas acompañan al logo. Al desplazarse, una franja tipográfica avanza, las secciones entran con mayor presencia, el mensaje central se ilumina palabra por palabra y las capturas de proyectos se descubren con un barrido. El engranaje también responde al cursor y al desplazamiento. El botón «Reducir movimiento» y la preferencia del sistema detienen la secuencia y desactivan las animaciones; las etapas siguen disponibles para elegir manualmente.

La oferta principal publicada se concentra en sitios web, portafolios y dirección digital. Las necesidades de automatización, integraciones y análisis de datos se evalúan según alcance y equipo, como expresa el cuestionario de Tukur.

El dominio oficial es `tukursolutions.com`; las URL canónicas y los metadatos sociales ya usan ese dominio.
