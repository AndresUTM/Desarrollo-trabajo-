# Help Desk – Design System (UI Kit)

Librería de componentes UI reutilizables para el Sistema de Gestión de
Incidentes, desarrollada en **CSS3 puro**.

**Actividad #5** – Desarrollo de Sistemas Informáticos, Unidad 3.
Universidad Técnica de Manabí.

## Archivos del proyecto

| Archivo         | Descripción                                              |
|------------------|-----------------------------------------------------------|
| `style.css`      | Design System: variables, botones, formularios, cards, badges |
| `ui-kit.html`    | Página de demostración con TODOS los componentes          |
| `index.html`     | Dashboard principal (usa el design system)                |
| `reportar.html`  | Formulario de reporte de incidentes (usa el design system)|
| `tickets.html`   | Listado de tickets (usa el design system)                 |

## Cómo usar el Design System

1. Enlazar la hoja de estilos en el `<head>` de cualquier página nueva:

```html
<link rel="stylesheet" href="style.css">
```

2. Usar las clases ya definidas en el HTML.

### Variables CSS (paleta de colores)

Definidas en `:root` dentro de `style.css`. Para cambiar la línea gráfica
del sistema completo, basta con editar estos valores en un solo lugar:

```css
--color-primary   /* Azul institucional */
--color-secondary /* Gris azulado */
--color-success   /* Verde */
--color-error     /* Rojo */
--color-warning   /* Naranja */
```

### Botones

```html
<button class="btn btn--primary">Primario</button>
<button class="btn btn--secondary">Secundario</button>
<button class="btn btn--danger">Peligro</button>
```

### Formularios

```html
<div class="form-group">
  <label for="titulo">Título</label>
  <input class="form-control" type="text" id="titulo">
</div>

<select class="form-control">...</select>
<textarea class="form-control"></textarea>
```

### Tarjetas (Cards)

```html
<article class="card">
  <div class="card__header">
    <h3 class="card__title">Título del ticket</h3>
    <span class="badge badge--alta">Alta</span>
  </div>
  <div class="card__body">Contenido...</div>
  <div class="card__footer">Pie de la tarjeta</div>
</article>
```

### Badges de prioridad

```html
<span class="badge badge--alta">Alta</span>
<span class="badge badge--media">Media</span>
<span class="badge badge--baja">Baja</span>
```

### Alertas de sistema

```html
<div class="alert alert--success">Operación exitosa</div>
<div class="alert alert--warning">Advertencia</div>
<div class="alert alert--error">Error</div>
```

## Accesibilidad y responsive

- Todos los componentes interactivos tienen estado `:focus-visible` con
  contorno visible (cumple accesibilidad de teclado).
- El diseño usa `box-sizing: border-box` globalmente para un modelo de
  cajas predecible.
- La navegación y las tarjetas se adaptan a pantallas pequeñas mediante
  `@media (max-width: 640px)` y `grid-template-columns: repeat(auto-fit, ...)`.

## Control de versiones (Git/GitHub)

```bash
git checkout -b feature/ui-kit
git add style.css ui-kit.html index.html reportar.html tickets.html README.md
git commit -m "feat: agregar Design System (UI Kit) con botones, formularios, cards y badges"
git push origin feature/ui-kit

# Fusionar a develop
git checkout develop
git merge feature/ui-kit
git push origin develop
```
