# Práctica 4.1: auditar y corregir una web inaccesible

**Módulo:** Diseño de Interfaces Web (DIW)
**Tema asociado:** Accesibilidad web. Diseñar para todas las personas
**Modalidad:** Por parejas
**Duración orientativa:** 6 horas (3 sesiones de 2 horas)
**Puntuación:** 10 puntos

---

## 1. Situación de partida

La agencia **Viajes Sol** te ha contratado como especialista en accesibilidad. Su web de reservas de excursiones recibe quejas: algunos clientes dicen que no pueden reservar y la empresa quiere saber **qué falla, por qué importa y cómo se arregla**.

Tu trabajo tiene tres partes:

1. **Auditar** la web con teclado, lector de pantalla y herramientas automáticas.
2. **Documentar** los problemas en un informe profesional.
3. **Corregir** el código y **demostrar** con una nueva auditoría que has mejorado la web.

## 2. Objetivos

Al terminar la práctica serás capaz de:

- Probar una web con teclado, lector de pantalla y herramientas automáticas.
- Relacionar cada problema con su criterio WCAG 2.2.
- Redactar incidencias reproducibles y priorizarlas por impacto.
- Corregir problemas de HTML y CSS usando semántica nativa y ARIA solo cuando haga falta.
- Verificar con una segunda auditoría que las correcciones funcionan.

## 3. Materiales y herramientas

| Herramienta                        | Para qué                                 |
| ---------------------------------- | ---------------------------------------- |
| Navegador Chrome o Edge            | Lighthouse y herramientas de desarrollo. |
| Lighthouse (integrado en DevTools) | Auditoría automática.                    |
| Extensión WAVE                     | Errores y alertas sobre la página.       |
| Extensión axe DevTools             | Análisis automático con explicaciones.   |
| WebAIM Contrast Checker            | Cálculo de contraste de colores.         |
| NVDA (Windows) o VoiceOver (macOS) | Lector de pantalla.                      |
| Editor de código (VS Code)         | Corregir el HTML y el CSS.               |

Enlaces:

- https://wave.webaim.org/
- https://www.deque.com/axe/devtools/
- https://webaim.org/resources/contrastchecker/
- https://www.nvaccess.org/
- https://www.w3.org/WAI/WCAG22/quickref/ (referencia de criterios WCAG)

## 4. Normas de trabajo

- Trabaja **primero** con las pruebas manuales (teclado y lector) y **después** con las herramientas automáticas. Así descubrirás qué detectan y qué no.
- **Cada afirmación del informe debe poder comprobarse**: pasos, resultado esperado y resultado obtenido.
- Las capturas deben ser legibles y mostrar el problema, no la pantalla entera.
- Si usas una IA como ayuda, indícalo en el informe y **verifica** todo lo que te diga: debes ser capaz de explicar y reproducir cada incidencia. Una incidencia que no puedes reproducir no puntúa.
- No se permite arreglar la web con _overlays_ o widgets de accesibilidad de terceros. El arreglo debe estar en tu código.
- Conserva el archivo original sin tocar. Trabaja la corrección en una copia.

---

## 5. Preparación (15 minutos)

1. Crea la carpeta de trabajo con esta estructura:

```
apellido_nombre_accesibilidad/
├── original/
│   └── index.html
├── corregido/
│   └── index.html
├── evidencias/
└── informe.md   (o informe.pdf)
```

2. Copia el código del **anexo A** en `original/index.html`. Si el profesor te ha facilitado las imágenes y el vídeo, guárdalos en una carpeta `img/` y otra `video/` junto al archivo. Si no, puedes usar cualquier imagen con esos nombres; lo importante es auditar el código.
3. Ábrelo en el navegador y haz una primera lectura sin herramientas. Anota **tus primeras impresiones** en dos o tres líneas.
4. Duplica la carpeta `original/` a `corregido/` (la usarás en la fase 7).

