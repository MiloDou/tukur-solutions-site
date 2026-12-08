---
name: Tukur Solutions
description: Estudio digital de Guatemala: páginas web, herramientas de trabajo y reportes de datos claros.
colors:
  paper: "#ffffff"
  paper-strong: "#f8fafc"
  ink: "#182230"
  night: "#0b1017"
  night-soft: "#a9b4c3"
  muted: "#596575"
  accent: "#2858cc"
  accent-deep: "#1d4299"
  sand: "#e2e7f0"
  line: "#cfd5df"
typography:
  display:
    fontFamily: "Manrope, sans-serif"
    fontSize: "clamp(48px, 6.5vw, 88px)"
    fontWeight: 700
    lineHeight: 0.99
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Manrope, sans-serif"
    fontSize: "clamp(36px, 5vw, 62px)"
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: "-0.04em"
  title:
    fontFamily: "Manrope, sans-serif"
    fontSize: "clamp(20px, 2.1vw, 26px)"
    fontWeight: 700
    lineHeight: 1.15
  body:
    fontFamily: "Manrope, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.75
  label:
    fontFamily: "Manrope, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: 1.5
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.paper-strong}"
    typography: "{typography.label}"
    padding: "13px 18px"
  button-primary-hover:
    backgroundColor: "{colors.accent-deep}"
    textColor: "{colors.paper-strong}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    padding: "13px 18px"
  contact-screen:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper-strong}"
---

# Sistema de diseño: Tukur Solutions

## Overview

**Creative North Star: "El taller del búho"**

Tukur se presenta como un estudio digital de Guatemala que crea páginas web, herramientas para organizar el trabajo y reportes de datos fáciles de entender. La página explica sus servicios con palabras sencillas, muestra cómo trabaja, presenta una demostración interactiva con datos ficticios y dos proyectos publicados. El logo original es la firma y debe permanecer claro, completo y fácil de reconocer.

La identidad usa mucho espacio, una jerarquía editorial clara y una paleta corta. Las expresiones de cada cliente pueden ser distintas entre sí; el marco de Tukur conserva siempre su propia voz. La referencia editorial de Awesome DESIGN.md para Mistral.ai orientó la jerarquía, el ritmo y el uso selectivo del acento; sus colores, tipografías y elementos de marca no forman parte de Tukur.

**Características clave:**

- Logo original de búho y engranaje, sin redibujar ni recolorear.
- Blanco, tinta azul oscuro y un único acento cobalto.
- Manrope en todos los textos, con pesos asignados por función.
- Composición editorial de bordes rectos y líneas finas, con capturas de proyectos de esquinas redondeadas y círculos como motivo secundario.
- El logo original, centrado sobre un fondo claro y enmarcado por dos círculos estáticos y discretos.
- Transiciones de pantalla que enlazan la explicación del estudio, el proceso y dos proyectos publicados.

## Colors

El blanco da aire al contenido; la tinta sostiene la lectura; el cobalto dirige la atención hacia ideas y acciones importantes.

### Primary

- **Cobalto** (`{colors.accent}`, `#2858cc`): CTA principal, palabras clave del hero, trazos del engranaje y estados de foco.
- **Cobalto profundo** (`{colors.accent-deep}`, `#1d4299`): hover, enlaces y etiquetas que necesitan contraste sobre superficies claras.
- **Noche** (`{colors.night}`, `#0b1017`): fondo de las pantallas que muestran trabajo publicado y cierre de contacto.
- **Texto sobre noche** (`{colors.night-soft}`, `#a9b4c3`): párrafos y datos secundarios sobre superficies oscuras.

### Neutral

- **Blanco base** (`{colors.paper}`, `#ffffff`): fondo principal.
- **Blanco frío** (`{colors.paper-strong}`, `#f8fafc`): secciones de respiro, superficies puntuales y texto de botones azules o paneles oscuros.
- **Tinta** (`{colors.ink}`, `#182230`): títulos, texto principal y panel final de contacto.
- **Gris de lectura** (`{colors.muted}`, `#596575`): párrafos secundarios y metadatos legibles.
- **Azul niebla** (`{colors.sand}`, `#e2e7f0`): superficie secundaria de apoyo, especialmente alrededor de imágenes de proyectos.
- **Línea** (`{colors.line}`, `#cfd5df`): divisores, bordes y estructura de las retículas.

