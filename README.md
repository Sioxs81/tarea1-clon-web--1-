# tarea1-clon-web

**Estudiante:** Demian Ramírez Sandoval C36462  
**Curso:** Multimedios — HTML & CSS  
**Sitio clonado:** Blog genérico de contenido editoral

---

## Descripción

Clon de la sección principal de un blog de contenido editorial construido con **HTML semántico puro** y **CSS externo** (sin frameworks, sin JavaScript).

Incluye:
- Cabecera sticky con navegación
- Tres tarjetas de artículos destacados con overlay
- Artículo principal con imagen grande
- Grilla 2×2 de artículos secundarios
- Sidebar con formulario de newsletter, lista de categorías y entradas recientes
- Pie de página

---

## Tecnologías

| Tecnología | Uso |
|---|---|
| HTML5 semántico | Estructura completa del documento |
| CSS3 externo (`global.css`) | Todo el diseño y la presentación |
| Google Fonts | `Playfair Display` + `Source Sans 3` |
| Variables CSS | Colores, tipografía y espaciados |
| CSS Grid & Flexbox | Layout sin frameworks |

---

## Estructura de archivos

```
tarea1-clon-web/
├── src/
│   ├── assets/
│   │   ├── fonts/         # Tipografías locales (si las hubiera)
│   │   └── images/        # Imágenes del proyecto
│   ├── css/
│   │   └── global.css     # Archivo CSS externo único
│   └── index.html         # HTML principal
├── .gitignore
├── package.json
└── README.md
```

---

## Screenshot

### Sitio original de referencia
![Captura 1 de Referencia](tarea1-clon-web/src/assets/images/Cap1.png)
![Captura 2 de Referencia](tarea1-clon-web/src/assets/images/Cap2.png)
### Mi clon
![Captura 1 del Clon](tarea1-clon-web/src/assets/images/Cap1Clon.png)
![Captura 2 del Clon](tarea1-clon-web/src/assets/images/Cap2Clon.png)
![Captura 3 del Clon](tarea1-clon-web/src/assets/images/Cap3Clon.png)
---

## Decisiones de diseño

- **Paleta de color:** Verde editorial (`#2c7a4b`) como primario, azul marino oscuro (`#1a1a2e`) para nav/footer, dorado (`#e8b84b`) como acento. Definidos como variables CSS.
- **Tipografía:** `Playfair Display` (serif) para titulares, `Source Sans 3` (sans) para el cuerpo — contraste clásico editorial.
- **Cascada / especificidad:** Los badges de categoría usan clases modificadoras BEM (`.badge--health` sobre `.badge`) en lugar de IDs o !important, aprovechando el orden natural de la cascada.
- **:last-child vs clase extra:** Para eliminar el borde inferior del último elemento de categoría se usa `.category-item:last-child` (pseudo-selector) en lugar de una clase adicional en el HTML, porque tiene mayor especificidad y mantiene el HTML limpio.

---

## Cómo visualizar

1. Clona el repositorio  
   ```bash(Consola)
   git clone https://github.com/Sioxs81/tarea1-clon-web--1-.git
   ```
2. Abre `src/index.html` directamente en el navegador (doble clic o arrastrar) o usa la extensión **Live Server** de VS Code.
