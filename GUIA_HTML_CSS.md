# 📁 Estructura HTML + CSS Separados

## Archivos de la Invitación

Ahora tienes la invitación separada en archivos independientes:

```
tu-carpeta/
├── wedding-invitation.html     ← Estructura HTML + JavaScript
├── styles.css                  ← Todos los estilos CSS
├── hero-background.jpg         ← Foto de fondo P1
├── thank-you-background.jpg    ← Foto de fondo P6
└── floral-watermark.png        ← Patrón de flores
```

## Ventajas de esta Estructura

✅ **CSS separado** - Puedes modificar estilos sin tocar el HTML
✅ **Organización clara** - Código más fácil de mantener
✅ **Reutilización** - El CSS puede usarse en otras páginas
✅ **Carga optimizada** - El CSS se cachea en el navegador
✅ **Fácil de editar** - Cambios más rápidos y seguros

---

## 🎨 Cómo Modificar los Estilos

### 1. Abre `styles.css` en tu editor de código

El archivo CSS está organizado en secciones:

```css
/* ============================================
   P1 - HERO SECTION
   ============================================ */
   
/* ============================================
   P2 - MESSAGE SECTION
   ============================================ */
   
/* ... etc */
```

### 2. Encuentra lo que quieres cambiar

Ejemplos de modificaciones comunes:

#### **Cambiar colores**
```css
/* Busca los comentarios con 60%, 30%, 10% */

.name {
    color: #AA83B6; /* 30% - Cambia este color */
}

.btn-primary {
    background: #F4BBC4; /* 10% - Cambia este color */
}
```

#### **Cambiar tamaños de fuente**
```css
.name {
    font-size: 6rem; /* Aumenta o disminuye */
}

.section-title {
    font-size: 3rem; /* Aumenta o disminuye */
}
```

#### **Cambiar espaciado**
```css
.countdown {
    gap: 2rem; /* Espacio entre elementos */
    margin: 3rem 0; /* Margen arriba/abajo */
}
```

#### **Cambiar transparencia de overlays**
```css
.hero-overlay {
    background: rgba(255, 255, 240, 0.85); /* Último número es la opacidad */
}

/* Valores:
   0.95 = Más opaco (foto menos visible)
   0.85 = Balance (recomendado)
   0.75 = Más transparente (foto más visible)
   0.50 = Muy transparente
*/
```

---

## 📝 Cómo Modificar el Contenido

### 1. Abre `wedding-invitation.html` en tu editor

### 2. Busca las secciones:

#### **Cambiar nombres**
```html
<span class="name">Karla</span>
<span class="ampersand">&</span>
<span class="name">Javier</span>
```

#### **Cambiar fecha**
```html
<span class="date-number">25</span>
<span class="date-separator">·</span>
<span class="date-number">04</span>
<span class="date-separator">·</span>
<span class="date-number">2026</span>
```

#### **Cambiar textos**
```html
<p class="message-text">
    El amor nos condujo a este momento mágico...
</p>
```

#### **Cambiar eventos del timeline**
```html
<div class="timeline-item left">
    <div class="timeline-content">
        <span class="timeline-time">13:45</span>
        <span class="timeline-text">Recepción de invitados</span>
    </div>
    <div class="timeline-dot"></div>
    <div class="timeline-icon">👥</div>
</div>
```

#### **Cambiar número de WhatsApp**
```html
<a href="https://wa.me/YOUR_WEDDING_PLANNER_NUMBER" ...>
<!-- Cambia YOUR_WEDDING_PLANNER_NUMBER por el número real -->
```

#### **Cambiar cuenta bancaria**
```html
<span>072180013454552722</span>
<!-- Cambia por tu número de cuenta -->
```

También actualiza en el JavaScript:
```javascript
await navigator.clipboard.writeText('072180013454552722');
```

---

## 🚀 Cómo Ver la Invitación

### Opción 1: Directamente en el navegador
1. Haz doble clic en `wedding-invitation.html`
2. Se abrirá en tu navegador predeterminado

### Opción 2: Con Live Server (Recomendado)
1. Instala VS Code
2. Instala la extensión "Live Server"
3. Click derecho en `wedding-invitation.html`
4. Selecciona "Open with Live Server"
5. Los cambios se reflejan automáticamente

---

## 🔧 Modificaciones Comunes

### 1. Cambiar Tipografía Principal

**En `styles.css`:**
```css
/* Busca todas las referencias a 'Waterfall' y reemplaza por tu fuente */
.name {
    font-family: 'TU_FUENTE', serif;
}
```

**En `wedding-invitation.html`:**
```html
<!-- Actualiza el link de Google Fonts en el <head> -->
<link href="https://fonts.googleapis.com/css2?family=TU_FUENTE&display=swap" rel="stylesheet">
```

### 2. Agregar una Nueva Sección