**Regla de acento:** el cobalto debe señalar decisiones, acciones o conexiones. No llenar paneles enteros de azul solo para que parezcan tecnológicos.

**Regla de proyectos:** los colores de FIPQ y Witchu pueden aparecer dentro de sus capturas o piezas visuales y en los detalles que describen el caso. No pasan a la navegación, los botones ni las demás secciones de Tukur.

## Typography

**Familia única:** Manrope, con `sans-serif` como respaldo. Su geometría limpia sostiene el carácter tecnológico; el ritmo, la escala y el espacio permiten la expresión artística sin agregar otra fuente.

### Jerarquía

- **Texto que acompaña al logo y títulos:** Manrope Semibold `600` o Bold `700`. Las letras ya integradas en el PNG original se conservan intactas. El titular principal usa `700`, `clamp(48px, 6.5vw, 88px)`, una interlínea de `0.99` y un interletrado de `-0.035em`.
- **Encabezados de sección:** Manrope `700`, aproximadamente `clamp(36px, 5vw, 62px)`, interlínea `1.04`; filosofía y proyectos pueden crecer hasta `72px`.
- **Títulos de servicio y proyecto:** Manrope `600` o `700`, de `20px` a `30px` según la jerarquía.
- **Textos y párrafos:** Manrope Regular `400`, normalmente de `14px` a `19px`, con interlínea generosa cercana a `1.75`. Evitar renglones demasiado largos.
- **Botones y etiquetas:** Manrope Medium `500`, con tamaño que siga siendo legible. Las mayúsculas se reservan para etiquetas breves; los párrafos se escriben en caja normal.

**Regla de peso:** los pesos de la línea anterior son la guía de marca definida por el usuario. Los botones y etiquetas del sitio usan `500`; los títulos y el texto junto al logo usan `600` o `700`.

## Layout

El contenido ocupa hasta `1240px` y se centra. El margen lateral es de `32px` en escritorio y se reduce a `20px` en móvil.

La navegación forma un recorrido de siete pantallas: inicio, servicios, proceso, demostración, dos casos de trabajo y contacto. Cada pantalla llena al menos el alto visible, con ajuste de desplazamiento por proximidad en escritorio y desplazamiento libre en móvil. El hero explica qué hace Tukur junto al logo; las pantallas de proyectos muestran una necesidad, lo que se hizo y un enlace al sitio publicado. En móvil, todas las composiciones se apilan y conservan su orden de lectura.

## Elevation & Depth

La página es principalmente plana. Los divisores y los cambios entre blanco y tinta crean estructura. La galería de proyectos usa un fondo oscuro para dar presencia a las capturas. La barra fija de navegación usa una superficie blanca de alta opacidad con desenfoque suave: el contenido sigue pasando por debajo y la barra conserva su jerarquía. Cuando el sistema solicita menos transparencia o más contraste, la superficie pasa a blanco sólido. No se usan superficies translúcidas en el resto de la página. La navegación móvil y el control de movimiento se separan con bordes; el logo recibe una sombra externa neutra para destacarlo sin modificar los píxeles del archivo.

La pantalla de contacto usa tinta oscura como cierre visual. Los círculos que enmarcan el logo aportan profundidad sin competir con el mensaje ni con el botón de contacto.

## Shapes

Los botones generales y paneles tienen esquinas rectas. Las capturas de proyectos y sus acciones tienen esquinas redondeadas para darles un tratamiento de galería. Los contornos finos y las separaciones lineales expresan orden. Los círculos pertenecen al universo del búho y el engranaje; son un motivo con significado, no una decoración para repetir en cada elemento.

El activo oficial es [`assets/tukur-logo-original.png`](assets/tukur-logo-original.png), PNG RGBA transparente de `422 × 497`, idéntico al archivo original del workspace. Mantener su proporción y área de seguridad visual. Se permite cambiar el color del entorno y añadir luz mediante CSS alrededor del logo; no estirar, recortar, redibujar, sustituir letras, recolorear ni añadir elementos dentro del propio PNG.

## Components

### Botones y enlaces

