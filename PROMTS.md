# Registro de Uso Responsable de IA


## Configuración y dinámica de trabajo en el cuaderno (`HTML - CSS`)

Trabajo sobre un cuaderno previamente creado (`HTML - CSS`), la IA está configurada como **tutora y entrenadora técnica en desarrollo frontend**, enfocada en **CSS nativo**, **Bootstrap** y **Tailwind CSS**, junto con **HTML5 semántico**, **accesibilidad**, **diseño responsive** y **flujo de trabajo con Git**.

La dinámica de trabajo definida para este cuaderno incluye:
* **Guía paso a paso sin resolver el código de entrada:** Prioriza que analice el diseño, estructure el código por mi cuenta y tome decisiones técnicas defendibles para la sustentación.
* **Preguntas de control teóricas y prácticas:** Cierra cada etapa con preguntas sobre semántica HTML, cascada CSS, Flexbox/Grid, accesibilidad o comportamiento sin JavaScript para verificar la comprensión real.
* **Revisión crítica y depuración:** Audita el HTML y CSS propuestos, señala errores de sintaxis, semántica o accesibilidad y ayuda a aislar problemas visuales o de ramas en Git.
* **Documentación y lenguaje claro:** Apoya la redacción de documentación (`README.md`, `PROMPTS.md`, bitácoras) con un lenguaje cercano, directo y sin tecnicismos innecesarios ni mayúsculas sostenidas cuando se pide un tono más natural.

## Principales prompts

### Prompt 1: Acordeón interactivo para Preguntas Frecuentes sin JavaScript

* **Objetivo:** Construir el despliegue interactivo de las 3 preguntas frecuentes en `#faq` operable con teclado y ratón sin JavaScript.
* **Prompt exacto:**
  "Como realizar un apartado de preguntas frecuntes donde inicialmente las preguntas esten colapsadas y tengan la opcion de abrirse para ver las respuestas, sin usar Javascript, entiendo que es como Details y sumary como el menu mobile, dame el codigo de ejemplo con la esturctura"
* **Técnica aplicada:** Tarea directa + Formato de salida en código HTML/CSS.
* **Resumen de lo que respondió la IA:** Indicó el uso de etiquetas nativas `<details>` y `<summary>` con un `<span aria-hidden="true">+</span>`, ocultando el marcador por defecto del navegador mediante `list-style: none` y `::-webkit-details-marker { display: none }`, y rotando el símbolo `+` con el selector de atributo `.faq-item[open] .faq-icon { transform: rotate(45deg); }`.
* **Qué conservé o cambié y por qué:** Conservé toda la estructura nativa `<details>/<summary>` y el selector `[open]` porque garantiza accesibilidad total con las teclas `Tab` y `Enter` sin JavaScript. Ajusté únicamente los márgenes verticales de `.faq-item` para alinear visualmente las tres preguntas con la columna del boletín.


## Prompt 2: Destacar tarjeta y crear navegación de testimonios sin JavaScript

* **Objetivo:** Resolver el carrusel horizontal de testimonios, resaltar visualmente la primera tarjeta (Amelia Ortiz) y conectar los 3 indicadores circulares (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) sin escribir JavaScript.
* **Prompt exacto:**
  "como realizar una especie de navegacion tipo carrusel entre los 3 testimonios de la pagina destacando la primera tarjeta, con este requisito Sin JavaScript, las flechas "anterior/siguiente" de la referencia se reemplazan por 3 indicadores (enlaces a #testimonial-1, #testimonial-2 y #testimonial-3) con el estilo circular de la referencia". (+ la imagen de referencia del PDF).
* **Técnica aplicada:** Contexto + Restricciones + Tarea específica 
* **Resumen de lo que respondió la IA:** Propuso usar Flexbox horizontal con `overflow-x: auto`, `scroll-snap-type: x mandatory` y `scroll-behavior: smooth` en el contenedor `.testimonials-track`, asignar `id="testimonial-1"` a `#testimonial-3` en cada tarjeta `<article>`, usar el pseudoselector `.testimonial-card:first-child` para pintar la primera tarjeta con fondo `--color-accent` y texto `--color-on-accent`, y enlazar 3 etiquetas `<a>` circulares (`href="#testimonial-1"`, etc.) como indicadores.
* **Qué conservé o cambié y por qué:** Conservé la estructura con `scroll-snap` y el selector `:first-child` porque cumple el diseño de referencia sin JavaScript. Cambié la jerarquía tipográfica dentro de cada tarjeta: reemplacé el `<p>` del nombre del cliente por un `<h3>` de `1.35rem` en negrita y envolví el cargo en `<em>` para que el nombre resaltara más sobre el fondo lima y oscuro.

