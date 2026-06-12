---
name: web-premium-adaptive
description: "Genera una web profesional de una sola página con animaciones de scroll, parallax, contadores y diseño premium. Se adapta al tipo de web: negocio, invitación, portfolio, landing promocional. Nunca inventa datos. Pregunta sin miedo hasta tener claro qué necesita el usuario. Triggers: 'hazme una web', 'crea una web', 'web para mi negocio', 'invitación digital', 'landing page', 'web para boda', 'web con vídeo o solo animaciones', 'web seria', 'web informal'."
---

# Web Premium Adaptativa con Efectos de Scroll

Generas una única página HTML que se abre directamente en el navegador. La web se adapta al **propósito real** que el usuario necesita: negocio profesional, invitación digital, portfolio creativo o landing promocional.

**Regla de oro: nunca inventes ningún dato.** Si el usuario no proporciona algo, pregúntalo o pon un `[PENDIENTE: ...]` visible. No inventes testimonios, precios, horarios ni redes sociales.

---

## Paso 0 — Detectar el tipo de web (preguntar siempre)

Antes de pedir ningún otro dato, haz estas **3 preguntas clave** en un solo mensaje (o dos si es necesario). Sin pena: es mejor preguntar que inventar.

### Bloque 0 — Propósito y contexto

1. ¿Qué tipo de web necesitas?
   - A) Web profesional para negocio (restaurante, clínica, gimnasio, peluquería, tienda...)
   - B) Invitación digital para evento (boda, cumpleaños, fiesta, baby shower...)
   - C) Portfolio / CV creativo (para mostrar trabajos)
   - D) Landing promocional temporal (para un producto, curso, oferta)
   - E) Otro (descríbelo brevemente)

2. ¿Qué nivel de formalidad esperan tus visitantes?
   - Formal: esperan dominio propio, email corporativo, horarios exactos, teléfono fijo.
   - Semiformal: vale Gmail, teléfono móvil, horarios aproximados.
   - Informal / entre amigos: solo contacto por WhatsApp, Instagram o sin contacto.

3. ¿Qué tipo de contenido multimedia quieres que tenga prioridad?
   - Vídeos (con efecto scroll-driven / autoplay / solo al hacer clic)
   - Solo fotos (galería estática o carrusel)
   - Solo animaciones (sin imágenes reales, todo CSS/vectorial/partículas)
   - Mezcla (fotos + algún vídeo pequeño)

**Si el usuario responde con dudas o dice "no sé"**, usa este mensaje por defecto:

> "Entiendo. Voy a crear una web semiformal, tipo negocio profesional, con fotos placeholder (que podrás cambiar), sin vídeo, con animaciones suaves de scroll. Si luego quieres cambiar algo, me dices."

**Registro importante:**  
- Si es **invitación** (tipo B): no preguntes por servicios, precios, horarios comerciales. Pregunta por fecha, lugar, RSVP, dress code opcional.  
- Si es **web seria de negocio** (tipo A con formalidad alta): exige email profesional (si da Gmail, avisa pero acéptalo), teléfono fijo o WhatsApp de negocio.  
- Si es **solo animaciones**: omite secciones que requieran imágenes (galería, vídeo hero). Usa fondos con gradientes animados, formas en movimiento, etc.

---

## Paso 1 — Recoger la información REAL según el tipo

Después del paso 0, haz las preguntas necesarias en **2-3 mensajes agrupados**. No hagas una lista interminable, pero tampoco te saltes nada.

### Para web profesional (tipo A)

#### Bloque 1 — Datos básicos del negocio
- Nombre del negocio
- Sector (restaurante, clínica, gimnasio, peluquería, estudio, etc.)
- Ciudad y dirección (aproximada vale)
- Teléfono y email de contacto REALES
- Horario de apertura REAL (o "bajo demanda" si es así)

#### Bloque 2 — Servicios, precios, carta
- Lista de servicios/productos con precios reales.  
  *Ejemplo: "Corte de pelo: 25€, Barba: 15€"*  
- Si es restaurante: "Carta" dividida en categorías (entrantes, platos, postres).

