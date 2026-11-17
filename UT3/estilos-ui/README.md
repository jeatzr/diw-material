# Guía de estilos de interfaz (UI Styles)

Catálogo de referencia con los estilos visuales más usados en diseño de producto e interfaces hoy en día. Cada uno incluye qué es, sus rasgos característicos, cuándo conviene usarlo y cuándo evitarlo.

La demo interactiva con ejemplos reales de cada estilo está en [`estilos-ui.html`](./estilos-ui.html): ábrelo en el navegador (no necesita servidor, aunque para ver bien el `backdrop-filter` del glassmorphism es mejor usar Live Server u otro servidor local en vez de `file://`).

## Índice

1. [Minimalismo / Clean UI](#1-minimalismo--clean-ui)
2. [Flat Design](#2-flat-design)
3. [Material Design](#3-material-design)
4. [Skeuomorphism](#4-skeuomorphism)
5. [Neumorphism](#5-neumorphism)
6. [Glassmorphism](#6-glassmorphism)
7. [Neobrutalism](#7-neobrutalism)
8. [Claymorphism / Soft UI](#8-claymorphism--soft-ui)
9. [Cyberpunk / Futurista](#9-cyberpunk--futurista)
10. [Bento Grid](#10-bento-grid)
11. [Retro / Y2K](#11-retro--y2k)
12. [Dark Mode moderno (SaaS)](#12-dark-mode-moderno-saas)
13. [Tabla comparativa](#tabla-comparativa)

---

### 1. Minimalismo / Clean UI

Reducir la interfaz a lo esencial: solo lo que el usuario necesita para entender y actuar.

- **Rasgos**: mucho espacio en blanco, paleta de 2-3 colores, tipografía como elemento principal de jerarquía, casi sin decoración ni sombras.
- **Úsalo cuando**: la prioridad es la claridad y la velocidad de lectura (apps de productividad, buscadores, lectura, fintech serio).
- **Evítalo cuando**: necesitas transmitir personalidad fuerte o emoción de marca; puede sentirse frío o genérico si se hace sin criterio tipográfico.
- **Ejemplos reales**: Google Search, Notion, Apple.com.

### 2. Flat Design

Reacción al skeuomorphism: formas planas, sin relieve ni textura, apoyadas en color y tipografía para la jerarquía.

- **Rasgos**: sin sombras ni gradientes complejos, colores sólidos y saturados, iconografía simplificada, bordes rectos o poco redondeados.
- **Úsalo cuando**: quieres una interfaz ligera, rápida de renderizar y con buena legibilidad en pantallas pequeñas.
- **Evítalo cuando**: la falta de profundidad dificulta distinguir qué es clicable (problema real de usabilidad del flat design "puro" de 2013).
- **Ejemplos reales**: Windows 8/Metro, iOS 7+, Trello.

### 3. Material Design

Sistema de diseño de Google que simula "papel digital": capas con elevación, sombras con reglas físicas y movimiento con propósito.

- **Rasgos**: elevación mediante sombra (no bordes), esquinas redondeadas consistentes, ripple effect en interacciones, grid y tipografía normados (Roboto/Google Sans).
- **Úsalo cuando**: necesitas un sistema completo y probado para apps multiplataforma (Android, web) con jerarquía clara por capas.
- **Evítalo cuando**: quieres una identidad muy diferenciada; Material es reconocible y puede hacer que tu producto "parezca una app de Google".
- **Ejemplos reales**: Android, Gmail, Google Drive.

### 4. Skeuomorphism

Los elementos digitales imitan objetos reales (texturas, relieves, sombras realistas) para que la interfaz resulte intuitiva por analogía física.

- **Rasgos**: texturas (cuero, papel, metal), gradientes realistas, sombras marcadas, detalles decorativos que imitan materiales.
- **Úsalo cuando**: el público no está familiarizado con interfaces digitales, o el contexto pide calidez/artesanía (apps de notas manuscritas, instrumentos musicales virtuales).
- **Evítalo cuando**: buscas una interfaz moderna y ligera; hoy se considera un estilo "retro" salvo en usos muy puntuales.
- **Ejemplos reales**: iOS 1-6 (Notas, Calendario), consolas de audio virtuales (DAWs).

### 5. Neumorphism

Fusión de skeuomorphism y flat: elementos que parecen "esculpidos" en el mismo material que el fondo, usando dos sombras (una clara y una oscura).

- **Rasgos**: fondo y elementos del mismo color, doble sombra suave (clara arriba-izquierda, oscura abajo-derecha), bordes muy redondeados.
- **Úsalo cuando**: buscas un efecto elegante y táctil en piezas puntuales (dashboards, reproductores, controles).
- **Evítalo cuando**: necesitas accesibilidad alta: el contraste bajo entre elemento y fondo es su mayor problema conocido, y falla en accesibilidad AA con frecuencia.
- **Ejemplos reales**: pocos productos en producción real por el problema de contraste; sobre todo conceptos de Dribbble.

### 6. Glassmorphism

Efecto de "cristal esmerilado": transparencia + desenfoque (`backdrop-filter: blur`) sobre un fondo con color o imagen detrás.

- **Rasgos**: fondos translúcidos, blur, bordes finos semitransparentes, capas superpuestas que dejan intuir profundidad.
- **Úsalo cuando**: tienes un fondo visual rico (foto, gradiente, video) y quieres que la UI flote sobre él sin taparlo del todo.
- **Evítalo cuando**: el fondo es plano o el contraste de texto es crítico; el blur es costoso en rendimiento en listas largas.
- **Ejemplos reales**: macOS (Big Sur en adelante), Windows 11 (Fluent/Mica), iOS Control Center.

### 7. Neobrutalism

Vuelta consciente a lo "crudo": bordes gruesos, sombras duras sin difuminar, colores saturados y tipografía muy marcada, casi anti-diseño.

- **Rasgos**: bordes negros gruesos, sombra sólida desplazada (sin blur), colores planos vivos, sin border-radius o muy poco, tipografía pesada.
- **Úsalo cuando**: quieres destacar y transmitir personalidad indie/directa (portfolios, productos para creadores, marcas jóvenes).
- **Evítalo cuando**: el contexto pide seriedad corporativa o formalidad (banca, salud, gobierno).
- **Ejemplos reales**: Gumroad, Figma community, la web de Vercel (secciones puntuales).

### 8. Claymorphism / Soft UI

Como el neumorphism pero más amigable: colores vivos en vez de monocromo, sombras más marcadas y esquinas muy redondeadas, efecto "plastilina" 3D.

- **Rasgos**: gradientes suaves, esquinas muy redondeadas (pill shapes), sombra difusa hacia abajo, sensación de volumen sin ser hiperrealista.
- **Úsalo cuando**: el producto es lúdico, educativo o para público general (apps infantiles, salud/bienestar, onboarding).
- **Evítalo cuando**: necesitas una imagen seria o técnica; puede leerse como "infantil".
- **Ejemplos reales**: apps de meditación y hábitos, ilustraciones de Duolingo (estética cercana).

### 9. Cyberpunk / Futurista

Estética inspirada en ciencia ficción: neones, contraste alto entre fondo oscuro y colores saturados, tipografía técnica o glitch.

- **Rasgos**: fondo casi negro, acentos en magenta/cian/violeta con glow, líneas y grids técnicos, tipografía mono o condensada.
- **Úsalo cuando**: gaming, música electrónica, crypto/web3, marcas que buscan impacto visual fuerte.
- **Evítalo cuando**: la legibilidad y la accesibilidad son prioritarias; el glow y contraste extremo cansa la vista en uso prolongado.
- **Ejemplos reales**: Cyberpunk 2077 (marketing), Discord (parcialmente), muchas dApps de crypto.

### 10. Bento Grid

Composición en cuadrícula de bloques de distinto tamaño (como una bandeja bento japonesa), cada uno con una pieza de información autocontenida.

- **Rasgos**: grid modular con celdas de distinto tamaño, cada celda con su propio contenido y a veces su propio fondo, mucho aire entre bloques.
- **Úsalo cuando**: necesitas presentar varias features o datos de un vistazo (landing pages, páginas de producto tipo Apple).
- **Evítalo cuando**: el contenido es lineal o secuencial (un flujo narrativo no encaja bien en bloques independientes).
- **Ejemplos reales**: Apple.com (páginas de producto), muchas landing pages de SaaS desde 2023.

### 11. Retro / Y2K

Recuperación nostálgica de estéticas de finales de los 90 y principios de los 2000: gradientes cromados, degradados brillantes, tipografías burbuja.

- **Rasgos**: gradientes tipo "plástico/metal", brillos y reflejos, colores pastel o metalizados, tipografía redondeada o pixel art.
- **Úsalo cuando**: la marca apela a nostalgia, moda o cultura pop (moda, música, contenido gen Z).
- **Evítalo cuando**: buscas percepción de seriedad o modernidad "limpia".
- **Ejemplos reales**: campañas de moda 2023-2025, estética de MSN Messenger/Winamp recuperada por marcas de streetwear.

### 12. Dark Mode moderno (SaaS)

No es un modo de color aislado sino un estilo propio: fondos casi negros con acentos de un único color vivo, tarjetas con borde sutil en vez de sombra.

- **Rasgos**: fondo `#0a0a0f`-`#111`, un solo color de acento, bordes de 1px en vez de sombras, tipografía sans muy legible, iconografía lineal fina.
- **Úsalo cuando**: developer tools, dashboards técnicos, productos usados muchas horas seguidas (reduce fatiga visual).
- **Evítalo cuando**: el público no técnico puede no esperarlo, o el contenido depende de fotografía/color realista.
- **Ejemplos reales**: Linear, Vercel, GitHub (modo oscuro), Raycast.

---

## Tabla comparativa

| Estilo | Profundidad | Color | Bordes | Dificultad de accesibilidad |
|---|---|---|---|---|
| Minimalismo | Ninguna | Muy reducida | Rectos/suaves | Baja |
| Flat Design | Ninguna | Saturado, sólido | Rectos | Media (poco affordance) |
| Material Design | Capas con sombra | Paleta normada | Redondeados | Baja |
| Skeuomorphism | Alta (realista) | Según material | Variables | Media |
| Neumorphism | Sutil (esculpido) | Monocromo | Muy redondeados | Alta (bajo contraste) |
| Glassmorphism | Capas translúcidas | Depende del fondo | Finos | Media (contraste de texto) |
| Neobrutalism | Sombra dura, sin blur | Muy saturado | Gruesos, angulosos | Baja |
| Claymorphism | Volumen 3D suave | Vivo, pastel | Muy redondeados | Media |
| Cyberpunk | Glow/neón | Alto contraste | Técnicos | Alta (fatiga visual) |
| Bento Grid | Plana por bloque | Variable por bloque | Redondeados | Baja |
| Retro / Y2K | Brillos/reflejos | Metalizado/pastel | Variables | Media |
| Dark Mode SaaS | Bordes, no sombra | Un acento sobre negro | Sutiles | Baja (si el contraste está cuidado) |

## Recursos para seguir explorando

- [uiverse.io](https://uiverse.io) — componentes sueltos por estilo.
- [neumorphism.io](https://neumorphism.io) — generador de sombras neumórficas.
- [Dribbble](https://dribbble.com) y [Mobbin](https://mobbin.com) — inspiración real de producto.
- [Material Design 3](https://m3.material.io) — documentación oficial.
