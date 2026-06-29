# 🍔 Juancho Comida Rápida - Mockup Web

## Descripción del Proyecto

**Juancho Comida Rápida** es un mockup web profesional de alta fidelidad para una plataforma web de un restaurante de comida rápida. Este proyecto es **100% estático**, elaborado únicamente con **HTML5 y CSS3**, sin JavaScript, bases de datos, frameworks, ni APIs.

El objetivo es crear un prototipo visual moderno y elegante que pueda ser presentado como diseño de referencia antes de implementar funcionalidades dinámicas.

---

## 🎯 Características Principales

### ✅ Tecnologías Utilizadas
- **HTML5**: Estructura semántica y accesible
- **CSS3**: Estilos responsivos, animaciones y efectos
- **Google Fonts**: Tipografía profesional (Poppins y Montserrat)
- **Sin frameworks**: Reset CSS personalizado y estilos puros

### ✅ Secciones Implementadas
1. **Navbar Fija** - Navegación con anclas HTML
2. **Hero Principal** - Presentación visual con CTA
3. **Información Rápida** - Tarjetas de estado del local
4. **Sobre Nosotros** - Historia, misión, visión y valores
5. **Estado del Local** - Información de aforo en tiempo real (simulada)
6. **Carta Digital** - 7 categorías de productos
7. **Tiempo de Espera** - Información estimada
8. **Opciones de Delivery** - PedidosYa, Rappi y App Propia
9. **Reseñas** - Calificaciones y testimonios
10. **Preguntas Frecuentes** - Acordeones visuales
11. **Footer** - Contacto, horarios y redes sociales

---

## 📁 Estructura de Carpetas

```
Juancho Comida Rápida/
│
├── index.html           # Página principal (única página)
│
├── css/
│   └── styles.css       # Estilos completos (CSS3 puro)
│
├── img/                 # Carpeta para imágenes del restaurante
│   └── (vacía por ahora)
│
├── icons/               # Carpeta para iconos SVG
│   └── (vacía por ahora)
│
└── README.md            # Este archivo
```

---

## 🎨 Paleta de Colores

| Uso | Color | Hex |
|-----|-------|-----|
| Principal | Negro | `#121212` |
| Secundario | Rojo | `#C1121F` |
| Acentos | Rojo Oscuro | `#780000` |
| Fondo Claro | Blanco | `#FFFFFF` |
| Fondo Gris | Gris Claro | `#F5F5F5` |
| Texto Secundario | Gris Oscuro | `#333333` |

### Colores de Apoyo (Etiquetas)
- Verde: `#22c55e`
- Naranja: `#f97316`
- Azul: `#3b82f6`
- Morado: `#a855f7`

---

## 🔤 Tipografía

- **Font Principal**: Poppins (pesos: 300, 400, 600, 700, 800)
- **Font Secundaria**: Montserrat (pesos: 300, 400, 600, 700)
- **Procedencia**: Google Fonts (importación en el HTML)

---

## 📱 Responsive Design

El sitio es completamente responsivo en:
- ✅ **Desktop** (1200px+)
- ✅ **Tablet** (768px - 1024px)
- ✅ **Mobile** (480px - 768px)
- ✅ **Mobile Pequeño** (<480px)

Se utiliza **Flexbox** y **CSS Grid** para las disposiciones.

---

## ✨ Animaciones CSS

### Implementadas:
- **Hover en botones**: Cambio de color y elevación
- **Hover en tarjetas**: Elevación y sombra aumentada
- **Hover en enlaces**: Subrayado animado en navbar
- **Transiciones suaves**: 0.3s ease en todos los elementos
- **Animaciones de entrada**: slideInLeft, slideInRight, fadeIn
- **Efectos de capacidad**: Animación de barras de ocupación

Todas las animaciones son **puro CSS**, sin JavaScript.

---

## ♿ Accesibilidad

- ✅ Buen contraste de colores (WCAG AA)
- ✅ Texto legible y tamaños adecuados
- ✅ Botones grandes y fáciles de clickear
- ✅ Navegación sencilla con anclas
- ✅ Focus outline visible en elementos interactivos
- ✅ Semántica HTML5 correcta

---

## 🚀 Cómo Usar

### Opción 1: Abrir en Navegador
1. Descargar o clonar el proyecto
2. Doble-click en `index.html`
3. El sitio se abrirá en tu navegador predeterminado

### Opción 2: Con un Servidor Local (Recomendado)

**Python 3:**
```bash
python -m http.server 8000
```

**Node.js (http-server):**
```bash
npx http-server
```