---

## Prompt 3: Extraer estilos repetitivos y base al inicio del CSS (Cascada y principio DRY)

* **Objetivo:** Identificar y agrupar al principio de `css/styles.css` las reglas globales y patrones visuales repetitivos (tokens `:root`, reset de caja, tipografía, rieles `.container`, etiquetas `.section-tag`, botones `.btn-primary` y estados de accesibilidad) antes de estilizar cada sección individual.
* **Prompt exacto:**
  "ayudame a construir el CSS, sacandome las variables y los estilos de los estados y elementos repetitivos del index"
* **Técnica aplicada:** Tarea directa + Contexto de arquitectura CSS (solicitud de refactorización orientada a cascada, especificidad pareja y reutilización de clases).
* **Resumen de lo que respondió la IA:** Explicó el criterio de orden de la hoja de estilos (variables `:root` → reset `* { box-sizing: border-box; }` y etiquetas base `body`, `img`, `ul`, `a` → utilidades de estructura `.container` y `.visually-hidden` → componentes reutilizables como `.section-tag`, `.btn-primary` y estados `:focus-visible`) para evitar duplicar propiedades en cada sección y facilitar el mantenimiento.
* **Qué conservé o cambié y por qué:** Conservé toda la jerarquía superior de `styles.css` porque permitió reutilizar `.container`, `.section-tag` y `.btn-primary` en Hero, Nosotros, Servicios y Boletín sin repetir código. Ajusté únicamente el padding lateral de `.container` (`1.25rem`) para que se adaptara con comodidad desde pantallas de `320 px`.


---

## Prompt 4: Integrar Tailwind CSS v3 por CDN desactivando `preflight` (Plus A)

* **Objetivo:** Incorporar la sección de precios (`#pricing`) usando Tailwind CSS v3 desde CDN sin que su hoja de reinicio global (*preflight*) alterara los estilos vanilla ya construidos en `css/styles.css`.
* **Prompt exacto:**
  "Como incorporar tailwind en el proyecto siguiendo estas instrucciones" (+ imagen del apartado)
* **Técnica aplicada:** Contexto + Restricciones técnicas continuidad del flujo de trabajo en la rama `feature/plus`, restricción de CDN fijo `3.4.17` y preservación intacta del CSS vanilla previo.
* **Resumen de lo que respondió la IA:** Entregó la etiqueta `<script src="https://cdn.tailwindcss.com/3.4.17"></script>` seguida del bloque de configuración `tailwind.config` con `corePlugins: { preflight: false }`, la extensión de colores (`bg`, `surface`, `accent`, `muted`, `on-accent`), radios (`card: '24px'`, `pill: '999px'`) y tipografía `Inter` en `theme.extend`, además de una cuadrícula de 3 tarjetas con `grid-cols-1 lg:grid-cols-3`.
* **Qué conservé o cambié y por qué:** Conservé intacta la desactivación de `preflight` y los tokens en `theme.extend` porque evitaron cualquier conflicto con mis estilos base. Cambié los tamaños de título en el encabezado de `#pricing` (`text-2xl sm:text-3xl`) y su alineación para ajustarlos a la escala visual de las demás secciones de la landing.

---




## Reflexión: Error detectado en la respuesta de la IA y cómo se corrigió

* **Error detectado:** Durante la generación del CSS para los formularios de suscripción en cápsula (`.pill-form`), la IA entregó inicialmente una estructura en columna (`flex-direction: column`) con el botón debajo del campo de correo, lo cual no correspondía al diseño de referencia (Anexo A), donde el campo de correo y el botón *Suscribirme* van en una misma línea dentro de una sola cápsula redondeada. Adicionalmente, en el bloque de testimonios el tamaño inicial de los nombres era igual al del cargo (`<p>`), restando jerarquía visual.
* **Cómo lo detecté y corregí:** Al comparar la vista previa en el navegador contra las capturas del **Anexo A** del enunciado, noté de inmediato la diferencia de distribución en el formulario del Hero y en las tarjetas de testimonios. Reporté ambas discrepancias con capturas de pantalla, reestructuré el formulario envolviendo `<input>` y `<button>` dentro de un contenedor `.form-group` con `display: flex` y `min-width: 0` (para evitar desbordamientos en `320 px`), y elevé los nombres de los clientes a encabezados `<h3>` de `1.35rem`.