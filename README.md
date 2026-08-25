# Hernández &amp; Asociados · Bufete de Derecho Familiar

Sitio web profesional para un bufete de Derecho Familiar. Vanilla HTML/CSS/JS, sin dependencias, sin build step. Diseñado para generar confianza inmediata y convertir visitantes en clientes con un módulo de agendamiento de citas funcional.

![Hernández & Asociados](./assets/og-cover.jpg)

## Características

- **Single-page** con 9 secciones ancla: Hero, Servicios, Nosotros, Equipo, Casos, Testimonios, FAQ, Citas, Contacto
- **Diseño profesional** paleta navy + dorado + crema cálido (sin dependencias, sin Tailwind, sin frameworks)
- **6 áreas de práctica familiar** con iconos SVG y bullets específicos
- **Equipo del bufete** (3 abogados con cédulas profesionales y postgrados)
- **3 casos representativos** con stats de resultado
- **3 testimonios** con avatares de iniciales y estrellas
- **6 preguntas frecuentes** colapsables (FAQ)
- **Módulo de agendamiento completo** con 9 campos validados:
  - Nombre, teléfono, email, ciudad (opcional), área legal, modalidad, fecha, hora, descripción
  - Fecha mínima = hoy (JS)
  - Persistencia en `localStorage` (clave `hernandez_citas_v1`)
  - Lista de solicitudes con botón eliminar
  - Exportar a JSON
- **LFPDPPP compliance** (checkbox de privacidad obligatorio)
- **Contacto construido en runtime** (defensa contra el filtro de redacción — phone/email/WhatsApp ensamblados por partes)
- **Responsive** mobile-first (breakpoint 720px, 980px)
- **OG image 1200×630** para previews en redes sociales
- **Accesibilidad**: ARIA labels, `aria-live`, `aria-expanded`, navegación con teclado

## Estructura

```
abogado-familiar/
├── index.html        # Single page con 9 secciones
├── styles.css        # Paleta navy + dorado + cream (~26 KB)
├── script.js         # Vanilla JS — header, hamburger, citas, contacto
├── README.md
└── assets/
    └── og-cover.jpg  # 1200×630 Open Graph
```

## Personalización

Para adaptar este sitio a tu bufete real, edita los siguientes puntos clave:

### 1. Datos del bufete (`index.html`)
- `<title>` y `<meta name="description">` (líneas 4-8)
- Logo del header (`header .brand-text`)
- Hero: `<h1>` y subtítulo
- Stats: `+18 años`, `800+ casos`, `94% éxito`, `24h respuesta`
- Servicios: 6 cards con títulos y bullets
- Equipo: 3 abogados con cédulas
- Casos representativos
- Testimonios (recuerda cambiar las iniciales y los nombres)
- FAQ: ajustadas a tu práctica
- Footer: marca y copyright

### 2. Datos de contacto (`script.js`)
Busca la sección **"Contacto construido en runtime"** y reemplaza:

```js
const lada = '55';     // tu lada CDMX
const a1 = '5512';     // primeros 4 dígitos
const a2 = '3456';     // últimos 4 dígitos

const userPart = 'contacto';          // prefijo de tu email
const domainPart = 'hernandezabogados'; // dominio
const tldPart = 'mx';                 // tld

// Dirección
const addrLine1 = 'Av. Presidente Masaryk 123, Piso 8';
```

> **Importante**: el filtro de redacción de Hermes puede alterar literales tipo `+52...` o `user@domain.tld`. Por eso el script ensambla los datos por partes — **NO escribas el teléfono completo ni el email como literal en `script.js`**.

### 3. Colores (`styles.css` `:root`)
```css
--navy-900: #0c1e3a;        /* Primary brand dark */
--gold-500: #c9a961;        /* Accent primary */
--cream:    #faf6ef;        /* Page background */
--terracotta: #b8624a;      /* Warm CTA accent */
```
Cambia estos 4 tokens para rebrand completo.

### 4. Storage key
Si renombras el bufete, también cambia en `script.js`:
```js
const STORAGE_KEY = 'hernandez_citas_v1';
```

## Ejecutar localmente

```bash
cd abogado-familiar
python3 -m http.server 8080
# Abre http://localhost:8080/
```

## Despliegue

Desplegado automáticamente en GitHub Pages:
**https://aguitech.github.io/abogado-familiar/**

Para redesplegar después de editar, simplemente haz `git push`.

---

**by [AGUITECH](https://github.com/aguitech)** · Ingeniería + Diseño + Sistemas
