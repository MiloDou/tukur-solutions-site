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

La página se cuenta en cinco pantallas: inicio, entender, diseñar, construir y contacto. El desplazamiento conserva el control del visitante, mientras el menú señala la etapa activa y permite saltar a otra. En escritorio, el ajuste suave acerca cada pantalla completa; en móvil el desplazamiento queda libre.

Los pasos de diseño y construcción muestran capturas reales de FIPQ y Witchu, enlazadas a sus sitios publicados para explorarlos en vivo. El logo original permanece centrado en su engranaje. El control «Reducir movimiento» y la preferencia del sistema detienen las animaciones sin ocultar contenido ni bloquear la navegación.

La página prioriza el proceso de trabajo y dos proyectos publicados por encima de una lista extensa de servicios.

El dominio oficial es `tukursolutions.com`; las URL canónicas y los metadatos sociales ya usan ese dominio.