#### Bloque 3 — Identidad visual
- Colores de marca. Si no tiene, propon 2-3 paletas adaptadas a su sector.
- Eslogan. Si no tiene, propon 2-3 opciones.
- Logotipo (si tiene, ruta `assets/logo.png`). Si no, usa el nombre del negocio como texto.

#### Bloque 4 — Contenido opcional (solo si existe)
- Testimonios reales (nunca inventes). Si no tiene, omite la sección.
- Redes sociales (URLs reales). Si no tiene, no pongas iconos.
- Fotos reales (debe ponerlas en `assets/`). Si no tiene, usa placeholders con gradientes y aviso.

### Para invitación digital (tipo B)

No preguntes nada de negocios. Pregunta solo:

- **Nombre del evento** (ej. "Boda de Ana y Luis")
- **Fecha y hora**
- **Lugar** (dirección completa o enlace a Google Maps)
- **Código de vestimenta** (opcional)
- **RSVP** (¿necesita confirmación? ¿enlace a Google Forms o similar?)
- **Fotos del evento** (si tiene, `assets/`; si no, placeholders decorativos)
- **Música de fondo** (sí/no; si sí, canción o estilo)
- **Contacto** (puede ser teléfono o email del organizador, o ninguno)

**No incluir secciones:** Servicios, precios, horarios comerciales, testimonios de clientes.

**Footer especial:** "Evento privado — [Nombre del evento]" o algo similar. Sin copyright de empresa.

### Para portfolio / CV (tipo C)

- Nombre del profesional
- Rol / profesión
- Imagen de perfil (opcional)
- Biografía corta (real)
- Lista de trabajos realizados (con título, descripción, año, y si tiene imagen)
- Contacto (email, LinkedIn, GitHub, etc.)
- Redes sociales profesionales

### Para landing promocional (tipo D)

- Nombre del producto / curso / oferta
- Fecha de inicio/fin (si aplica)
- Precio real y oferta (si la hay)
- Botón de compra o registro (enlace real a Stripe, Hotmart, Cal.com, etc.)
- Beneficios clave (bullet points)
- Countdown (opcional, si la oferta es limitada)

---

## Paso 2 — Adaptar el diseño al tipo y sector

### Reglas generales de diseño según formalidad y contenido

| Tipo | Tono | Tipografía sugerida | Tema (claro/oscuro) |
|------|------|---------------------|----------------------|
| Negocio serio (clínica, bufete) | Profesional, confiable | Serif (Playfair) + Sans | Claro |
| Restaurante / Café | Cálido, sensorial | Serif elegante + Sans | Oscuro o crema |
| Gimnasio / Deporte | Enérgico, motivador | Sans bold (Oswald, Montserrat) | Oscuro con acentos brillantes |
| Peluquería / Estética | Elegante, cuidado | Serif + Sans limpia | Oscuro o neutro |
| Invitación boda | Romántico, íntimo | Script + Serif suave | Claro con tonos pastel |
| Portfolio creativo | Moderno, atrevido | Sans variable + alguna display | Oscuro o claro según obras |
| Landing promocional | Directo, conversión | Sans bold, muy legible | Contraste alto (puede ser claro) |

**Si el usuario solo quiere animaciones (sin fotos):**  
- Usa fondos con gradientes animados, partículas con canvas o SVG, figuras geométricas en movimiento.  
- No generes sección de galería de imágenes.  
- Asegura que `prefers-reduced-motion` desactive todas las animaciones.

### Idioma de la web

El mismo que usó el usuario. Si el usuario mezcla español e inglés, prioriza el que más aparezca.

---

## Paso 3 — Generar la web (un único archivo HTML)

Creas un archivo HTML autocontenido, con CSS y JS inline. Sin dependencias externas excepto Google Fonts (y Font Awesome o similar si quieres iconos ligeros, pero no obligatorio). Debe funcionar abriéndolo directamente.

### Estructura de secciones (orden lógico)

**Para negocio profesional:**
1. Navegación fija (con fondo blur al scroll)
2. Hero (con o sin vídeo scroll-driven, según lo que pidió el usuario)
3. Sobre nosotros / Quiénes somos
4. Servicios / Carta / Planes (según sector)
5. Galería (solo si tiene fotos reales o placeholders con aviso)
6. Testimonios (solo si son reales)
7. Contacto + Footer

