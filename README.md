# Valhalla — Auditoría y Seguridad de Software

Sitio web de una sola página (`index.html`) para **Valhalla**, startup de Medellín enfocada en auditar la calidad y la seguridad del software de pymes latinoamericanas. Construido con HTML5 semántico, CSS propio (*mobile-first* con variables, Flexbox y Grid) y **Tailwind CSS v3** por CDN (con `preflight` desactivado) para la sección de precios.

## Autor y datos de entrega

* **Nombre completo:** Catherine Isabel Usme Gómez
* **Clan:** Nakamoto
* **Cohorte:** 8+
* **Repositorio público en GitHub:** https://github.com/CatherineUsme/valhalla-landing-isabel-usme.git
* **Sitio publicado en GitHub Pages:** https://[tu-usuario].github.io/valhalla-landing-[nombre]-[apellido]/

---

## Capturas y validación W3C

*(Reemplaza o agrega aquí las rutas de tus imágenes en el repositorio una vez subas las capturas).*

* **Vista móvil (375 px):** `img
* **Vista escritorio (1440 px):** `
* **Validador W3C:** `[Agrega aquí la captura del resultado sin errores del validador W3C]`

---

## Decisiones técnicas

1. **Etiquetas semánticas frente a `<div>` y acordeón sin JavaScript:**
   Estructuré el documento con `<header>`, `<main>`, `<section>`, `<article>`, `<blockquote>` y `<footer>` según el significado de cada bloque, y resolví las preguntas frecuentes con `<details>` y `<summary>` para que abran y cierren con teclado o clic sin escribir JavaScript[cite: 2, 3, 7].

2. **CSS Grid vs. Flexbox y enfoque *mobile-first*:**
   Definí las variables del sistema de diseño en `:root` y arranqué los estilos desde pantallas pequeñas (320 px) hacia pantallas grandes (1440 px+). Usé **CSS Grid** para los layouts de columnas que cambian según el tamaño de pantalla (como *Nosotros*, *Servicios* y *FAQ*) y **Flexbox** para alineaciones en una sola dimensión (encabezado, cápsulas de formulario con correo y botón, y fila de testimonios).

3. **Menú móvil y carrusel de testimonios sin JavaScript:**
   El menú móvil se abre y cierra mediante un `<input type="checkbox">` asociado a su `<label>` (o `<details>`), y el carrusel de testimonios usa desplazamiento horizontal con `scroll-snap-type` conectado a los tres enlaces indicadores (`#testimonial-1`, `#testimonial-2` y `#testimonial-3`) sin depender de scripts[cite: 2, 3, 5].

---

## Plus realizados

* **Plus A (Tailwind CSS v3 desde CDN — Sección `#pricing`):** Agregué el enlace *Precios* en la navegación y la sección `#pricing` con los planes *Básico* (40 USD), *Pro* (70 USD, destacado) y *Empresa* (110 USD), cada uno con tres beneficios y botón hacia `#faq`. Cargué la versión `3.4.17` desde CDN y configuré `corePlugins: { preflight: false }` junto con los colores, radios y tipografía `Inter` en `tailwind.config` para no alterar el CSS vanilla del resto de la página[cite: 6].
* **Plus B (Uso documentado de IA — `PROMPTS.md`):** Documenté en `PROMPTS.md` las consultas clave realizadas durante la prueba, la técnica aplicada, los cambios o ajustes hechos sobre las respuestas y una reflexión sobre los errores detectados y corregidos[cite: 7].

---

## Declaración de uso de IA

* **¿Utilicé IA?** Sí, como apoyo puntual para resolver dudas de maquetación CSS sin JavaScript, configuración de Tailwind CSS v3, revisión de código y organización de documentación.
* **Dónde está documentado:** El detalle completo de los prompts, ajustes y reflexiones se encuentra en el archivo [`PROMPTS.md`](./PROMPTS.md)[cite: 7].

---

## Retos encontrados y cómo los resolví

* **Formulario en una misma línea en pantallas pequeñas:** En el diseño de referencia el campo de correo y el botón *Suscribirme* van dentro de una misma cápsula horizontal. Agrupé ambos controles en un contenedor flexible (`.form-group`) con `min-width: 0` en el `<input>` para que en anchos pequeños (como 320 px) no se desborde el botón, y apliqué `:user-invalid` para marcar en rojo (`#FF6B6B`) cuando el correo no es válido[cite: 3].
* **Aislamiento de estilos al sumar Tailwind en `#pricing`:** Para que la sección de precios no modificara las reglas propias de `css/styles.css`, desactivé `preflight` en `tailwind.config` y ajusté las clases de alineación (`text-left`) en el encabezado de la sección para que coincidiera con el margen izquierdo del resto de la página[cite: 6].

---

## Estructura del repositorio

```text
valhalla-landing-<nombre>-<apellido>/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── img/
│   └── icons/
├── README.md
└── PROMPTS.md
```