---

## 6. Fase 1. Primera revisión visual (20 minutos)

Sin herramientas, solo con el navegador:

- [ ] Amplía la página al **200 %** (Ctrl y +). ¿Se pierde contenido o se solapa algo?
- [ ] Amplía al **400 %**. ¿Hay que desplazarse en horizontal para leer?
- [ ] Reduce el ancho de la ventana a unos 320 px. ¿Se puede usar la web?
- [ ] Observa los colores: ¿hay textos que cuesten de leer?
- [ ] ¿Hay información que dependa solo del color?
- [ ] ¿Hay algo que se mueva o suene solo?

Anota en el informe lo que encuentres. **No necesitas todavía el criterio WCAG**; lo completarás en la fase 6.

---

## 7. Fase 2. Navegación con teclado (45 minutos)

**Desconecta o deja de usar el ratón.** Usa solo Tab, Mayús + Tab, Enter, Espacio, Esc y las flechas.

### 7.1. Tareas

| N.º | Tarea                                                | ¿Lo consigues? (Sí / No / Con dificultad) | Observaciones |
| --- | ---------------------------------------------------- | ----------------------------------------- | ------------- |
| T1  | Llegar al enlace "Contacto" del menú y activarlo.    |                                           |               |
| T2  | Usar el buscador (icono de lupa).                    |                                           |               |
| T3  | Abrir el detalle de la excursión "Ruta del Quijote". |                                           |               |
| T4  | Rellenar el formulario de reserva completo.          |                                           |               |
| T5  | Enviar la reserva.                                   |                                           |               |
| T6  | Aceptar o cerrar el aviso de cookies.                |                                           |               |
| T7  | Llegar al enlace del pie de página.                  |                                           |               |

### 7.2. Comprobaciones

- [ ] ¿Se ve siempre **qué elemento tiene el foco**?
- [ ] ¿El **orden** del foco es lógico?
- [ ] ¿Hay elementos interactivos a los que **no se puede llegar**?
- [ ] ¿Hay elementos que parecen botones pero **no responden** a Enter o Espacio?
- [ ] ¿Existe un modo de **saltar** el menú para ir al contenido?
- [ ] ¿Hay algún elemento que **tape** el foco?
- [ ] ¿Hay alguna **trampa de teclado**?

**Evidencia:** haz al menos 3 capturas o una grabación corta que muestren los problemas.

---

## 8. Fase 3. Lector de pantalla (60 minutos)

Usa **NVDA** (Windows) o **VoiceOver** (macOS con Safari). Si puedes, trabaja con los ojos cerrados o la pantalla apagada al menos durante una de las tareas.

### 8.1. Atajos de apoyo

| Acción                        | NVDA      | VoiceOver        |
| ----------------------------- | --------- | ---------------- |
| Siguiente encabezado          | H         | VO + Cmd + H     |
| Siguiente enlace              | K         | VO + Cmd + L     |
| Siguiente campo de formulario | F         | VO + Cmd + J     |
| Lista de elementos            | NVDA + F7 | VO + U (rotor)   |
| Siguiente región              | D         | Rotor → Regiones |

(VO = Control + Opción. La tecla NVDA es Insertar o Bloq Mayús.)

### 8.2. Tareas

| N.º | Tarea                                                                   | Qué escuchas | ¿Se entiende? |
| --- | ----------------------------------------------------------------------- | ------------ | ------------- |
| L1  | Escuchar el título y el idioma al cargar la página.                     |              |               |
| L2  | Abrir la **lista de encabezados**. ¿Refleja la estructura de la página? |              |               |
| L3  | Abrir la **lista de regiones o landmarks**.                             |              |               |
| L4  | Abrir la **lista de enlaces**. ¿Se entiende cada uno por sí solo?       |              |               |
| L5  | Recorrer las tarjetas de excursiones. ¿Se entienden las imágenes?       |              |               |
| L6  | Recorrer la tabla de disponibilidad. ¿Se sabe qué plazas hay?           |              |               |
| L7  | Recorrer el formulario: ¿se anuncia la etiqueta de cada campo?          |              |               |
| L8  | Provocar un **error** en el formulario (envíalo vacío). ¿Te enteras?    |              |               |
| L9  | Enviar la reserva correctamente. ¿Se anuncia el resultado?              |              |               |

