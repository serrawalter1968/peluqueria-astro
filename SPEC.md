# SPEC.md - Peluquería & Spa "Estilo & Belleza"

## 1. Project Overview

- **Project name**: Estilo & Belleza - Peluquería & Spa
- **Type**: Website de servicios profesionales (Astro)
- **Core functionality**: Sitio web moderno para negocio de peluquería y spa con sistema de turnos online, galería de trabajos y lista de precios
- **Target users**: Clientes potenciales buscando servicios de peluquería, spa y estética

## 2. UI/UX Specification

### Layout Structure

**Secciones principales**:
1. **Header**: Logo + navegación + botón CTA "Reservar Turno"
2. **Hero**: Imagen grande con mensaje principal y CTA
3. **Servicios**: Grid de servicios ofrecidos
4. **Galería**: Carrusel/mosaico de trabajos realizados
5. **Precios**: Tabla/listado de servicios con precios
6. **Turnos Online**: Formulario de reservas
7. **Testimonios**: Carrusel de opiniones de clientes
8. **Footer**: Información de contacto, redes sociales, horario

**Responsive breakpoints**:
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

### Visual Design

**Color Palette**:
- Primary: `#D4A574` (Dorado suave)
- Secondary: `#2C3E50` (Azul oscuro elegante)
- Accent: `#E8D5B7` (Crema)
- Background: `#FAF8F5` (Blanco cálido)
- Text: `#1A1A1A` (Casi negro)
- Light text: `#6B7280` (Gris suave)

**Tipografía**:
- Headings: "Playfair Display" (serif elegante)
- Body: "Lato" (sans-serif legible)
- Sizes:
  - H1: 3.5rem (hero)
  - H2: 2.5rem (secciones)
  - H3: 1.5rem (subtitles)
  - Body: 1rem
  - Small: 0.875rem

**Spacing System**:
- Base: 8px
- Section padding: 80px vertical
- Container max-width: 1200px
- Card padding: 24px

**Visual Effects**:
- Sombras suaves en tarjetas: `0 4px 20px rgba(0,0,0,0.08)`
- Bordes redondeados: 16px
- Transiciones: 0.3s ease
- Hover en imágenes: scale(1.05)
- Parallax sutil en hero

### Components

**Navbar**:
- Fixed top, fondo blanco con sombra al hacer scroll
- Logo a izquierda, menú central, botón CTA a derecha
- Mobile: hamburguer menu

**Hero Section**:
- Full viewport height
- Imagen de fondo con overlay oscuro
- Texto centrado con animación fade-in
- Dos CTAs: "Reservar Turno" (primary) y "Ver Servicios" (outline)

**Service Cards**:
- Icono + título + descripción breve
- Hover: elevate + border color change
- Grid 3 columnas desktop, 2 tablet, 1 mobile

**Gallery**:
- Masonry grid
- Lightbox al hacer click
- Categorías: Cabello, Uñas, Spa, Maquillaje

**Pricing Cards**:
- Lista vertical con precio a la derecha
- Categorías con headers
- Alternating background subtle

**Booking Form**:
- Pasos: 1) Servicio, 2) Fecha/Hora, 3) Datos cliente
- Validación de campos
- Confirmación visual

**Testimonial Cards**:
- Foto cliente + nombre + texto
- Estrellas de rating
- Carrusel automático

**Footer**:
- 3 columnas: Contacto, Horario, Redes
- Copyright

## 3. Functionality Specification

### Core Features

1. **Navegación suave**: Scroll smooth entre secciones
2. **Galería interactiva**: Lightbox con navegación
3. **Filtros de galería**: Por categoría de servicio
4. **Sistema de turnos**:
   - Selección de servicio
   - Calendario con disponibilidad
   - Formulario de datos
   - Confirmación
5. **Animaciones**:
   - Fade-in al hacer scroll (IntersectionObserver)
   - Hover effects en tarjetas
   - Transiciones de página

### User Interactions

- Click en "Reservar Turno" → scroll a sección turnos
- Click en imagen gallery → lightbox
- Submit form → validation + success message
- Scroll → navbar opacity change

### Data Handling

- No backend (static site)
- Formulario con client-side validation
- Datos simulados para galería y precios

### Edge Cases

- Form validation: campos requeridos, email válido
- Galería vacía: mensaje fallback
- Mobile: touch gestures en gallery

## 4. Acceptance Criteria

- [ ] Site carga sin errores
- [ ] Responsive en todos los breakpoints
- [ ] Navegación funciona correctamente
- [ ] Galería muestra imágenes con lightbox
- [ ] Filtros de galería funcionan
- [ ] Formulario de turnos valida y muestra confirmación
- [ ] Animaciones suaves sin lag
- [ ] Colores y tipografía según spec
- [ ] Imágenes placeholder cargan correctamente

## 5. Technical Stack

- **Framework**: Astro 4.x
- **Styling**: CSS con variables custom
- **Package manager**: pnpm
- **Fonts**: Google Fonts (Playfair Display, Lato)
- **Icons**: Lucide icons (via CDN)
- **Images**: Picsum Photos (placeholder)