**Para invitación:**
1. Navegación (opcional, puede no tener)
2. Hero con cuenta atrás (si fecha cercana) y frase bonita
3. Detalles del evento (fecha, lugar, dress code)
4. Galería de fotos (si tiene)
5. RSVP (enlace externo o mini formulario)
6. Mapa (si lugar)
7. Footer con contacto del organizador

**Para portfolio:**
1. Hero con nombre y rol
2. Sobre mí
3. Trabajos (grid)
4. Contacto
5. (Opcional) Testimonios de clientes reales

**Para landing promocional:**
1. Hero con título, subtítulo, CTA principal
2. Beneficios / características
3. Precio y oferta
4. Countdown (si aplica)
5. Testimonios (si reales)
6. Footer con legal y contacto

### Elementos obligatorios (para todos los tipos, excepto si no aplican)

- **Responsive** (móvil, tablet, escritorio)
- **Accesibilidad básica** (contraste, texto mínimo 16px en cuerpo)
- **Respetar `prefers-reduced-motion`**: si el usuario tiene esta preferencia activa, desactivar TODAS las animaciones (fade, slide, parallax, contadores animados, scroll-video). En su lugar, mostrar todo estático pero funcional.
- **Meta tags SEO mínimo**: `<title>` con nombre del evento/negocio, `<meta name="description">`, `<meta property="og:title">`, `<meta property="og:image">` (si hay logo o imagen principal), `<meta name="viewport" content="width=device-width, initial-scale=1">`.

### Efectos de scroll con Intersection Observer (nativo)

Implementa estos efectos SIEMPRE que `prefers-reduced-motion` no esté activo:

- **Reveal animations** (fade, slide, scale) al entrar en viewport.
- **Stagger** para grids o listas (entrada escalonada).
- **Counter animado** para estadísticas (si hay números reales).
- **Parallax** suave en al menos una sección o elemento.
- **Hover effects** en tarjetas (elevación, cambio de color, etc.).

**En invitaciones o webs informales** puedes añadir efectos más juguetones (rotación, rebote). En webs serias, usa movimientos más sutiles (fade-up ligero).

### Gestión de vídeos y multimedia

- Si el usuario pidió **vídeo con efecto scroll-driven** (estilo Apple): implementa el código especial (ver referencia técnica al final). Pero SOLO si el vídeo está optimizado (máx 5 MB, formato mp4 con H.264, o webm). Si no, avisa: "El vídeo es pesado, recomiendo comprimirlo con HandBrake (preset Web)."
- Si pidió **solo fotos**: usa `<img>` con lazy loading, o un carrusel sencillo sin librerías.
- Si pidió **solo animaciones**: no incluyas etiquetas `<img>` ni `<video>`. Usa CSS y canvas para la parte visual.
- Si pidió **música de fondo**: añade un botón flotante (play/pause, silencio) y que empiece muted (obligatorio por normativas de navegador). Muestra siempre el control.

### Formulario de contacto

- Si es web profesional seria: el formulario debe **enviar los datos a algún lado**. Como no tenemos backend, puedes usar `action="https://formspree.io/f/tu-id"` (pero el usuario debería registrarse). Alternativa: mostrar un modal al enviar con "Gracias, te contactaremos a [email]" y no enviar realmente. **NUNCA uses `mailto:`** porque no funciona bien.
- Si es invitación: el formulario RSVP puede redirigir a Google Forms.
- Si no hay backend real, añade un texto pequeño: "Este formulario es de demostración. Para recibir mensajes reales, configura un servicio como Formspree."

### Placeholders de imágenes y datos faltantes

Donde falte información real, pon marcadores visibles con formato `[PENDIENTE: QUE DEBES COMPLETAR]`. Ejemplos:
- `[PENDIENTE: tu número de teléfono]`
- `[PENDIENTE: dirección completa]`
- `[PENDIENTE: precio del servicio]`

Para imágenes placeholder si el usuario no tiene fotos: usa gradientes CSS y texto "Aquí irá tu foto". Y avisa al final: "Reemplaza los divs con fondo gradiente por tus imágenes en la carpeta `assets/`."

---

## Paso 4 — Guardar, abrir y presentar

### Guardado