- **Primario:** recto, cobalto con texto blanco, alto mínimo de `48px` y relleno actual de `13px 18px`. En hover pasa a cobalto profundo; el movimiento de `-2px` es breve y secundario.
- **Secundario:** superficie clara, borde fino y tinta. En hover cambia borde y texto hacia cobalto profundo.
- **Enlace editorial:** subrayado visible, texto cobalto profundo y flecha ascendente cuando conduce al contacto o a una página publicada.
- **Foco:** contorno de `3px` en cobalto, separado `4px` del elemento. Conservar al menos `44 × 44px` de área operable para controles táctiles.

### Navegación

Barra superior fija con el logo, enlaces a servicios, proceso y proyectos y un CTA de contacto. Su desenfoque discreto la separa del contenido que pasa por debajo sin competir con la marca. La sección activa queda marcada mientras el visitante avanza; los enlaces permiten saltar entre pantallas. En móvil los enlaces se muestran en un panel vertical controlado por un botón con estado accesible; Escape lo cierra. El desplazamiento sigue bajo control del visitante.

### Recorrido

El recorrido presenta tres servicios, cuatro etapas de trabajo, una demostración con vistas de solicitudes, proyectos y reportes, y dos proyectos publicados. La demostración permite recorrer cinco estados de una solicitud y está identificada claramente como un ejemplo con datos ficticios. Los botones responden al presionarlos; al avanzar o volver, las tareas y el reporte cambian juntos, y las barras acompañan sus valores. Cada pantalla mantiene una idea principal y un enlace claro al paso siguiente. No atrapar el scroll ni esconder contenido para crear el efecto.

### Casos de trabajo

Las pantallas de proyectos presentan el Festival Internacional de Poesía de Quetzaltenango y Witchu con una explicación breve del trabajo realizado y un enlace al sitio publicado. La vista previa del festival usa la captura de la portada publicada proporcionada por el usuario, con sus accesos al festival y Metáfora Editores; se muestra completa y sin capas que recreen su texto o símbolo. El caso describe sus rutas al manifiesto, programa y catálogo. No atribuir resultados, funciones ni tareas que el proyecto no documente. El análisis de datos se presenta como un servicio; los valores de la demostración son ficticios.

### Escenario del logo y movimiento

El logo original permanece centrado, completo y sobre una superficie clara. El hero no lleva fondos en movimiento ni adornos que se crucen con el logo. Las pantallas de servicios, proceso y proyectos aparecen con transiciones breves; la demostración cambia entre vistas y etapas al pulsar sus controles. Las respuestas empiezan al presionar, los cambios pueden revertirse con la etapa anterior y los estados relacionados permanecen sincronizados. En escritorio, el ajuste de scroll es por proximidad; no se impide avanzar libremente. En móvil no hay ajuste forzado. Mantener el control visible para reducir animaciones y respetar `prefers-reduced-motion`, `prefers-reduced-transparency` y `prefers-contrast`; el movimiento nunca condiciona la lectura ni el acceso a los sitios publicados.

## Do's and Don'ts

### Do

- **Do** usar el PNG original transparente y darle presencia con espacio, escala y luz externa.
- **Do** mantener la secuencia blanco → información clara → galería oscura de trabajo real → panel de contacto oscuro.
- **Do** aplicar Manrope con los pesos de marca: `600/700` títulos, `400` párrafos y `500` botones y etiquetas.
- **Do** reservar el cobalto para llamadas a la acción, enlaces, foco y conexiones visuales.
- **Do** usar desenfoque translúcido solo en la navegación fija, donde separa una capa funcional del contenido que se desplaza.
- **Do** mostrar el aporte de Tukur junto al trabajo de cada cliente, con crédito preciso.
- **Do** permitir que la experiencia funcione sin animación y con teclado.

### Don't

- **Don't** modificar la forma, color, letras o proporción del logo.
- **Don't** tomar los colores de un cliente como colores generales de Tukur.
- **Don't** añadir degradados, vidrio decorativo, brillos o chips que desplacen el trabajo y el mensaje.
- **Don't** usar ilustraciones genéricas de IA para representar el criterio humano.
- **Don't** usar mayúsculas en párrafos ni etiquetas diminutas para sostener el estilo editorial.
- **Don't** mostrar datos ficticios sin identificarlos como ejemplos ni atribuir resultados a proyectos sin evidencia pública.