### 8.3. Pregunta clave

> Con tu lector de pantalla y sin mirar, ¿has podido **reservar una excursión**? Explica qué te lo ha impedido o dificultado.

**Evidencia:** anota textualmente lo que dice el lector en cada problema (por ejemplo: "botón" sin nombre) y haz capturas del **visor de voz** de NVDA (Herramientas → Visor de voz) o de la **barra de VoiceOver** si es posible.

---

## 9. Fase 4. Herramientas automáticas (30 minutos)

1. Ejecuta **Lighthouse** (DevTools → Lighthouse → solo la categoría _Accessibility_). Anota la **puntuación** y los fallos que indica.
2. Analiza la página con **WAVE**. Anota el número de errores, errores de contraste y alertas.
3. Analiza la página con **axe DevTools**. Anota el número de problemas por gravedad.

### 9.1. Resultados

| Herramienta  | Puntuación o n.º de problemas | Problemas más relevantes |
| ------------ | ----------------------------- | ------------------------ |
| Lighthouse   |                               |                          |
| WAVE         |                               |                          |
| axe DevTools |                               |                          |

### 9.2. Contraste entre lo manual y lo automático

Responde en el informe, en 8-10 líneas:

- ¿Qué problemas encontraste **solo** con pruebas manuales?
- ¿Qué problemas detectó **solo** una herramienta?
- ¿Alguna herramienta señaló algo que en realidad no era un problema (falso positivo)?
- ¿Tiene sentido que Lighthouse dé una buena nota y la web siga teniendo problemas serios? ¿Por qué?

---

## 10. Fase 5. Contraste de color (20 minutos)

Elige **5 pares de colores** del CSS de la web (texto sobre fondo, texto de enlaces, placeholder, botón, bordes de campos) y calcula su contraste con el WebAIM Contrast Checker.

| Elemento | Color del texto o borde | Color del fondo | Contraste | Mínimo exigido | ¿Cumple? |
| -------- | ----------------------- | --------------- | --------- | -------------- | -------- |
|          |                         |                 |           |                |          |

Para los que no cumplan, propón un color de sustitución **que mantenga el aire del diseño** y calcula su nuevo contraste.

---

## 11. Fase 6. Informe de auditoría (60 minutos)

### 11.1. Requisitos mínimos

- **Mínimo 12 incidencias** bien documentadas, de las cuales:
  - al menos **una de cada principio** (Perceptible, Operable, Comprensible y Robusto);
  - al menos **3 detectadas solo con pruebas manuales**;
  - al menos **2 relacionadas con formularios**.
- Cada incidencia debe llevar un **criterio WCAG 2.2** concreto (número y nombre), por ejemplo: _1.4.3 Contraste (mínimo)_. Puedes buscarlo en la referencia rápida del W3C.
- Cada incidencia debe tener una **gravedad** (crítica, alta, media o baja) con una **justificación de una frase** basada en el impacto sobre el usuario.

### 11.2. Plantilla de ficha de incidencia

Copia esta ficha para cada incidencia:

```markdown
### INC-01. Título breve del problema

| Campo                     | Contenido                                                                |
| ------------------------- | ------------------------------------------------------------------------ |
| Ubicación                 | Dónde está (sección, elemento, línea de código)                          |
| Principio y criterio WCAG | Ej.: Robusto, 4.1.2 Nombre, función, valor (A)                           |
| Detectado con             | Teclado / Lector de pantalla / Lighthouse / WAVE / axe / Revisión visual |
| Pasos para reproducirlo   | 1. ... 2. ... 3. ...                                                     |
| Resultado esperado        |                                                                          |
| Resultado obtenido        |                                                                          |
| A quién afecta            | Ej.: Personas ciegas, usuarios de teclado...                             |
| Gravedad y justificación  | Alta: impide completar la reserva                                        |
| Propuesta de solución     | Descripción y fragmento de código                                        |
| Evidencia                 | evidencias/inc-01.png                                                    |
```

### 11.3. Tabla resumen

Al principio del informe incluye una tabla resumen:

| ID     | Problema | Criterio WCAG | Gravedad | Detectado con | Estado final                       |
| ------ | -------- | ------------- | -------- | ------------- | ---------------------------------- |
| INC-01 |          |               |          |               | Corregido / Parcial / No corregido |

### 11.4. Estructura del informe

1. Datos y alcance (qué se ha auditado, con qué navegador y qué lector de pantalla, y qué estándar: WCAG 2.2 AA).
2. Resumen ejecutivo (5-8 líneas, entendible por el director de la agencia).
3. Metodología y herramientas utilizadas.
4. Tabla resumen de incidencias.
5. Fichas de incidencias.
6. Resultados de las herramientas automáticas y comparación con las pruebas manuales (fase 4).
7. Tabla de contraste (fase 5).
8. Correcciones realizadas y reauditoría (fases 7 y 8).
9. Conclusiones y reflexión final.

### 11.5. Pistas si te atascas

No te damos la lista de errores, pero revisa estos ámbitos y pregúntate qué falla en cada uno:

- Cabecera del documento (idioma, título, zoom).
- Estructura (regiones, encabezados, enlace de salto).
- Imágenes (todas, también las que son enlaces o iconos).
- Enlaces y botones (¿son realmente enlaces y botones?).
- Menú de navegación.
- Foco y orden de tabulación.
- Tabla.
- Formulario (etiquetas, campos obligatorios, tipo de campos, errores, mensajes de resultado).
- Color y contraste.
- Vídeo y movimiento.
- Aviso de cookies.
- Tamaño de los elementos pulsables.
- Enlaces que abren ventanas nuevas.

---

## 12. Fase 7. Corrección del código (75 minutos)

Trabaja en `corregido/index.html`.

### 12.1. Reglas

1. **HTML nativo primero.** Usa `<button>`, `<a>`, `<label>`, `<nav>`, `<main>`, etc. Usa ARIA solo cuando no exista alternativa nativa.
2. **No cambies el diseño de forma radical.** La web debe seguir pareciéndose a la original; no se trata de rehacerla.
3. **Cada cambio debe estar vinculado a una incidencia** (por ejemplo, con un comentario `<!-- INC-04 -->`).
4. **No elimines contenido** para evitar un problema.
5. Prueba cada corrección en cuanto la hagas.

### 12.2. Requisitos mínimos de la versión corregida

Tu versión corregida debe cumplir **todo** lo siguiente:

- [ ] El documento tiene idioma y un título descriptivo.
- [ ] La página tiene regiones (`header`, `nav`, `main`, `footer`) y un enlace para saltar al contenido.
- [ ] Hay un único `<h1>` y la jerarquía de encabezados es correcta.
- [ ] Todas las imágenes tienen la alternativa adecuada a su función.
- [ ] Todos los enlaces y botones son elementos nativos con nombre accesible claro.
- [ ] El menú funciona con teclado.
- [ ] El foco es visible y su orden es el natural.
- [ ] La tabla tiene `caption` y cabeceras correctamente marcadas.
- [ ] La información de la tabla no depende solo del color.
- [ ] Todos los campos del formulario tienen `label`, `type` adecuado y `autocomplete` donde corresponda.
- [ ] Los campos obligatorios están identificados con texto.
- [ ] Los errores se explican con texto, están asociados a su campo y se anuncian.
- [ ] El mensaje de éxito se anuncia al lector de pantalla.
- [ ] Todos los textos cumplen el contraste mínimo de WCAG AA.
- [ ] El vídeo no se reproduce solo, o puede detenerse, y tiene alternativa.
- [ ] El aviso de cookies no tapa el contenido enfocado.
- [ ] Los controles táctiles tienen al menos 24 × 24 px.
- [ ] Se puede ampliar la página y funciona con 400 % de zoom.

