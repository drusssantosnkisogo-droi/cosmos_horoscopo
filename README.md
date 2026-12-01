# COSMOS — versión Mystic

Proyecto web educativo de astrología y autoconocimiento desarrollado con:
- HTML5
- CSS3
- JavaScript
- Bootstrap 5.3
- Bootstrap Icons

## Cómo ejecutarlo
1. Descomprime `cosmos_mystic.zip`.
2. Abre la carpeta `cosmos_mystic`.
3. Abre `index.html` con tu navegador.
4. Necesitas conexión a Internet para cargar Bootstrap, Bootstrap Icons y las fuentes externas.

También puedes abrir la carpeta en Visual Studio Code y usar la extensión Live Server.

## Funcionalidades
- Navegación entre Inicio, Horóscopo, Carta astral, Compatibilidad, Calendario y Mi espacio.
- Horóscopo de los doce signos con secciones de amor, proyectos y bienestar.
- Perfil local con nombre, fecha, hora y lugar de nacimiento, edad y signo solar.
- Introducción ilustrada a Sol, Luna y ascendente.
- Comparador de compatibilidad por elemento zodiacal.
- Calendario mensual con notas e intenciones guardadas por fecha.
- Guardado local mediante `localStorage`, sin backend.

## Importante
Esta versión no crea cuentas reales ni sincroniza datos entre dispositivos. El perfil y las notas se guardan únicamente en el navegador actual. No se envían a un servidor.

Los textos astrológicos y porcentajes de compatibilidad son ilustrativos y recreativos. La rueda de carta astral es decorativa: no calcula posiciones planetarias, casas, aspectos, fases lunares ni tránsitos en tiempo real. Para una carta natal precisa se necesita integrar una fuente de efemérides astronómicas y datos exactos de nacimiento.

## Estructura
- `index.html`: estructura y vistas.
- `css/styles.css`: diseño Mystic.
- `js/data.js`: signos y textos.
- `js/app.js`: navegación, perfil, horóscopo, compatibilidad y calendario.
