## Usuario · 7/5/24, 5:35:56 a. m.

que es embla carousel?

## Asistente · 7/5/24, 5:35:59 a. m.

Embla Carousel es una biblioteca de JavaScript que permite crear carruseles de imágenes y contenido desplazable de forma sencilla y personalizable en sitios web. Permite crear carruseles responsivos y con funcionalidades avanzadas como el desplazamiento automático, la navegación por teclado, el desplazamiento infinito y más. Es una herramienta útil para diseñadores y desarrolladores web que desean agregar elementos interactivos y atractivos a sus sitios.

## Usuario · 7/5/24, 5:36:33 a. m.

podrias hacerme una guia de como se usa?

## Asistente · 7/5/24, 5:36:49 a. m.

¡Claro! Aquí tienes una guía básica para empezar a usar Embla Carousel en tu sitio web:
### 1. Instalación:
Puedes instalar Embla Carousel a través de npm o descargar los archivos directamente desde su sitio web oficial.
```bash
npm install embla-carousel
```
### 2. Configuración inicial:
Primero, importa Embla Carousel en tu archivo JavaScript:
```javascript
import EmblaCarousel from 'embla-carousel';
```
### 3. HTML:
Agrega la estructura HTML básica para tu carrusel. Por ejemplo:
```html
<div class="embla">
  <div class="embla__container">
    <div class="embla__slide">Slide 1</div>
    <div class="embla__slide">Slide 2</div>
    <div class="embla__slide">Slide 3</div>
    <!-- Agrega más slides según sea necesario -->
  </div>
</div>
```
### 4. CSS:
Estiliza tu carrusel según tus preferencias. Asegúrate de que los elementos `.embla`, `.embla__container`, y `.embla__slide` tengan los estilos adecuados para el diseño que deseas.
### 5. JavaScript:
Inicializa Embla Carousel en tu archivo JavaScript:
```javascript
document.addEventListener('DOMContentLoaded', function () {
  const emblaNode = document.querySelector('.embla');
  const embla = EmblaCarousel(emblaNode);
});
```
### 6. Personalización:
Puedes personalizar tu carrusel según tus necesidades añadiendo opciones durante la inicialización. Por ejemplo:
```javascript
const embla = EmblaCarousel(emblaNode, {
  loop: true, // Habilita el desplazamiento infinito
  containScroll: 'trimSnaps', // Ajusta el desplazamiento para que se ajuste al tamaño de los elementos
  dragFree: true, // Permite el desplazamiento libre con el mouse
});
```
### 7. Funcionalidades adicionales:
Embla Carousel ofrece muchas funcionalidades adicionales, como navegación por teclado, desplazamiento automático, eventos personalizados, etc. Puedes explorar la documentación oficial para aprender más sobre estas funcionalidades y cómo implementarlas en tu carrusel.
¡Eso es básicamente todo! Con estos pasos, deberías poder empezar a usar Embla Carousel para crear carruseles interactivos en tu sitio web. Recuerda siempre revisar la documentación oficial para obtener información más detallada y actualizada sobre cómo usar esta biblioteca.

## Usuario · 7/5/24, 5:41:57 a. m.

Podría poner 2 carrusel en una misma página 

## Asistente · 7/5/24, 5:42:07 a. m.

Sí, puedes tener múltiples carruseles en una misma página. Solo necesitas repetir los pasos de configuración para cada uno, asegurándote de que tengan clases o identificadores únicos para distinguirlos en el HTML y en el JavaScript. Aquí te muestro cómo podrías hacerlo:
### HTML:
```html
<div class="embla embla1">
  <div class="embla__container">
    <div class="embla__slide">Slide 1 - Carrusel 1</div>
    <div class="embla__slide">Slide 2 - Carrusel 1</div>
    <div class="embla__slide">Slide 3 - Carrusel 1</div>
    <!-- Agrega más slides según sea necesario para el primer carrusel -->
  </div>
</div>
<div class="embla embla2">
  <div class="embla__container">
    <div class="embla__slide">Slide 1 - Carrusel 2</div>
    <div class="embla__slide">Slide 2 - Carrusel 2</div>
    <div class="embla__slide">Slide 3 - Carrusel 2</div>
    <!-- Agrega más slides según sea necesario para el segundo carrusel -->
  </div>
</div>
```
### JavaScript:
```javascript
document.addEventListener('DOMContentLoaded', function () {
  const emblaNodes = document.querySelectorAll('.embla');
  emblaNodes.forEach(function(emblaNode) {
    EmblaCarousel(emblaNode);
  });
});
```
Con este enfoque, cada carrusel funcionará de forma independiente en la misma página. Asegúrate de asignar clases o identificadores únicos para cada carrusel para evitar conflictos y garantizar un funcionamiento correcto.