### 12.3. Resultado

Entrega el archivo `corregido/index.html` y, en el informe, para **cada incidencia**, indica el fragmento de código **antes y después**.

---

## 13. Fase 8. Reauditoría y comparación (30 minutos)

Repite en la versión corregida las pruebas de las fases 2, 3 y 4 y completa:

| Prueba                                           | Antes | Después |
| ------------------------------------------------ | ----- | ------- |
| Lighthouse (puntuación de accesibilidad)         |       |         |
| WAVE (n.º de errores)                            |       |         |
| axe (n.º de problemas)                           |       |         |
| Tareas con teclado completadas (de 7)            |       |         |
| Tareas con lector de pantalla completadas (de 9) |       |         |
| Incidencias corregidas (de las documentadas)     |       |         |

Después, responde:

1. ¿Queda algún problema sin corregir? ¿Por qué?
2. ¿Has introducido algún problema nuevo al corregir?
3. ¿Qué corrección ha tenido más impacto real para un usuario? ¿Y cuál menos, aunque mejorase la nota de una herramienta?

---

## 14. Ampliación opcional (hasta +1 punto, sin superar 10)

Elige una **web pública real** (una tienda, una web de transporte, un servicio público...) y realiza una auditoría breve de **una sola tarea** (por ejemplo, "buscar un producto" o "consultar un horario").

- Documenta **3 incidencias** reales con el mismo formato que en la fase 6.
- Describe la tarea y cuántos pasos has podido completar.
- Indica si la web publica una **declaración de accesibilidad** y qué dice.

Condiciones: haz solo pruebas de **lectura y navegación**, no envíes formularios con datos reales, no intentes acceder a zonas privadas y no publiques los resultados.

---

## 15. Entregables

Sube un único archivo comprimido `apellido_nombre_accesibilidad.zip` con:

1. `informe.md` o `informe.pdf`, con la estructura del apartado 11.4.
2. `original/index.html` sin modificar.
3. `corregido/index.html`.
4. `evidencias/` con las capturas o grabaciones, numeradas según las incidencias.

## 16. Evaluación

| Criterio                                     | Qué se valora                                                                                                              |   Puntos |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------: |
| **Detección de problemas**                   | Cantidad y variedad de incidencias reales (no solo las que señalan las herramientas) y cobertura de los cuatro principios. |        2 |
| **Relación con WCAG**                        | El criterio asociado es correcto y está bien nombrado.                                                                     |      1,5 |
| **Pruebas con teclado y lector de pantalla** | Las tareas están realizadas y documentadas con observaciones reales.                                                       |      1,5 |
| **Calidad del informe**                      | Fichas reproducibles, priorización razonada, evidencias claras, redacción profesional.                                     |      1,5 |
| **Corrección del código**                    | Las soluciones son correctas, nativas cuando es posible y cumplen los requisitos del apartado 12.2.                        |        2 |
| **Reauditoría y reflexión**                  | Comparación antes y después honesta, análisis crítico de las herramientas.                                                 |      1,5 |
| **Total**                                    |                                                                                                                            |   **10** |
| Ampliación opcional                          | Auditoría de una web real (apartado 14).                                                                                   | hasta +1 |

### Aspectos que restan puntos

