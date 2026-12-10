# Valhalla — Landing Page

Landing page corporativa para **Valhalla**, una startup de Medellín especializada en auditoría de calidad y seguridad de software para pymes latinoamericanas. Construida con enfoque *mobile-first*, HTML5 semántico, diseño responsive y **cero JavaScript propio**.

- **Autor:** Hamilton Alexander Suárez Perez
- **Clan:** Ritchie
- **Cohorte:** 8+
- **Repositorio en GitHub:** [https://github.com/AP-Lawrence/valhalla-landing-Alexander-Suarez](https://github.com/AP-Lawrence/valhalla-landing-Alexander-Suarez)
- **Sitio publicado (GitHub Pages):** [https://ap-lawrence.github.io/valhalla-landing-Alexander-Suarez/#testimonial-1]([https://tu-usuario.github.io/valhalla-landing-nombre-apellido/](https://ap-lawrence.github.io/valhalla-landing-Alexander-Suarez/))

---


## Decisiones técnicas

1. **Menú móvil sin JavaScript usando `<details>` y `<summary>`:**
   En lugar de usar un `<div>` con JavaScript para abrir y cerrar la navegación en celular, utilicé las etiquetas nativas `<details>` y `<summary>` dentro del `<nav>`. Esto permite desplegar la lista de enlaces de forma accesible y nativa con soporte de teclado. Para evitar que el logo se desplazara verticalmente al abrirse el menú, fijé el logo arriba a la izquierda solo en pantallas pequeñas (`max-lg:absolute`) mientras el menú permanece en el flujo normal (`w-full`) para empujar el contenido del hero hacia abajo.

2. **Combinación de CSS Grid y Flexbox en la sección "Nosotros" (`#about`):**
   Apliqué **Grid** (`grid-cols-1 lg:grid-cols-2`) en el contenedor principal de la sección para pasar de una sola columna en móvil a dos columnas equilibradas (texto e imagen) en escritorio. Dentro de la columna de texto utilicé **Flexbox** (`flex flex-col items-start`) para apilar la etiqueta, el título, el párrafo y el botón respetando su alineación a la izquierda sin estirar el botón a todo el ancho.

3. **Carrusel de testimonios y acordeón de preguntas sin JavaScript:**
   Para la sección de testimonios (`#testimonials`), implementé un contenedor horizontal con `overflow-x-auto`, `scroll-snap` (`snap-x snap-mandatory`) y desplazamiento suave (`scroll-smooth`). La navegación se resolvió únicamente con enlaces ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`): en escritorio se muestran como flechas circulares junto al título y en móvil como indicadores numerados debajo de las tarjetas. Además, cada testimonio utiliza `<article>`, `<figure>`, `<figcaption>` y `<blockquote>` para mantener la semántica correcta.

---

## Plus realizados

- **Plus A — Sección de Precios (`#pricing`) con Tailwind CSS v3 (CDN):**
  Elegí **Tailwind CSS v3** por CDN porque me permitió configurar los tokens obligatorios del sistema de diseño (`bg`, `surface`, `footer`, `accent`, `text`, `muted`, `on-accent`, `error`, fuente `Inter` y radios `pill` y `card`) directamente en `tailwind.config`, maquetando la cuadrícula de 3 planes (`Básico`, `Pro` destacado y `Empresa`) de forma rápida y responsive (`grid-cols-1 lg:grid-cols-3`) sin escribir JavaScript.

---

## Declaración de uso de IA

- **¿Se utilizó IA?:** Sí, como asistente puntual.
- **¿En qué se utilizó?:** Para resolver problemas específicos de maquetación responsive (estructura del carrusel de testimonios sin JavaScript y redacción de esta documentación).

---

## Retos encontrados y cómo los resolví

- **Desplazamiento del logo al abrir el menú móvil:** Al desplegar `<details>` dentro de un contenedor Flex con `items-center`, el logo se bajaba para volver a centrarse. Lo resolví anclando el logo en la parte superior izquierda únicamente en móvil (`max-lg:absolute max-lg:top-0`) y dejando el menú en flujo normal para que empujara el hero sin mover el encabezado.
- **Triángulo nativo en `<summary>`:** Los navegadores muestran una flecha por defecto en `<summary>`. Se ocultó usando `list-none` para mantener el botón limpio con el ícono `☰ Menu`.
- **Formulario de suscripción responsive:** Al pasar de escritorio a móvil, el contenedor con `rounded-pill` y borde se deformaba al apilar el campo y el botón. Lo solucioné apilando ambos elementos como píldoras independientes en móvil (con su borde `accent` propio) y unificándolos dentro de una sola cápsula con borde `accent` a partir del breakpoint `sm:`.
