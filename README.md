# El Eco del Barrio · Reto 1 de Lenguajes de marcas

Esta es la portada de un periódico local ficticio, hecha con **HTML** y **CSS**. Es el reto 1, «Una pequeña redacción: la portada de noticias», del módulo de Lenguajes de marcas y sistemas de gestión de información del doble grado superior **DAM + DAW**, de 1.º curso.

![Captura de la portada de El Eco del Barrio](captura.png)

## Contenido

- Una cabecera con el nombre del periódico, el lema y un enlace interno a la sección de actividades.
- Tres noticias: tecnología, el centro y actividades. Cada una tiene su categoría, titular, autor, fecha, imagen con pie de foto y texto.
- Un pie de página que indica que el contenido es ficticio.

## Lo que trabaja

- **HTML semántico:** `header`, `nav`, `main`, `section`, `article`, `figure`, `figcaption`, `time` y `footer`.
- **Accesibilidad:** las imágenes llevan texto alternativo descriptivo y las fechas son legibles por máquina con `datetime`.
- **Enlaces:** un enlace interno con un ancla (`#actividades`) y uno externo a Wikipedia.
- **CSS en una hoja externa** (`estilos.css`):
  - un contenedor flexible con `width: 90%` y `max-width: 800px`
  - un estilo propio para cada tipo de elemento: categoría, autor, fecha y pie de foto
  - estados `:hover` en los enlaces

## Estructura

```
lenguaje-de-marcas/
├── index.html
├── estilos.css
├── img/
│   ├── impresora-3d.jpg
│   ├── biblioteca.jpg
│   └── carrera.jpg
└── Reto1_LenguajesDeMarcas_AnderEguino.pdf   ← memoria del reto
```

## Cómo verlo

Descarga o clona el repositorio y abre `index.html` en el navegador:

```bash
git clone https://github.com/andertxo12/lenguaje-de-marcas.git
```

## Créditos de las imágenes

Las fotos son de Pexels y tienen licencia gratuita de Pexels:
- FOX: impresora 3D
- cottonbro studio: biblioteca
- Taryn Elliott: carrera

---

Ander Eguiño · CFGS DAM + DAW · Curso 2026/2027