**En `wedding-invitation.html`:**
```html
<!-- Agrega después de una sección existente -->
<section class="section tu-nueva-seccion">
    <div class="container">
        <h2>Tu título</h2>
        <p>Tu contenido</p>
    </div>
</section>
```

**En `styles.css`:**
```css
/* Agrega los estilos */
.tu-nueva-seccion {
    background: #FFFFF0;
}

.tu-nueva-seccion h2 {
    font-family: 'Waterfall', serif;
    font-size: 3rem;
    color: #AA83B6;
}
```

### 3. Quitar una Sección

1. **En HTML:** Comenta o elimina todo el `<section>...</section>`
2. **En CSS:** Los estilos no se aplicarán si no hay HTML correspondiente

### 4. Cambiar el Orden de las Secciones

Simplemente corta y pega los bloques `<section>` en el HTML en el orden que desees.

---

## 📱 Testing en Móvil

1. **Chrome DevTools:**
   - Presiona F12
   - Click en el ícono de dispositivo móvil
   - Selecciona iPhone o Android

2. **Prueba en tu teléfono:**
   - Sube los archivos a un servidor web
   - O usa ngrok para crear un túnel temporal
   - Escanea el QR o abre la URL en tu móvil

---

## 🎯 Estructura del CSS

El archivo está organizado así:

```
1. Reset y Base (líneas 1-30)
2. Contenedor Principal (31-50)
3. Secciones Generales (51-70)
4. P1 - Hero Section (71-200)
5. P2 - Message Section (201-250)
6. P3 - Details Section (251-400)
7. P4 - RSVP Section (401-500)
8. P5 - Practical Section (501-650)
9. P6 - Thank You Section (651-720)
10. Responsive - Mobile (721-final)
```

Cada sección tiene un encabezado comentado para ubicarte fácilmente.

---

## 💡 Tips de Edición

### VS Code (Recomendado)
- **Búsqueda:** `Ctrl+F` (Windows) o `Cmd+F` (Mac)
- **Reemplazar todo:** `Ctrl+H` (Windows) o `Cmd+Option+F` (Mac)
- **Auto-format:** `Shift+Alt+F` (Windows) o `Shift+Option+F` (Mac)
- **Comentar línea:** `Ctrl+/` (Windows) o `Cmd+/` (Mac)

### Colores
Usa un color picker online como:
- https://htmlcolorcodes.com/
- https://coolors.co/

### Tipografías
Explora fuentes en:
- https://fonts.google.com/

---

## ⚠️ Errores Comunes

### "La página se ve sin estilos"
**Causa:** La ruta a `styles.css` es incorrecta

**Solución:** Verifica que el archivo `styles.css` esté en la misma carpeta que el HTML

```html
<!-- En el <head> del HTML -->
<link rel="stylesheet" href="styles.css">
```

### "Las fuentes no se ven"
**Causa:** No hay conexión a internet o el link de Google Fonts está roto

**Solución:** Verifica la conexión o usa fuentes del sistema como fallback

### "Las imágenes no aparecen"
**Causa:** Las imágenes no tienen los nombres exactos

**Solución:** Verifica que los archivos se llamen:
- `hero-background.jpg`
- `thank-you-background.jpg`
- `floral-watermark.png`

### "El countdown no funciona"
**Causa:** JavaScript está deshabilitado o hay un error

**Solución:** Abre la consola del navegador (F12) y busca errores en rojo

---

## 📦 Para Publicar

### Opción 1: Netlify Drop
1. Ve a https://app.netlify.com/drop
2. Arrastra toda la carpeta
3. Obtén un link público

### Opción 2: GitHub Pages
1. Sube los archivos a un repositorio de GitHub
2. Activa GitHub Pages en Settings
3. Tu invitación estará en `usuario.github.io/repo`

### Opción 3: Hosting tradicional
Sube todos los archivos vía FTP a tu servidor web.

---

## 🔄 Volver al JSX

Si necesitas volver al formato React/JSX original, ese archivo también está disponible como `wedding-invitation.jsx`.

---

## ✨ Ventajas de HTML/CSS vs JSX

| Característica | HTML/CSS | JSX |
|---|---|---|
| **Simplicidad** | ✅ Más simple | ⚠️ Requiere React |
| **Edición** | ✅ Cualquier editor | ⚠️ Mejor con IDE |
| **Hosting** | ✅ Cualquier servidor | ⚠️ Necesita build |
| **Velocidad** | ✅ Carga directa | ⚠️ Requiere compilación |
| **Escalabilidad** | ⚠️ Para 1 página | ✅ Para apps grandes |

Para una invitación de boda, **HTML/CSS es más que suficiente** y más fácil de trabajar.

---

¡Listo! Ahora puedes modificar los estilos en `styles.css` sin tocar el HTML. 🎉