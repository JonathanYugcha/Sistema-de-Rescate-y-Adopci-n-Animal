# Sistema de Control de Rescate y Adopción Animal - UI Kit  

Biblioteca de componentes visuales reutilizables desarrollada en **CSS3 puro**, diseñada para garantizar coherencia estética, accesibilidad y adaptabilidad móvil en el sistema de gestión del refugio.



## Estructura del Proyecto

```text
├── index.html       # Página principal y catálogo demostrativo del UI Kit
├── style.css        # Sistema de diseño, variables CSS y componentes
├── README.md        # Documentación de uso de componentes
└── imagen/          # Recursos gráficos del refugio
```

### Configuración Base y Tokens (:root)

El archivo style.css define variables globales mediante :root y aplica box-sizing: border-box a todos los elementos para garantizar un control preciso del modelo de cajas:

Marca: --color-primary (#2d6a4f), --color-secondary (#457b9d)

Estados semánticos: --color-success, --color-warning, --color-danger

Superficies y neutros: --color-bg, --color-surface, --color-text, --color-border

Tipografía: --font-family-base ('Segoe UI', system-ui, -apple-system, Roboto, sans-serif)


## Guía Básica de Uso de Componentes
### Estructura y Contenedores (Layout)
Para mantener el contenido centrado y alineado en pantallas grandes y pequeñas, envuelve las secciones dentro de .container y utiliza las clases estructurales .site-header, .site-nav y .site-footer

### Botones (.btn)

Todos los botones requieren la clase base .btn acompañada de su modificador de acción. Incluyen transiciones suaves y estados :hover y :focus accesibles para navegación con teclado

### Formularios (.form-card, .form-group, .form-control)

Para construir formularios estandarizados, utiliza .form-card como contenedor, .form-fieldset para agrupar secciones y .form-control en elementos input, select y textarea


### Tarjetas / Cards (.grid-cards y .card)

Las tarjetas permiten presentar información resumida de los animales o métricas del refugio. Al agruparlas dentro de .grid-cards, se adaptan automáticamente al ancho de la pantalla mediante CSS Grid


### Alertas y Etiquetas de Estado (.badge)

Las etiquetas visuales permiten identificar rápidamente el nivel de urgencia médica o el estado actual de un animal:

Niveles de urgencia: .badge-alta, .badge-media, .badge-baja

Estados generales: .badge-danger, .badge-warning, .badge-success, .badge-info



Autor: Jonathan Yugcha

Contacto: jonathanresc@refugioanimal.org