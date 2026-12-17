# Desarrollo de Aplicaciones Web - Semana 4 (Proyecto Integrador U1 - Avance 4/4)

Evolución del proyecto web del **Sistema de Gestión de Inventario** (continuidad de las Semanas 2 y 3), incorporando **CSS3**, **diseño responsivo con media queries** y componentes de **Bootstrap** mediante CDN.

## Objetivo
Mejorar la presentación visual, la jerarquía de información y la adaptabilidad multid dispositivo (computadora, tableta y teléfono móvil) conservando la estructura semántica HTML5 (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`).

## Mejoras y características implementadas
* **Estructura HTML5 semántica y Bootstrap 5 (CDN):** Menú de navegación responsivo (`navbar`), grillas (`container`, `row`, `col`), tarjetas (`card`), botones (`btn`), imágenes adaptables (`img-fluid`), controles de formulario (`form-control`) y utilidades de espaciado y alineación (`text-center`, `p-3`, `m-3`).
* **Estilos CSS3 personalizados (`style.css`):** Variables de color, tipografía, bordes redondeados, sombras, efectos `hover` y reglas `@media` para adaptar el diseño en pantallas medianas y pequeñas.
* **Secciones del sitio (`index.html`):**
  * **Inicio (`#inicio`):** Presentación del sistema y botones de acceso rápido.
  * **Quiénes Somos (`#quienes-somos`):** Descripción del proyecto, distribución en columnas e imagen ilustrativa de almacén.
  * **Servicios o Productos (`#servicios`):** Tarjetas con las funcionalidades y módulos principales del sistema.
  * **Información Complementaria (`aside`):** Horarios de atención y avisos del avance.
  * **Contacto (`#contacto`):** Formulario (nombre, correo electrónico, asunto y mensaje), botones/enlaces directos (correo, GitHub, LinkedIn y ubicación) y video incrustado (`iframe`).
  * **Pie de página (`footer`):** Nombre del autor, asignatura y año.

## Estructura del repositorio
```text
├── index.html    # Documento HTML5 semántico con componentes de Bootstrap
├── style.css     # Estilos CSS3 personalizados y media queries
└── README.md     # Documentación del proyecto y avance de la Semana 4
Tecnologías utilizadas
HTML5

CSS3 (incluyendo @media queries)

Bootstrap 5 (vía CDN)

Visual Studio Code

Git, GitHub y GitHub Pages

Autor: Pablo Ramón

Asignatura: Desarrollo de Aplicaciones Web

Año: 2026
