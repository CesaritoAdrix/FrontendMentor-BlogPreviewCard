# Frontend Mentor - Blog preview card solution

Esta es mi solución al reto [Blog preview card de Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).  
Los retos de Frontend Mentor ayudan a mejorar las habilidades de frontend mediante proyectos realistas, poniendo atención al diseño, espaciados y detalles visuales.

---

## Tabla de contenidos

- [Resumen](#resumen)
  - [El reto](#el-reto)
  - [Captura de pantalla](#captura-de-pantalla)
  - [Enlaces](#enlaces)
- [Mi proceso](#mi-proceso)
  - [Construido con](#construido-con)
  - [Lo que aprendí](#lo-que-aprendí)
  - [Desarrollo continuo](#desarrollo-continuo)
- [Autor](#autor)

---

## Resumen

### El reto

Los usuarios deben ser capaces de:

- Ver la tarjeta del blog centrada en la pantalla
- Identificar estados *hover* en los elementos interactivos
- Visualizar un diseño consistente en diferentes tamaños de pantalla

---

### Captura de pantalla

![Vista previa del proyecto](./image.png)

---

### Enlaces

- Sitio en vivo: https://cesaritoadrix.github.io/FrontendMentor-BlogPreviewCard/
- Solución en Frontend Mentor: *(se agregará después de la entrega)*

---

## Mi proceso

### Construido con

- HTML5 semántico
- CSS
- Flexbox
- Fuentes locales usando `@font-face`
- Enfoque *mobile-first*

---

### Lo que aprendí

Durante este proyecto reforcé conceptos clave de frontend como:

- El uso correcto de `max-width` para evitar que los componentes escalen de forma incorrecta
- La diferencia entre centrar elementos y hacerlos flexibles innecesariamente
- Manejo adecuado de espaciados sin inflar visualmente los componentes
- Implementación de sombras duras (sin blur) para replicar fielmente un diseño
- Uso de fuentes locales en lugar de depender de servicios externos

Ejemplo de CSS del que me siento orgulloso:

```css
.container {
  max-width: 300px;
  padding: 24px;
  border-radius: 20px;
  border: 1px solid hsl(0, 0%, 7%);
  box-shadow: 8px 8px 0 hsl(0, 0%, 7%);
}
