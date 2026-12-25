# Huellitas — UI Kit de rescate y adopción animal

Biblioteca de componentes visuales reutilizables construida con **HTML5 y CSS3 puro**, sin frameworks ni librerías externas.

## Contenido

- `index.html`: demostración de botones, formularios, badges y tarjetas de animales.
- `style.css`: variables del Design System, estilos de componentes, estados interactivos y reglas responsive.

## Cómo ejecutar

1. Descargue o clone el repositorio.
2. Abra `index.html` en un navegador moderno.
3. Para editar la apariencia, modifique las variables de `:root` al inicio de `style.css`.

## Guía rápida de componentes

### Botones

Use la clase base `.btn` junto con una variante:

```html
<button class="btn btn-primary" type="button">Guardar</button>
<button class="btn btn-secondary" type="button">Cancelar</button>
<button class="btn btn-danger" type="button">Eliminar</button>
```

### Formularios

Agrupe el control y su etiqueta en `.form-group`. Asocie siempre `label` e `input` mediante `for` e `id`.

```html
<div class="form-group">
  <label for="nombre">Nombre del animal</label>
  <input id="nombre" name="nombre" type="text" placeholder="Nombre">
</div>
```

Los estilos de `input` y `select` incluyen borde, padding, hover y foco visible.

### Badges

```html
<span class="badge badge-high">Urgencia alta</span>
<span class="badge badge-medium">Urgencia media</span>
<span class="badge badge-low">Urgencia baja</span>
<span class="badge badge-success">Adoptado</span>
<span class="badge badge-neutral">En evaluación</span>
```

### Tarjetas

Use `.animal-card` como contenedor y `.animal-card-body` para su contenido. La estructura de ejemplo está disponible en `index.html`.

## Design System

Las variables principales se encuentran en `:root`:

| Variable | Uso |
|---|---|
| `--color-primary` | Color corporativo principal |
| `--color-secondary` | Superficies y acciones secundarias |
| `--color-success` | Estados exitosos |
| `--color-error` | Errores y acciones peligrosas |
| `--color-warning` | Advertencias y urgencia media |

También se definen colores de texto, fondo, bordes, sombras, radios y tipografía. El selector universal aplica `box-sizing: border-box`.

## Accesibilidad y responsive

- Controles con etiquetas asociadas y nombres accesibles.
- Estados `:hover`, `:focus` y `:focus-visible`.
- Contraste de texto y superficies diferenciado.
- Diseño adaptable con media queries para tabletas y móviles.
- Respeto a `prefers-reduced-motion`.

## Flujo Git solicitado

Ejecute estos comandos desde la carpeta del proyecto. Sustituya la URL de ejemplo por la URL real de su repositorio:

```bash
# Clonar el repositorio (si todavía no existe localmente)
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO

# Crear y cambiar a la rama de trabajo
git switch develop
git pull origin develop
git switch -c feature/ui-kit

# Copiar index.html, style.css y README.md a la raíz del repositorio
git add index.html style.css README.md
git commit -m "feat(ui-kit): crear componentes visuales reutilizables"

# Publicar la rama feature
git push -u origin feature/ui-kit

# Integrar los cambios en develop
git switch develop
git pull origin develop
git merge --no-ff feature/ui-kit -m "merge: integrar UI Kit en develop"
git push origin develop
```

> Si el repositorio todavía no tiene la rama `develop`, créela primero desde la rama principal y publíquela. Si el equipo exige revisión, abra un Pull Request de `feature/ui-kit` hacia `develop` en GitHub en lugar de hacer el merge local.