**VS Code (Live Server extension):**
- Click derecho en `index.html` → "Open with Live Server"

---

## 📝 Notas Técnicas

### Variables CSS
Se utilizan variables CSS (custom properties) para:
- Colores
- Espaciados
- Tipografía
- Sombras
- Border radius
- Transiciones

Esto facilita cambios globales y mantenimiento del código.

### Estructura del HTML
- Semántica HTML5 correcta con etiquetas como `<nav>`, `<section>`, `<article>`, `<footer>`
- Uso de IDs en secciones para navegación con anclas
- Clases siguiendo convención BEM simplificada
- Comentarios claros para secciones principales

### Organización CSS
El archivo `styles.css` está organizado en secciones claramente delimitadas:
1. Variables y reset
2. Estilos generales
3. Navbar
4. Hero
5. About
6. Restaurant Status
7. Menu
8. Wait Time
9. Delivery
10. Reviews
11. FAQ
12. Footer
13. Responsive
14. Utilidades

---

## 🎯 Próximos Pasos (Para Versiones Futuras)

Cuando se desee agregar funcionalidades dinámicas:
1. Agregar JavaScript para interactividad
2. Integrar API de pedidos
3. Conectar base de datos
4. Sistema de login y carrito
5. Integración con plataformas de delivery
6. Chat en vivo de soporte
7. Sistema de notificaciones en tiempo real

**La interfaz NO necesitará rediseño**, solo se agregarán comportamientos JavaScript.

---

## 🔧 Personalización

### Cambiar Colores
Editar estas variables en `/css/styles.css`:
```css
:root {
    --color-primary: #121212;      /* Cambiar aquí */
    --color-secondary: #C1121F;    /* Cambiar aquí */
    --color-accent: #780000;       /* Cambiar aquí */
    /* ... más variables */
}
```

### Cambiar Texto
Todos los textos están en `index.html` en etiquetas HTML:
- Encabezados: `<h1>`, `<h2>`, `<h3>`
- Párrafos: `<p>`
- Botones: `<button>` o `<a>`

### Agregar Imágenes
1. Guardar imágenes en carpeta `/img/`
2. Reemplazar emojis (`🍔`, `🍗`, etc.) con:
```html
<img src="img/tu-imagen.jpg" alt="Descripción">
```

---

## 📊 Componentes Reutilizables

### Tarjetas (Cards)
```html
<div class="menu-card">
    <div class="card-image">
        <div class="placeholder-menu">🍔</div>
    </div>
    <div class="card-body">
        <h3>Nombre</h3>
        <p>Descripción</p>
        <button class="btn btn-outline">Acción</button>
    </div>
</div>
```

### Botones
```html
<button class="btn btn-primary">Primario</button>
<button class="btn btn-secondary">Secundario</button>
<a href="#" class="btn btn-outline">Outline</a>
```

### Badges
```html
<span class="status-badge status-available">Disponible</span>
```

---

## 🐛 Compatibilidad

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ⚠️ IE 11 (No soportado - usa características modernas de CSS3)

---

## 📄 Licencia

Este proyecto es un prototipo educativo y comercial para **Juancho Comida Rápida**.

---

## 👤 Autor

Creado como mockup profesional de diseño y frontend para un restaurante de comida rápida.

---

## 📞 Información de Contacto (Simulada)

- 📍 Dirección: Calle Principal 123, Lima
- 📞 Teléfono: (+51) 123-456-7890
- ✉️ Email: contacto@juancho.pe
- 🕐 Horario: Lun - Dom: 10:00 AM - 10:00 PM

---

## ✅ Checklist de Funcionalidades

- [x] Navbar fija con navegación
- [x] Hero section con CTA
- [x] Información en tiempo real (simulada)
- [x] Sección "Nosotros" con historia
- [x] Estado del local con aforo
- [x] Carta digital con categorías
- [x] Tiempo de espera estimado
- [x] Opciones de delivery
- [x] Reseñas y calificaciones
- [x] FAQs con diseño acordeón
- [x] Footer completo
- [x] Responsive en todos los dispositivos
- [x] Animaciones CSS
- [x] Accesibilidad básica
- [x] Código limpio y comentado

---

## 🎉 ¡Listo para presentar!

Este mockup es un prototipo de **alta fidelidad** listo para:
- ✅ Presentaciones con stakeholders
- ✅ Validación de diseño UX/UI
- ✅ Base para desarrollo futuro
- ✅ Demostración de funcionalidades planeadas

---

**Última actualización:** Junio 2026
**Versión:** 1.0 - Mockup Inicial