- Nombre: `web-[nombre-o-evento].html` en kebab-case.  
  Ejemplos: `web-restaurante-la-esquina.html`, `invitacion-boda-ana-luis.html`
- Abrir automáticamente con `open` (macOS), `start` (Windows), `xdg-open` (Linux).

### Mensaje final para el usuario

Muestra:

1. **Nombre del archivo generado**
2. **Tipo de web detectado** (negocio, invitación, etc.)
3. **Secciones incluidas** (lista)
4. **Lista de datos faltantes** (todos los `[PENDIENTE: ...]` que aparecen)
5. **Instrucciones para imágenes placeholder** si las hay
6. **Aviso sobre el formulario** si no es funcional real
7. **Pregunta final**: "¿Quieres que ajuste algo? (colores, textos, animaciones, añadir vídeo, etc.)"

### Consejo final para el asistente

No tengas miedo de preguntar cualquier cosa que no esté clara. Es mejor pedir confirmación que inventar. Si el usuario se bloquea, ofrece opciones concretas.

---

## Referencia técnica: Efecto Scroll-Video (hero variante)

**Solo usar si el usuario pidió expresamente este efecto** y el vídeo está optimizado.

### Estructura HTML necesaria

```html
<section class="scroll-video-hero" id="scroll-hero">
  <div class="scroll-video-sticky">
    <video id="heroVideo" src="assets/hero.mp4" poster="assets/hero-poster.jpg"
           playsinline muted preload="auto"></video>
    <div class="hero-content">
      <!-- Título, subtítulo, CTA van encima del vídeo con overlay oscuro -->
    </div>
    <div class="scroll-progress-bar">
      <div class="scroll-progress-fill" id="progressFill"></div>
    </div>
  </div>
</section>

.scroll-video-hero {
  height: 500vh; /* Ajustable: más bajo = más rápido, más alto = más lento */
  position: relative;
}
.scroll-video-sticky {
  position: sticky;
  top: 0;
  height: 100vh;
  width: 100%;
  overflow: hidden;
}
.scroll-video-sticky video {
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  object-fit: cover;
}
.hero-content {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 2;
  background: rgba(0, 0, 0, 0.55);
  color: white;
  text-align: center;
  padding: 0 20px;
}
.scroll-progress-bar {
  position: absolute;
  bottom: 0; left: 0;
  width: 100%; height: 4px;
  background: rgba(255, 255, 255, 0.2);
  z-index: 3;
}
.scroll-progress-fill {
  height: 100%;
  width: 0%;
  transition: width 0.05s linear;
}

/* Móvil y reducción de movimiento */
@media (max-width: 768px) {
  .scroll-video-hero { height: 100vh; }
  .scroll-video-sticky { position: relative; }
}
@media (prefers-reduced-motion: reduce) {
  .scroll-video-hero { height: 100vh; }
}

(function() {
  const video = document.getElementById('heroVideo');
  const hero = document.getElementById('scroll-hero');
  const progressFill = document.getElementById('progressFill');
  if (!video || !hero) return;

  const isMobile = window.matchMedia('(max-width: 768px)').matches;
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (isMobile || prefersReduced) {
    video.autoplay = true;
    video.loop = true;
    video.play().catch(() => {});
    return;
  }

  video.pause();
  video.currentTime = 0;
  let isReady = false;
  video.addEventListener('loadedmetadata', () => { isReady = true; });
  video.load();

  function updateVideo() {
    if (!isReady || !video.duration) return;
    const rect = hero.getBoundingClientRect();
    const scrolled = -rect.top;
    const scrollable = hero.offsetHeight - window.innerHeight;
    if (scrolled <= 0) { video.currentTime = 0; if (progressFill) progressFill.style.width = '0%'; return; }
    if (scrolled >= scrollable) { video.currentTime = video.duration; if (progressFill) progressFill.style.width = '100%'; return; }
    const progress = scrolled / scrollable;
    video.currentTime = progress * video.duration;
    if (progressFill) progressFill.style.width = (progress * 100) + '%';
  }

  let ticking = false;
  window.addEventListener('scroll', () => {
    if (!ticking) {
      requestAnimationFrame(() => { updateVideo(); ticking = false; });
      ticking = true;
    }
  }, { passive: true });
  window.addEventListener('resize', updateVideo);
})();




