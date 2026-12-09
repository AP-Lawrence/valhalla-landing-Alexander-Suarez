# Registro de Uso de IA — Valhalla Landing Page

Este documento registra el uso puntual de inteligencia artificial como asistente durante el desarrollo de la landing page de **Valhalla**, detallando los prompts utilizados, las técnicas de *prompting* aplicadas, los ajustes realizados sobre las respuestas y una reflexión crítica.

---

## Prompt 1: Adaptación del carrusel de testimonios para PC (flechas sin JavaScript)

* **Objetivo:** Agregar la navegación con flechas circulares en escritorio para la sección de testimonios (`#testimonials`), manteniendo los indicadores numéricos (`1, 2, 3`) que ya funcionaban en celular, sin escribir JavaScript.
* **Prompt exacto:**
  > "Me falta organizar el carrusel de testimonios para que en PC salgan las flechas circulares a la derecha del título y en celular se mantengan los botones 1, 2 y 3 que ya tengo. Todo debe funcionar solo con HTML y CSS (sin JavaScript), y en PC la flecha solo debe marcarse en color acento cuando se presiona, luego volver a su color normal. Aquí está mi código actual de la sección: [código de `#testimonials`]."
* **Técnica aplicada:** Contexto (se entrega el código existente de la sección), tarea específica y restricciones claras (cero JavaScript, comportamiento visual diferenciado entre móvil y escritorio).
* **Resumen de la respuesta de la IA:** Propuso ocultar los indicadores numéricos en escritorio (`lg:hidden`), agregar un contenedor `hidden lg:flex` junto al encabezado con dos enlaces ancla (`#testimonial-1` y `#testimonial-3`) estilizados como flechas circulares, ajustar el ancho de las tarjetas en PC (`lg:w-[44%]`) para permitir el desplazamiento horizontal con `scroll-snap`, y usar `active:bg-accent active:text-on-accent` para que el color verde se muestre únicamente al presionar.
* **Qué conservé o cambié y por qué:** Conservé la lógica de enlaces ancla con `overflow-x-auto` y `snap-x` porque resuelve el carrusel sin JavaScript. También corregí un cierre de `</div>` que faltaba en mi código original y los `id` repetidos (`testimonial-1` en las tres tarjetas) que la IA me ayudó a detectar para evitar errores en el validador W3C.

---

## Prompt 2: Documentación completa del `README.md`

* **Objetivo:** Redactar el archivo `README.md` final del repositorio siguiendo todos los entregables exigidos en la prueba técnica, a partir de mi código completo y mis decisiones técnicas.
* **Prompt exacto:**
  > "Actúa como un desarrollador frontend senior redactando documentación técnica clara y concisa. Con base en mi `index.html`, mi `css/style.css` y los entregables de la prueba técnica de Valhalla, genera el archivo `README.md` en formato Markdown. Incluye: título, datos del autor, espacios para capturas (375 px, 1440 px y W3C), sección de decisiones técnicas (incluyendo el uso de `<details>` y `<summary>` para el menú móvil sin JS, el uso de Grid en 'Nosotros' con Flexbox interno, y el carrusel sin JS), los Plus realizados (Tailwind v3 por CDN y `PROMPTS.md`), declaración de uso de IA y retos resueltos. No inventes funcionalidades que no estén en mi código."
* **Técnica aplicada:** Rol (*desarrollador frontend senior*), contexto (archivos completos del proyecto y reglas de la prueba), tarea detallada, formato de salida (Markdown listo para `README.md`) y restricción negativa (no inventar funcionalidades).
* **Resumen de la respuesta de la IA:** Generó el documento `README.md` estructurado con todas las secciones obligatorias, redactando las decisiones técnicas y los retos encontrados a partir del código entregado. Además, señaló 5 errores menores en el `index.html` antes de validar en W3C (una etiqueta `</html>` duplicada, un `id` repetido y enlaces con errores de tipeo).
* **Qué conservé o cambié y por qué:** Conservé la estructura general y las explicaciones técnicas porque reflejan exactamente lo implementado. Reemplacé los marcadores de posición por mis datos reales (Hamilton Alexander Suárez Perez, Clan Ritchie, Cohorte 8+) y los enlaces definitivos de mi repositorio y GitHub Pages.

---

## Reflexión crítica

* **¿En qué momento la IA dio algo incorrecto y cómo lo detecté?**
  En una iteración previa al ajustar el menú móvil y el formulario, la IA sugirió dejar una de las flechas del carrusel en PC con fondo verde fijo (`bg-accent`), cuando el comportamiento esperado era que ambas iniciaran oscuras y solo se resaltaran al interactuar. Lo detecté probando directamente en el navegador en vista móvil y escritorio, inspeccionando el comportamiento real y pidiendo ajustes puntuales hasta cumplir con la referencia visual.