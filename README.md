# 🐾 UI Kit – Sistema de Rescates y Adopciones Animales

Librería de componentes visuales hecha con **CSS3 puro** (sin frameworks) para el sistema de control de rescates y adopciones animales.

**Autora:** Jennifer Anahí Vera Centeno
**Materia:** Desarrollo de Sistemas Informáticos – UTM

## 📁 Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Página de demostración con todos los componentes |
| `style.css` | Variables del Design System y estilos de los componentes |
| `README.md` | Esta guía de uso |

## 🎨 Variables del Design System

Están en `:root` dentro de `style.css`. Para cambiar un color en todo el sistema solo se cambia la variable.

| Variable | Uso |
|---|---|
| `--color-primario` | Color principal (rosa) |
| `--color-secundario` | Color secundario (morado) |
| `--color-exito` | Mensajes y estados positivos |
| `--color-error` | Errores y acciones peligrosas |
| `--color-advertencia` | Avisos |

También se aplica `box-sizing: border-box` a todos los elementos.

## 🧩 Cómo usar los componentes

### Botones
Siempre se usa la clase base `btn` más una variante:

```html
<button class="btn btn-primario">Guardar</button>
<button class="btn btn-secundario">Cancelar</button>
<button class="btn btn-peligro">Eliminar</button>
```

Tienen efecto al pasar el mouse (`:hover`) y un anillo de color al navegar con teclado (`:focus-visible`).

### Formularios
```html
<div class="campo">
  <label for="nombre">Nombre</label>
  <input class="input" id="nombre" type="text">
</div>

<select class="select">
  <option>Perro</option>
</select>
```

Para marcar un campo con error se agrega `es-invalido` y un `<span class="mensaje-error">`.

### Tarjetas (Cards)
```html
<article class="card">
  <div class="card-imagen">🐶</div>
  <div class="card-cuerpo">
    <h3>Luna</h3>
    <p>Descripción del animal</p>
  </div>
  <div class="card-pie">
    <button class="btn btn-primario">Adoptar</button>
  </div>
</article>
```

Para mostrar varias tarjetas en cuadrícula se ponen dentro de `<div class="grid-tarjetas">`.

### Alertas (Badges)
```html
<span class="badge badge-alta">Alta</span>
<span class="badge badge-media">Media</span>
<span class="badge badge-baja">Baja</span>
<span class="badge badge-en-adopcion">En adopción</span>
<span class="badge badge-adoptado">Adoptado</span>
```

## ♿ Accesibilidad y diseño adaptable

- Todos los campos tienen su `<label>`.
- Los botones muestran un foco visible al usar el teclado.
- Los colores tienen buen contraste con el texto blanco.
- Con `@media (max-width: 600px)` los botones ocupan todo el ancho y las tarjetas se acomodan en una sola columna en celulares.

## 🌿 Ramas de Git

- `feature/ui-kit`: rama donde se desarrolló el UI Kit.
- `develop`: rama a la que se fusionó el trabajo.