- Incidencias que no se pueden reproducir o criterios WCAG inventados o incorrectos.
- Capturas ausentes o ilegibles.
- Copiar texto de una IA sin verificar.
- Soluciones que "tapan" el problema para la herramienta pero no lo resuelven (por ejemplo, añadir `alt="imagen"` para quitar un aviso).
- Uso excesivo de ARIA donde bastaba HTML nativo.
- Entrega fuera de plazo o con una estructura distinta de la pedida.

---

## 17. Reflexión final

Responde brevemente en el informe (3-4 líneas cada una):

1. ¿Qué barrera te ha sorprendido más al navegar solo con teclado o con lector de pantalla?
2. ¿Qué cambiarías en tu forma de diseñar y programar interfaces a partir de ahora?
3. Si el director de la agencia te dijera que "arreglar la accesibilidad es caro", ¿qué le responderías?

---

## Anexo A. Código de partida: `original/index.html`

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1, user-scalable=no"
    />
    <title>Document</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        margin: 0;
        color: #999999;
        background: #ffffff;
        font-size: 14px;
      }
      *:focus {
        outline: none;
      }
      a {
        color: #7aa7e0;
        text-decoration: none;
      }
      .top {
        background: #f4a261;
        padding: 10px 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      .logo {
        font-size: 24px;
        font-weight: bold;
        color: #ffffff;
      }
      .menu span {
        margin-right: 20px;
        cursor: pointer;
        color: #ffffff;
      }
      .icono {
        width: 16px;
        height: 16px;
        cursor: pointer;
        margin-left: 6px;
      }
      .hero {
        padding: 20px;
        background: #f2f2f2;
      }
      .hero img {
        width: 100%;
        max-width: 900px;
        display: block;
      }
      .contenido {
        padding: 20px;
        max-width: 900px;
      }
      .tarjetas {
        display: flex;
        gap: 12px;
        flex-wrap: wrap;
      }
      .tarjeta {
        width: 250px;
        border: 1px solid #dddddd;
        padding: 10px;
      }
      .tarjeta img {
        width: 100%;
      }
      table {
        border-collapse: collapse;
        margin: 10px 0 24px;
      }
      td {
        border: 1px solid #dddddd;
        padding: 6px 12px;
      }
      .verde {
        color: #00aa00;
      }
      .rojo {
        color: #ee0000;
      }
      form input,
      form select {
        display: block;
        margin: 8px 0;
        padding: 8px;
        width: 260px;
        border: 1px solid #cccccc;
      }
      input::placeholder {
        color: #bbbbbb;
      }
      .boton {
        display: inline-block;
        background: #f4a261;
        color: #ffffff;
        padding: 8px 14px;
        cursor: pointer;
        margin-top: 8px;
      }
      #msg {
        margin-top: 12px;
        color: #00aa00;
      }
      .pie {
        background: #333333;
        color: #888888;
        padding: 20px;
        margin-top: 30px;
        height: 40px;
      }
      .cookies {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        height: 90px;
        background: #222222;
        color: #cccccc;
        padding: 16px 20px;
      }
    </style>
  </head>
  <body>
    <div class="top">
      <div class="logo">Viajes Sol</div>
      <div class="menu">
        <span onclick="location.href='index.html'">Inicio</span>
        <span onclick="location.href='excursiones.html'">Excursiones</span>
        <span onclick="location.href='contacto.html'">Contacto</span>
      </div>
      <div class="buscar">
        <img class="icono" src="img/lupa.svg" onclick="buscar()" />
      </div>
    </div>

    <div class="hero">
      <img src="img/banner-oferta.jpg" />
      <h4>Descubre España con nosotros</h4>
      <p>Excursiones para todos los gustos, desde un día hasta una semana.</p>
      <video autoplay muted loop width="400">
        <source src="video/promo.mp4" type="video/mp4" />
      </video>
    </div>

    <div class="contenido">
      <h3>Nuestras excursiones</h3>
      <div class="tarjetas">
        <div class="tarjeta">
          <img src="img/toledo.jpg" alt="imagen1.jpg" />
          <h5>Toledo monumental</h5>
          <p>Recorrido por la ciudad de las tres culturas. 4 horas.</p>
          <a href="toledo.html">Haz clic aquí</a>
        </div>
        <div class="tarjeta">
          <img src="img/quijote.jpg" />
          <h5>Ruta del Quijote</h5>
          <p>Molinos, castillos y pueblos manchegos. 8 horas.</p>
          <a href="quijote.html">Leer más</a>
        </div>
        <div class="tarjeta">
          <img src="img/cuenca.jpg" alt="foto" />
          <h5>Cuenca y sus hoces</h5>
          <p>Casas colgadas y paisajes de la Serranía. 6 horas.</p>
          <a href="cuenca.html">Leer más</a>
        </div>
      </div>

      <h3>Disponibilidad</h3>
      <p>Verde: hay plazas. Rojo: completo.</p>
      <table>
        <tr>
          <td>Excursión</td>
          <td>Fecha</td>
          <td>Estado</td>
        </tr>
        <tr>
          <td>Toledo monumental</td>
          <td>12/12</td>
          <td class="verde">●</td>
        </tr>
        <tr>
          <td>Ruta del Quijote</td>
          <td>19/12</td>
          <td class="rojo">●</td>
        </tr>
        <tr>
          <td>Cuenca y sus hoces</td>
          <td>20/12</td>
          <td class="verde">●</td>
        </tr>
      </table>

      <h3>Reserva tu plaza</h3>
      <form onsubmit="return false">
        <input type="text" placeholder="Nombre *" />
        <input type="text" placeholder="Email *" />
        <input type="text" placeholder="Fecha (dd/mm/aaaa)" />
        <select>
          <option>Excursión</option>
          <option>Toledo monumental</option>
          <option>Ruta del Quijote</option>
          <option>Cuenca y sus hoces</option>
        </select>
        <span style="color:red">* campos obligatorios</span><br />
        <div class="boton" tabindex="5" onclick="reservar()">Reservar</div>
        <div id="msg"></div>
      </form>
    </div>

    <div class="pie">
      © 2026 Viajes Sol
      <a href="https://example.org/aviso-legal" target="_blank">Aviso legal</a>
      <a href="#"><img class="icono" src="img/instagram.svg" /></a>
      <a href="#"><img class="icono" src="img/facebook.svg" /></a>
    </div>

    <div class="cookies">
      Usamos cookies para mejorar tu experiencia.
      <span class="boton" onclick="this.parentNode.style.display='none'"
        >Aceptar</span
      >
    </div>

    <script>
      function buscar() {
        alert("Buscando...");
      }
      function reservar() {
        var nombre = document.querySelector("input[type=text]");
        if (nombre.value == "") {
          nombre.style.border = "2px solid red";
        } else {
          document.getElementById("msg").innerHTML = "Reserva enviada";
        }
      }
    </script>
  </body>
</html>
```

---

## Anexo B. Calendario orientativo

| Sesión          | Fases                       | Producto                                  |
| --------------- | --------------------------- | ----------------------------------------- |
| 1               | Preparación, fases 1, 2 y 3 | Pruebas manuales hechas y anotadas.       |
| 2               | Fases 4, 5 y 6              | Informe de auditoría con las incidencias. |
| 3               | Fases 7 y 8                 | Versión corregida y reauditoría.          |
| Casa (opcional) | Ampliación                  | Auditoría de una web real.                |

## Anexo C. Referencias útiles

- Referencia rápida de WCAG 2.2: https://www.w3.org/WAI/WCAG22/quickref/
- Comprender cada criterio: https://www.w3.org/WAI/WCAG22/Understanding/
- Patrones de componentes accesibles (ARIA APG): https://www.w3.org/WAI/ARIA/apg/
- Revisión de accesibilidad paso a paso (WebAIM): https://webaim.org/
