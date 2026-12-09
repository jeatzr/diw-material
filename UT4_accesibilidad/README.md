# Unidad didáctica 4: Accesibilidad web. Diseñar para todas las personas

## 1. Introducción: ¿qué es la accesibilidad web?

La accesibilidad web consiste en diseñar y desarrollar sitios web y aplicaciones que puedan ser utilizados por todas las personas, independientemente de sus capacidades físicas, sensoriales, cognitivas o técnicas.

Una página web no debería exigir que el usuario:

- Pueda utilizar un ratón.
- Pueda distinguir todos los colores.
- Pueda leer textos pequeños.
- Pueda escuchar sonidos.
- Pueda ver las imágenes.
- Tenga que realizar movimientos o interacciones complejas.

Por ejemplo:

- Una persona ciega puede utilizar un lector de pantalla para escuchar el contenido.
- Una persona con movilidad reducida puede navegar utilizando únicamente el teclado.
- Una persona con baja visión puede necesitar ampliar el contenido.
- Una persona con dificultades cognitivas puede necesitar textos claros y una navegación sencilla.
- Una persona con dificultades auditivas puede necesitar subtítulos en los vídeos.

**Idea fundamental:** una web accesible permite que todas las personas puedan percibir, comprender, navegar e interactuar con su contenido.

## 2. ¿Por qué es importante la accesibilidad?

La accesibilidad tiene tres grandes dimensiones.

### 2.1. Dimensión social

Internet debe ser un espacio inclusivo.

Si una persona no puede reservar un hotel, comprar un billete o realizar una gestión administrativa porque la web no es accesible, se está produciendo una barrera digital.

### 2.2. Dimensión empresarial

Una web accesible:

- Puede llegar a más usuarios.
- Mejora la experiencia de navegación.
- Reduce errores en formularios.
- Mejora la calidad general del producto.
- Facilita el uso desde diferentes dispositivos.
- Reduce riesgos relacionados con el incumplimiento normativo.

La accesibilidad no debe considerarse un gasto añadido, sino una parte de la calidad del producto digital.

### 2.3. Dimensión legal

En Europa existe normativa que exige accesibilidad en determinados productos y servicios digitales.

Algunas referencias importantes son:

- [Directiva (UE) 2019/882](https://www.boe.es/buscar/doc.php?id=DOUE-L-2019-80999), conocida como European Accessibility Act.
- [Ley 11/2023, de 8 de mayo](https://www.boe.es/buscar/act.php?id=BOE-A-2023-11022), que incorpora al ordenamiento español requisitos de accesibilidad para determinados productos y servicios.
- [Real Decreto 1112/2018](https://www.boe.es/diario_boe/txt.php?id=BOE-A-2018-12699), relativo a la accesibilidad de los sitios web y aplicaciones para dispositivos móviles del sector público.
- [WCAG](https://www.wcag.com/resource/what-is-wcag/), pautas internacionales de accesibilidad del W3C.

La European Accessibility Act comenzó a aplicarse el 28 de junio de 2025. No afecta de la misma manera a todas las webs: existen ámbitos de aplicación, excepciones y condiciones específicas.

## 3. WCAG: las pautas de accesibilidad web

Las WCAG (_Web Content Accessibility Guidelines_) son las pautas internacionales que permiten evaluar la accesibilidad de una web.

Están organizadas alrededor de cuatro principios fundamentales.

- **Perceptible**: Todo el contenido de un sitio web debe poder ser percibido por todos los usuarios, independientemente de sus capacidades sensoriales.
- **Operable**: Los usuarios deben navegar y utilizar un sitio web de forma fácil y eficiente, sin encontrarse con obstáculos.
- **Comprensible**: La información presentada debe ser fácil de entender para todos los usuarios, independientemente de su nivel de conocimiento o de su idioma.
- **Robusto**: Un sitio web accesible será duradero y capaz de adaptarse a los cambios tecnológicos, incluidas las tecnologías de asistencia.

![principios WCAG](./img/principios-de-accesibilidad-WCAG.jpg)

Si ampliamos la información y desgranamos las pautas de WCAG en el diseño web:

![pautas WCAG](./img/auditoria-accesibilidad-web.jpg)

### 3.1. Perceptible

La información debe poder percibirse mediante los sentidos disponibles para el usuario.

Ejemplos:

- Las imágenes importantes deben tener textos alternativos.
- Los vídeos deben ofrecer subtítulos cuando contienen información hablada.
- El contraste entre texto y fondo debe ser suficiente.
- La información no debe transmitirse únicamente mediante colores.

Ejemplo incorrecto:

```html
<img src="grafico.png" />
```

Ejemplo correcto:

```html
<img src="grafico.png" alt="Evolución de las ventas durante 2025" />
```

Si la imagen es puramente decorativa:

```html
<img src="decoracion.png" alt="" />
```

### 3.2. Operable

Todos los elementos interactivos deben poder utilizarse mediante diferentes formas de interacción.

Por ejemplo:

- Navegación con teclado.
- Enlaces y botones accesibles.
- Menús que no dependan exclusivamente del ratón.
- Ausencia de trampas de teclado.
- Tiempo suficiente para realizar las acciones.

Una persona debe poder completar una reserva sin utilizar un ratón.

Ejemplo:

```html
<button type="button">Mostrar información</button>
```

Un botón HTML nativo ya permite activación mediante teclado.

### 3.3. Comprensible

La información y el funcionamiento de la interfaz deben resultar fáciles de entender.

Por ejemplo:

- Utilizar textos claros.
- Mantener una navegación coherente.
- Identificar correctamente los campos de formulario.
- Explicar los errores.
- Evitar comportamientos inesperados.

Ejemplo incorrecto:

```html
<input type="email" placeholder="Email" />
```

Ejemplo correcto:

```html
<label for="correo">Correo electrónico</label>
<input type="email" id="correo" name="correo" autocomplete="email" />
```

La etiqueta permite identificar el campo incluso cuando desaparece el texto del placeholder.

### 3.4. Robusto

El contenido debe poder interpretarse correctamente mediante diferentes navegadores y tecnologías de apoyo.

Por ejemplo:

- Utilizar HTML semántico.
- Emplear correctamente los atributos ARIA.
- No crear controles personalizados sin proporcionar su comportamiento accesible.
- Evitar estructuras HTML incorrectas.

Ejemplo:

```html
<header>
  <h1>Mi tienda online</h1>
</header>

<nav aria-label="Navegación principal">
  <a href="/">Inicio</a>
  <a href="/productos">Productos</a>
  <a href="/contacto">Contacto</a>
</nav>

<main>
  <h2>Productos destacados</h2>
  <p>Descubre nuestros productos.</p>
</main>

<footer>
  <p>© 2026 Mi tienda</p>
</footer>
```

## 4. Niveles de conformidad WCAG

| Nivel   | Qué significa                                                                                      | N.º de criterios en WCAG 2.2 | Cuándo se aplica                                                                                                                                                     |
| ------- | -------------------------------------------------------------------------------------------------- | ---------------------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A**   | Mínimo imprescindible. Si no se cumple, hay barreras que **bloquean** el acceso a muchas personas. |                           31 | Siempre. Es la base.                                                                                                                                                 |
| **AA**  | Elimina las barreras más importantes y habituales.                                                 |                           24 | **Objetivo estándar** y nivel exigido por la normativa (EAA, Ley 11/2023 y RD 1112/2018, a través de la UNE-EN 301 549).                                             |
| **AAA** | Máxima accesibilidad.                                                                              |                           31 | Opcional. No se recomienda exigirlo a un sitio completo, porque algunos criterios no se pueden cumplir para todo el contenido. Conviene aplicar los que sea posible. |

Los niveles son **acumulativos**: para cumplir AA hay que cumplir A + AA, y para cumplir AAA hay que cumplir A + AA + AAA. En total, WCAG 2.2 tiene 86 criterios de conformidad (se eliminó el 4.1.1 Procesamiento).

#### Ejemplos de criterios por principio y nivel

| Nivel   | Perceptible                                                                                                                                                                | Operable                                                                                                                                              | Comprensible                                                                                                                | Robusto                           |
| ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **A**   | 1.1.1 Contenido no textual (`alt`)<br>1.3.1 Información y relaciones<br>1.4.1 Uso del color                                                                                | 2.1.1 Teclado<br>2.1.2 Sin trampas de teclado<br>2.4.1 Saltar bloques<br>2.4.2 Título de página<br>2.4.3 Orden del foco<br>2.4.4 Propósito del enlace | 3.1.1 Idioma de la página<br>3.3.1 Identificación de errores<br>3.3.2 Etiquetas o instrucciones<br>3.3.7 Entrada redundante | 4.1.2 Nombre, función, valor      |
| **AA**  | 1.2.5 Audiodescripción<br>1.4.3 Contraste (mínimo) 4,5:1<br>1.4.4 Cambio de tamaño del texto<br>1.4.10 Reflow<br>1.4.11 Contraste no textual<br>1.4.12 Espaciado del texto | 2.4.6 Encabezados y etiquetas<br>2.4.7 Foco visible<br>2.4.11 Foco no oculto<br>2.5.7 Movimientos de arrastre<br>2.5.8 Tamaño del objetivo (24 px)    | 3.1.2 Idioma de las partes<br>3.3.3 Sugerencias ante errores<br>3.3.8 Autenticación accesible                               | 4.1.3 Mensajes de estado          |
| **AAA** | 1.2.6 Lengua de signos<br>1.4.6 Contraste mejorado 7:1<br>1.4.8 Presentación visual                                                                                        | 2.2.3 Sin límite de tiempo<br>2.4.9 Propósito del enlace (solo el enlace)<br>2.4.13 Apariencia del foco<br>2.5.5 Tamaño del objetivo (44 px)          | 3.1.5 Nivel de lectura<br>3.3.9 Autenticación accesible (mejorada)                                                          | (sin criterios nuevos relevantes) |

Cumplir algunos criterios no significa que la web sea accesible. La conformidad se evalúa **página a página** y debe cubrir los **procesos completos** (por ejemplo, de la búsqueda al pago).

### 4.1. Novedades de WCAG 2.2

Criterios nuevos en niveles A y AA que conviene conocer:

| Criterio                               | Nivel | Idea                                                                                                                                                         |
| -------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 2.4.11 Foco no oculto (mínimo)         | AA    | El elemento con foco no debe quedar totalmente tapado por otros elementos (por ejemplo, un banner fijo).                                                     |
| 2.5.7 Movimientos de arrastre          | AA    | Toda acción de arrastrar debe tener una alternativa con un solo puntero (por ejemplo, botones).                                                              |
| 2.5.8 Tamaño del objetivo (mínimo)     | AA    | Los objetivos táctiles o de puntero deben medir al menos 24 × 24 píxeles CSS, salvo excepciones.                                                             |
| 3.2.6 Ayuda coherente                  | A     | Si hay ayuda (contacto, chat), debe aparecer en el mismo lugar relativo en cada página.                                                                      |
| 3.3.7 Entrada redundante               | A     | No se debe pedir de nuevo información ya introducida en el mismo proceso.                                                                                    |
| 3.3.8 Autenticación accesible (mínimo) | AA    | El inicio de sesión no debe exigir una prueba cognitiva (memorizar, transcribir, resolver puzles) sin alternativa. Permitir pegar y gestores de contraseñas. |

---

## 5. Accesibilidad mediante teclado

Una de las pruebas más sencillas consiste en intentar utilizar una web sin ratón.

Las teclas más importantes son:

| Tecla       | Función habitual                            |
| ----------- | ------------------------------------------- |
| Tab         | Avanzar al siguiente elemento interactivo.  |
| Mayús + Tab | Retroceder al elemento anterior.            |
| Enter       | Activar enlaces y botones.                  |
| Espacio     | Activar botones y controles compatibles.    |
| Escape      | Cerrar diálogos o menús cuando corresponda. |
| Flechas     | Moverse por determinados controles.         |

### 5.1. El orden de navegación

El orden de navegación debe ser lógico y coherente con la estructura de la página.

No debemos solucionar un orden incorrecto utilizando indiscriminadamente valores positivos de `tabindex`.

Ejemplo:

```html
<nav aria-label="Navegación principal">
  <ul>
    <li><a href="/">Inicio</a></li>
    <li><a href="/servicios">Servicios</a></li>
    <li><a href="/contacto">Contacto</a></li>
  </ul>
</nav>
```

El orden del HTML determina normalmente el orden de navegación.

### 5.2. Foco visible

El usuario debe poder identificar visualmente qué elemento tiene el foco.

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 3px;
}
```

No debemos eliminar el contorno de foco sin proporcionar una alternativa visible.

### 5.3. Menús accesibles

Los menús de navegación deben poder utilizarse con teclado.

Para una navegación sencilla, es preferible utilizar enlaces HTML nativos:

```html
<nav aria-label="Menú principal">
  <ul>
    <li><a href="/">Inicio</a></li>
    <li><a href="/servicios">Servicios</a></li>
    <li><a href="/contacto">Contacto</a></li>
  </ul>
</nav>
```

Cuando un menú tiene submenús desplegables, debemos utilizar controles que comuniquen su estado.

```html
<button type="button" aria-expanded="false" aria-controls="submenu">
  Servicios
</button>

<ul id="submenu" hidden>
  <li><a href="/diseno">Diseño web</a></li>
  <li><a href="/desarrollo">Desarrollo web</a></li>
</ul>
```

El comportamiento JavaScript debe actualizar `aria-expanded` y mostrar u ocultar el submenú correctamente.

## 6. Accesibilidad para personas ciegas: lectores de pantalla

Una persona ciega puede utilizar un lector de pantalla para recibir información mediante voz o una línea braille.

Algunos lectores de pantalla conocidos son:

| Sistema | Lector de pantalla |
| ------- | ------------------ |
| Windows | NVDA               |
| Windows | JAWS               |
| macOS   | VoiceOver          |
| iOS     | VoiceOver          |
| Android | TalkBack           |

El lector de pantalla interpreta la estructura semántica del documento.

Por eso es fundamental utilizar correctamente:

- Encabezados.
- Enlaces.
- Botones.
- Etiquetas de formularios.
- Regiones de navegación.
- Textos alternativos.
- Estados de los controles.

### 6.1. Encabezados

Los encabezados deben organizar jerárquicamente el contenido.

```html
<h1>Desarrollo web</h1>

<h2>Diseño de interfaces</h2>

<h3>Accesibilidad</h3>

<h2>Programación</h2>
```

Una persona que utiliza un lector de pantalla puede saltar directamente entre encabezados para comprender la estructura de la página.

### 6.2. Imágenes

Las imágenes informativas deben proporcionar una descripción alternativa.

```html
<img
  src="producto.jpg"
  alt="Ordenador portátil de color gris con pantalla de 15 pulgadas"
/>
```

No es necesario describir todos los detalles visuales, sino transmitir la información relevante.

### 6.3. Botones

Los botones deben tener nombres que expliquen su función.

Incorrecto:

```html
<button>
  <img src="lupa.svg" alt="" />
</button>
```

Correcto:

```html
<button type="button" aria-label="Buscar">
  <img src="lupa.svg" alt="" />
</button>
```

### 6.4. Formularios

Cada campo debe tener una etiqueta asociada.

```html
<form>
  <label for="nombre">Nombre</label>
  <input type="text" id="nombre" name="nombre" autocomplete="name" />

  <button type="submit">Enviar</button>
</form>
```

## 7. Formularios y calendarios accesibles

Los formularios son una de las partes donde aparecen más problemas de accesibilidad.

Debemos comprobar que:

- Los campos tienen etiquetas.
- Los campos obligatorios están identificados.
- Los errores se explican mediante texto.
- El usuario puede corregir los errores.
- Los controles funcionan con teclado.
- Los lectores de pantalla pueden identificar los controles y sus estados.

### 7.1. Calendarios

Los calendarios personalizados pueden resultar especialmente problemáticos.

Un calendario accesible debe permitir:

- Abrir el calendario mediante teclado.
- Identificar el mes y el año.
- Moverse entre los días.
- Cambiar de mes.
- Identificar el día seleccionado.
- Cerrar el calendario.
- Comunicar los cambios al lector de pantalla.

Una alternativa sencilla puede ser utilizar el control nativo:

```html
<label for="fecha"> Fecha de recogida </label>

<input type="date" id="fecha" name="fecha" />
```

El comportamiento y la presentación de este control dependen del navegador y del sistema operativo, por lo que también debe probarse.

## 8. Contraste y legibilidad

El contraste permite distinguir el texto de su fondo.

Como referencia general, WCAG 2.2 establece:

- Texto normal: contraste mínimo de 4,5:1.
- Texto grande: contraste mínimo de 3:1.
- Componentes gráficos y elementos visuales necesarios para identificar controles: requisitos específicos de contraste de 3:1 frente a colores adyacentes, cuando corresponda.

Ejemplo:

```css
body {
  background-color: #ffffff;
  color: #222222;
}

button {
  background-color: #003f7d;
  color: #ffffff;
}
```

No debemos utilizar únicamente el color para transmitir información.

Por ejemplo, un formulario no debería indicar un error solamente poniendo el borde del campo en rojo. También debe mostrar un mensaje que explique el problema.

## 9. Diseño responsive y accesibilidad

La accesibilidad también implica que el contenido pueda utilizarse en diferentes tamaños de pantalla y niveles de ampliación.

Debemos comprobar:

- Que no desaparece contenido al ampliar el zoom.
- Que no es necesario desplazarse horizontalmente para leer textos normales, salvo excepciones justificadas.
- Que los botones tienen un tamaño adecuado.
- Que los textos se pueden ampliar.
- Que los elementos no se solapan.
- Que el contenido mantiene un orden comprensible.

Ejemplo:

```css
.container {
  width: min(100% - 2rem, 1200px);
  margin-inline: auto;
}

img {
  max-width: 100%;
  height: auto;
}
```

La accesibilidad y el diseño responsive deben trabajarse conjuntamente.

## 10. Herramientas para evaluar la accesibilidad

Existen herramientas que ayudan a detectar problemas.

| Herramienta             | Utilidad                                                                 |
| ----------------------- | ------------------------------------------------------------------------ |
| Lighthouse              | Auditoría automática desde Chrome.                                       |
| WAVE                    | Detectar errores y advertencias de accesibilidad.                        |
| axe DevTools            | Analizar problemas de accesibilidad.                                     |
| WebAIM Contrast Checker | Comprobar el contraste de colores.                                       |
| NVDA                    | Probar la navegación con lector de pantalla en Windows.                  |
| VoiceOver               | Probar la navegación con lector de pantalla en Mac y dispositivos Apple. |

Enlaces:

- https://wave.webaim.org/
- https://developer.chrome.com/docs/lighthouse/
- https://www.deque.com/axe/devtools/
- https://webaim.org/resources/contrastchecker/
- https://www.nvaccess.org/
- https://support.apple.com/guide/voiceover/welcome/mac

**Importante:** las herramientas automáticas no pueden garantizar por sí solas que una web sea accesible. Es necesario realizar pruebas manuales.

## 11. Cómo realizar una auditoría de accesibilidad

Una auditoría consiste en revisar una web para identificar barreras que dificultan o impiden su utilización.

Podemos seguir este procedimiento:

1. Seleccionar las páginas y funcionalidades que vamos a evaluar.
2. Ejecutar herramientas automáticas.
3. Navegar por la web utilizando únicamente el teclado.
4. Probar la web con un lector de pantalla.
5. Comprobar los contrastes.
6. Revisar formularios, imágenes, menús y encabezados.
7. Relacionar los problemas encontrados con los criterios WCAG.
8. Proponer soluciones.
9. Corregir los problemas.
10. Repetir las pruebas para comprobar las mejoras.

### Ejemplo de informe

| Problema                                     | Criterio WCAG | Prioridad  |
| -------------------------------------------- | ------------- | ---------- |
| Un botón no tiene nombre accesible           | 4.1.2         | Alta       |
| No se puede abrir un menú con teclado        | 2.1.1         | Alta       |
| El texto tiene poco contraste                | 1.4.3         | Media/alta |
| Una imagen informativa carece de alternativa | 1.1.1         | Alta       |
| El orden de foco no es lógico                | 2.4.3         | Media/alta |

La prioridad debe determinarse teniendo en cuenta el impacto real del problema y la funcionalidad afectada.

## 12. Actividad práctica: auditoría de una web real

### Objetivo

Evaluar la accesibilidad de una página web real y proponer mejoras.

### Desarrollo

Seleccionaremos una web que contenga:

- Menú principal.
- Formularios.
- Imágenes.
- Botones.
- Enlaces.
- Alguna funcionalidad interactiva.

Cada alumno deberá realizar las siguientes pruebas:

**Parte 1. Navegación con teclado**

- Desactivar el ratón.
- Recorrer la página utilizando Tab y Mayús + Tab.
- Comprobar el orden de navegación.
- Comprobar si el foco es visible.
- Intentar completar las funcionalidades principales.

**Parte 2. Lector de pantalla**

- Activar VoiceOver en Mac o NVDA en Windows.
- Escuchar los encabezados.
- Revisar los enlaces.
- Identificar los campos de formulario.
- Comprobar los nombres de los botones.
- Intentar completar una operación importante.

**Parte 3. Herramientas automáticas**

- Ejecutar Lighthouse.
- Analizar la página con WAVE.
- Comprobar el contraste de los textos.

**Parte 4. Informe**

El alumno deberá documentar:

- Problema detectado.
- Pasos para reproducirlo.
- Resultado esperado.
- Resultado obtenido.
- Criterio WCAG relacionado.
- Propuesta de solución.
- Captura de pantalla cuando sea útil.

### Entregables

1. Informe de auditoría.
2. Listado de problemas detectados.
3. Propuesta de corrección.
4. Versión corregida de la página.
5. Evidencias de las pruebas realizadas.

## 13. Evaluación de la actividad

| Criterio                                     |    Puntuación |
| -------------------------------------------- | ------------: |
| Identificación de problemas de accesibilidad |      2 puntos |
| Relación correcta con criterios WCAG         |      2 puntos |
| Pruebas con teclado y lector de pantalla     |      2 puntos |
| Calidad de las soluciones propuestas         |      2 puntos |
| Corrección y justificación de las mejoras    |      2 puntos |
| **Total**                                    | **10 puntos** |

## 14. Conclusión

La accesibilidad web no consiste únicamente en utilizar HTML semántico, añadir atributos `alt` o conseguir una buena puntuación en Lighthouse.

Consiste en garantizar que una persona pueda utilizar una web para realizar sus tareas, independientemente de sus capacidades o de la tecnología de apoyo que utilice.

Una web puede ser visualmente atractiva, moderna y responsive, pero seguir siendo inaccesible.

Por tanto, cuando diseñamos una interfaz debemos preguntarnos:

- ¿Puede utilizarla una persona que no ve?
- ¿Puede utilizarla alguien que no usa ratón?
- ¿Puede entenderla una persona con dificultades cognitivas?
- ¿Puede utilizarla alguien que necesita ampliar el contenido?
- ¿Puede completar sus operaciones principales sin encontrar barreras?

**La calidad de una interfaz no se mide solamente por cómo se ve, sino también por quién puede utilizarla.**

## 15. Recursos oficiales y documentación

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- W3C Web Accessibility Initiative: https://www.w3.org/WAI/
- W3C ARIA Authoring Practices Guide: https://www.w3.org/WAI/ARIA/apg/
- European Accessibility Act: https://eur-lex.europa.eu/eli/dir/2019/882/oj
- Ley 11/2023: https://www.boe.es/eli/es/l/2023/05/08/11
- Real Decreto 1112/2018: https://www.boe.es/eli/es/rd/2018/09/07/1112

**Recuerda:** las herramientas automáticas ayudan a encontrar problemas, pero la accesibilidad debe comprobarse también mediante pruebas reales con teclado, lectores de pantalla y usuarios.
