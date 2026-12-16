# design.md — Sistema de diseño
## Consultorio Odontológico y Laboratorio Dental Camilo Castrillón L. · Envigado, Antioquia

> Fuente única de verdad para la UI de la landing. Todo valor visual del código (`css/styles.css`) sale de este documento. Si algo no está aquí, no se usa.

Generado con la skill **ui-ux-pro-max** a partir de:
- **Producto:** Dental Practice / Medical Clinic → patrón *Trust & Authority + Conversion*.
- **Estilo:** *Soft UI Evolution* + *Minimalism* + *Accessible & Ethical* (WCAG AA mínimo, AAA en texto principal).
- **Paleta base:** "Dental Practice" (Fresh blue + Smile yellow), ajustada para cumplir contraste.
- **Tipografía:** pareja "Medical Clean" (Figtree + Noto Sans).
- **Anti‑patrones a evitar (de la skill):** degradados morados/rosados "tipo IA", neones, animaciones pesadas, interfaz desactualizada, flujo de contacto confuso, servicios escondidos.

---

## 1. Principios

1. **Clínico y limpio:** mucho blanco, una sola familia de azules, sin decoración innecesaria.
2. **Confianza antes que impacto:** datos reales (direcciones, teléfono), lenguaje claro, nada de cifras o testimonios inventados.
3. **Una acción principal:** escribir por WhatsApp al **300 592 1766**. Siempre visible, siempre a un toque.
4. **Dos sedes, cero confusión:** el consultorio (atención a pacientes) y el laboratorio (fabricación de prótesis) se distinguen por etiqueta, icono y color de acento.
5. **Accesible por defecto:** pensado también para adultos mayores (pacientes típicos de prótesis): texto grande, alto contraste, objetivos táctiles amplios.

---

## 2. Color (HEX)

### 2.1 Marca
| Token | HEX | Uso | Contraste sobre #FFFFFF |
|---|---|---|---|
| `--color-primary-900` | `#0C4A6E` | Títulos, fondo del footer | 9.9:1 ✅ AAA |
| `--color-primary-700` | `#0369A1` | Botones primarios, enlaces, iconos activos | 5.9:1 ✅ AA |
| `--color-primary-600` | `#0284C7` | Hover de enlaces (solo texto ≥ 18px bold) | 4.1:1 ⚠️ solo texto grande |
| `--color-primary-500` | `#0EA5E9` | Acento decorativo (líneas, puntos, ilustración). **Nunca texto.** | 2.8:1 ❌ |
| `--color-primary-100` | `#E0F2FE` | Fondo de chips, fondo de iconos | — |
| `--color-primary-50`  | `#F0F9FF` | Fondo de secciones alternas | — |

### 2.2 Acento "sonrisa"
| Token | HEX | Uso |
|---|---|---|
| `--color-accent-400` | `#FBBF24` | Detalles decorativos (estrella, subrayado del hero). **Nunca texto sobre blanco.** |
| `--color-accent-100` | `#FEF3C7` | Fondo del distintivo "Laboratorio propio" |
| `--color-accent-800` | `#92400E` | Texto sobre `#FEF3C7` (6.4:1 ✅) |

### 2.3 Sedes (diferenciación)
| Sede | Acento | Fondo de etiqueta | Texto de etiqueta |
|---|---|---|---|
| Consultorio odontológico | `#0369A1` | `#E0F2FE` | `#0C4A6E` |
| Laboratorio dental | `#0F766E` | `#CCFBF1` | `#134E4A` |

### 2.4 WhatsApp / CTA de contacto
| Token | HEX | Uso |
|---|---|---|
| `--color-wa` | `#15803D` | Fondo de botones de WhatsApp (texto blanco 5.0:1 ✅). Se usa en lugar del verde de marca `#25D366` porque éste no alcanza contraste con texto blanco. |
| `--color-wa-hover` | `#166534` | Hover / active |

### 2.5 Neutros
| Token | HEX | Uso |
|---|---|---|
| `--color-text` | `#0F172A` | Texto de cuerpo (17.9:1) |
| `--color-text-muted` | `#475569` | Texto secundario (7.6:1). **Mínimo permitido** para texto. |
| `--color-border` | `#E2E8F0` | Bordes de tarjetas, divisores |
| `--color-border-strong` | `#CBD5E1` | Bordes de inputs / FAQ |
| `--color-surface` | `#FFFFFF` | Tarjetas, botones claros, header y menú móvil |
| `--color-page-bg` | `#F0F7FC` | **Fondo general de la página** (azul claro clínico). Contraste sobre él: texto `#0F172A` 16.6:1, secundario `#475569` 7.1:1, enlaces `#0369A1` 5.4:1 |
| `--color-band` | `rgba(255,255,255,.4)` | Franjas alternas (`.section-alt`) y degradado del hero sobre el fondo azul claro; deja ver la marca de agua |
| `--color-bg-alt` | `#F8FAFC` | Relleno de las fotos mientras cargan |

### 2.5b Fondo y marca de agua del logotipo
- `body` usa `--color-page-bg`. Las tarjetas siguen blancas (`--color-surface`) para separarse del fondo.
- Marca de agua: `img/Logo Marca de agua.png` (2048×2048, 5.8 MB) **no se enlaza**. El original trae un halo gris semitransparente que, con más opacidad, ensucia el fondo. Se usa la copia `img/Logo Marca de agua-800-azul.png` (800×800, ~83 KB): solo los trazos azules del logotipo, recoloreados a `#0369A1` (`--color-primary-700`), sin halo y con fondo transparente.
- Se pinta con `body::before`: `position: fixed; inset: 0; z-index: -1`, centrada, `background-size: min(92vw, 820px)`, `opacity: var(--watermark-opacity)` y `pointer-events: none`. Al ser fija y del tamaño de la ventana no genera scroll horizontal.
- **Ajuste final: `--watermark-opacity: .12`** (rango permitido 0.08–0.14). Por debajo de 0.08 casi no se ve; por encima de 0.14 compite con el texto.
- Contraste en el peor caso (texto sobre un trazo sólido de la marca, fondo resultante ≈ `#D4E6F1`): texto `#0F172A` ≈ 14:1, secundario `#475569` ≈ 6:1, enlaces `#0369A1` ≈ 4.5:1. Todo cumple AA.
- `--color-band` bajó a `.4` para que las franjas alternas y el degradado del hero no la "laven".
- Es decorativa: no lleva `alt` ni texto, nunca va por encima del contenido y las tarjetas blancas la tapan. Solo se ve en los fondos de sección (azul claro y franjas `--color-band`). Las secciones de fondo oscuro (CTA final, footer) la cubren.
- No poner fondos opacos a ancho completo en nuevas secciones: usar `--color-page-bg` (transparente) o `--color-band`.

### 2.6 Estados
| Token | HEX |
|---|---|
| `--color-focus` | `#0EA5E9` (anillo de foco, 3px + offset 2px) |
| `--color-success` | `#15803D` |
| `--color-error` | `#B91C1C` |

**Reglas de color**
- Prohibido usar `#94A3B8` o más claro para texto.
- Prohibido usar degradados morado/rosa o neón.
- Único degradado permitido: `linear-gradient(180deg, #F0F9FF 0%, #FFFFFF 100%)` en el fondo del hero.
- El color nunca es el único indicador: las sedes llevan etiqueta de texto + icono.

---

## 3. Tipografía (Google Fonts)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Figtree:wght@500;600;700;800&family=Noto+Sans:wght@400;500;600&display=swap" rel="stylesheet">
```

| Rol | Familia | Pesos |
|---|---|---|
| Títulos, botones, navegación | **Figtree**, sans-serif | 600, 700, 800 |
| Cuerpo, formularios, FAQ | **Noto Sans**, sans-serif | 400, 500, 600 |

### 3.1 Escala (fluida con `clamp`)
| Token | Tamaño | Line-height | Peso | Uso |
|---|---|---|---|---|
| `--fs-display` | `clamp(2.25rem, 1.6rem + 3vw, 3.5rem)` (36→56px) | 1.1 | 800 | H1 del hero |
| `--fs-h2` | `clamp(1.75rem, 1.4rem + 1.6vw, 2.5rem)` (28→40px) | 1.2 | 700 | Títulos de sección |
| `--fs-h3` | `clamp(1.25rem, 1.15rem + .5vw, 1.5rem)` (20→24px) | 1.3 | 700 | Títulos de tarjeta |
| `--fs-lead` | `clamp(1.0625rem, 1rem + .4vw, 1.25rem)` (17→20px) | 1.6 | 400 | Párrafo de entrada |
| `--fs-body` | `1.0625rem` (17px) | 1.65 | 400 | Cuerpo |
| `--fs-small` | `0.9375rem` (15px) | 1.5 | 500 | Metadatos, etiquetas |
| `--fs-eyebrow` | `0.8125rem` (13px), `letter-spacing: .08em`, MAYÚSCULAS | 1.4 | 700 | Antetítulo de sección |

**Reglas tipográficas**
- Cuerpo nunca menor a 16px (15px solo en etiquetas cortas).
- Ancho máximo de párrafo: `65ch`.
- Máximo 2 familias. Sin cursivas decorativas.
- `letter-spacing: -0.02em` en H1 y H2.

---

## 4. Espaciado (base 4px)

| Token | Valor |
|---|---|
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-5` | 24px |
| `--space-6` | 32px |
| `--space-7` | 48px |
| `--space-8` | 64px |
| `--space-9` | 96px |

- Padding vertical de sección: `clamp(64px, 8vw, 112px)` (`--section-y`).
- Contenedor: `max-width: 1200px`, padding lateral `clamp(16px, 4vw, 32px)`. **Un solo ancho de contenedor en todo el sitio.**
- Gap de grillas de tarjetas: `--space-5` (24px) móvil / `--space-6` (32px) escritorio.
- Padding interno de tarjeta: `--space-6` (32px); en móvil `--space-5`.
- Solo se permiten valores de la escala. Nada de `13px`, `22px`, etc.

---

## 5. Bordes (border-radius)

| Token | Valor | Uso |
|---|---|---|
| `--radius-sm` | 8px | Inputs, chips pequeños, iconos |
| `--radius-md` | 12px | Botones, ítems de FAQ |
| `--radius-lg` | 16px | Tarjetas de servicio |
| `--radius-xl` | 24px | Tarjetas de sede, bloque CTA, panel del hero |
| `--radius-full` | 9999px | Etiquetas / badges, botón flotante de WhatsApp |

- Bordes de 1px `--color-border`. Nunca bordes de más de 2px salvo el anillo de foco.

---

## 6. Sombras (Soft UI)

| Token | Valor | Uso |
|---|---|---|
| `--shadow-xs` | `0 1px 2px rgba(15, 23, 42, .06)` | Botones secundarios, header en reposo |
| `--shadow-sm` | `0 2px 4px rgba(15, 23, 42, .04), 0 4px 12px rgba(15, 23, 42, .06)` | Tarjetas en reposo |
| `--shadow-md` | `0 4px 8px rgba(15, 23, 42, .05), 0 12px 28px rgba(12, 74, 110, .10)` | Tarjetas en hover, header con scroll |
| `--shadow-lg` | `0 8px 16px rgba(15, 23, 42, .06), 0 24px 48px rgba(12, 74, 110, .14)` | Panel del hero, botón flotante |

- Sombras siempre tintadas con azul de marca o slate. Nunca negro puro.
- Sin sombras internas (inset) ni neumorfismo puro.

---

## 7. Movimiento

| Token | Valor |
|---|---|
| `--ease` | `cubic-bezier(.2, .7, .2, 1)` |
| `--dur-fast` | 150ms (press, color) |
| `--dur-base` | 220ms (hover, sombras) |
| `--dur-slow` | 300ms (menú móvil, FAQ) |

- Animar solo `transform`, `opacity`, `color`, `background-color`, `box-shadow`.
- Hover de tarjetas: `translateY(-2px)` + `--shadow-md`. **Nunca `scale`** (desplaza el layout).
- Aparición al hacer scroll: `opacity 0→1` + `translateY(12px→0)`, una sola vez.
- `@media (prefers-reduced-motion: reduce)` desactiva todas las transiciones y animaciones.

---

## 8. Componentes

### Botones
| Variante | Fondo | Texto | Borde | Hover |
|---|---|---|---|---|
| WhatsApp (primario) | `#15803D` | `#FFFFFF` | — | `#166534` |
| Primario | `#0369A1` | `#FFFFFF` | — | `#0C4A6E` |
| Secundario | `#FFFFFF` | `#0C4A6E` | 1px `#CBD5E1` | fondo `#F0F9FF`, borde `#0369A1` |
| Claro (`.btn-light`, solo sobre `#0C4A6E`) | `#FFFFFF` | `#0C4A6E` | — | fondo `#F0F9FF` |

- Altura mínima **48px**, padding `12px 24px`, `--radius-md`, Figtree 700 16px.
- Icono SVG 20px a la izquierda, gap 8px.
- Todo botón de WhatsApp lleva el icono oficial de WhatsApp (Simple Icons) + texto. Nunca solo icono, salvo el flotante, que lleva `aria-label`.

### Header / navegación
- Fijo (`position: sticky; top: 0`), fondo `rgba(255,255,255,.92)` con `backdrop-filter: blur(12px)`, altura 72px.
- Sombra `--shadow-md` solo después de 8px de scroll.
- Entre 1024 y 1199px el subtítulo de la marca se oculta y los enlaces se compactan para que el menú (5 enlaces + botón) quepa en una línea.
- El botón del menú es **"Agendar cita"** (Primario, icono `#i-calendar`) y lleva a la sección `#agendar`. No se agregan más enlaces al menú: no caben en una línea a 1024px.
- Móvil y tablet (< 1024px): botón hamburguesa 48×48 con `aria-expanded` y `aria-controls`; el menú se abre como panel a ancho completo.
- Enlace de "saltar al contenido" como primer elemento enfocable.

### Tarjetas de servicio
- Fondo blanco, borde 1px `--color-border`, `--radius-lg`, `--shadow-sm`.
- Icono en cuadro de 48px con fondo `--color-primary-100` y trazo `--color-primary-700`, `--radius-sm`.
- Lista de tratamientos con viñetas de check SVG.

### Tratamientos destacados (con imágenes)
- Orden fijo: **Microdiseño de sonrisa → Coronas → Implantes dentales → Prótesis dentales**; después, "Más tratamientos" en tarjetas de servicio (Odontología general, Ortodoncia, Ajustes y reparaciones).
- Índice de chips sobre la sección (enlaces internos, `--radius-full`, alto mínimo 44px).
- Cada tratamiento es un bloque `article` con `--radius-xl`, borde 1px y `--shadow-sm` (sin hover: no es clicable). Contiene: badge de área, H3, descripción, lista con checks y **botón de WhatsApp con mensaje prellenado propio del tratamiento**.
- **Regla de imágenes: exactamente 2 por procedimiento**, tomadas de `img/Imagenes <tratamiento>/`. Rutas relativas codificadas (`%20`, `%C3%B1`).
- Marco `aspect-ratio: 16 / 9` (`--ratio-photo`) + `object-fit: cover`, `--radius-md`, borde 1px. Las fotos de antes/después ya son 16:9, así que sus rótulos no se recortan.
- En la web se sirven copias optimizadas junto al original: `<nombre>-800.jpg` y `<nombre>-1600.jpg` (JPEG calidad 78; si el original mide menos de 1600px de ancho, la copia grande es `<nombre>-1200.jpg` y el `srcset` usa `1200w`; nunca se amplía) con `srcset` y `sizes="(min-width: 1200px) 536px, (min-width: 640px) 46vw, 92vw"`. El logo usa `-320.jpg` (header) y `-640.jpg` (footer). Los `.jpeg` originales no se enlazan.
- Siempre `width`/`height` proporcionales al archivo, `loading="lazy"`, `decoding="async"`, `alt` que describa el antes y el después, y `figcaption` corto.
- Escritorio (≥ 900px): texto en dos columnas y galería de 2 imágenes debajo. Móvil: todo en una columna (galería en 2 columnas desde 640px).
- Ortodoncia (brackets) no lleva imágenes hasta que exista `img/Imagenes Brackets/`.
- Imágenes asignadas (no cambiar sin actualizar esta lista):

| Tratamiento | Imagen 1 | Imagen 2 |
|---|---|---|
| Microdiseño de sonrisa | `Diseño de sonrisa 1` | `Diseño de sonrisa 2` |
| Coronas | `Coronas 1` | `Coronas 2` |
| Implantes dentales | `Implantes 1` | `Implantes 2` |
| Prótesis dentales | `Imagen Protesis Dentales 1` (prótesis total superior en mano enguantada; 1411×1126) | `Imagen Protesis Dentales 17` (vista lateral; vertical 1200×1600) |

- Las dos fotos de Prótesis no tienen rótulos. La 17 es vertical: en el marco 16:9 se recorta por arriba y por abajo (centrada), y la dentadura sigue visible. Ambas usan copias `-800`/`-1200`.

### Logotipo
- Archivo: `img/Logo Laboratorio Dental.jpeg` (1254×1254, fondo negro). Token `--color-logo-bg: #000000` para su marco.
- Header: solo el isotipo (diente) en un cuadro de 48×48, `--radius-md`, recortado ampliando la imagen dentro de un marco con `overflow: hidden` (nunca se deforma). El nombre va en texto al lado.
- Footer: logotipo completo en marco 16:9, máx. 320px de ancho, `--radius-lg`, borde 1px `rgba(224,242,254,.2)` sobre `--color-primary-900`.

### Agenda en línea (Google Calendar)
- Enlace oficial de reserva: **`https://calendar.app.google/rJ7uBzjooPkoN4bj8`**. Abre la página de citas "Agenda Consultorio Dental" de Google Calendar. Siempre con `target="_blank" rel="noopener"` y aviso `sr-only` "en Google Calendar (abre en una pestaña nueva)". No se incrusta en un `iframe`.
- Horario configurado en el calendario (confirmado por el consultorio): **lunes a viernes de 9:00 a. m. a 6:00 p. m. y sábados de 9:00 a. m. a 2:00 p. m., hora de Colombia**. Formato de hora: `9:00 a. m. – 6:00 p. m.`, con el rango en una sola línea (`white-space: nowrap`).
- Sección `#agendar` entre Sedes y Medios de pago, fondo blanco. Contiene una tarjeta `.booking` (`--radius-xl`, borde 1px más borde superior de 4px `--color-primary-700`, `--shadow-md`):
  - Columna de texto: eyebrow "Agenda en línea", H2, intro (las citas se atienden en el consultorio, Transversal 34F sur # 31-25), 3 pasos numerados (círculos de 32px `--color-primary-100` / `--color-primary-900`) y dos botones grandes: **"Reservar cita en línea"** (Primario, abre el calendario) y **"Agendar por WhatsApp"** (mensaje "Hola, quisiera ayuda para agendar una cita."). Debajo, una nota corta para dudas o atención asistida.
  - Panel `.booking-hours` (`--color-primary-900`, texto `--color-primary-100`, `--radius-lg`): icono `#i-clock` en cuadro de 56px `--color-primary-700`, H3 "Horario de citas", lista `dl` con los dos rangos y la nota "Hora de Colombia".
  - Móvil: una columna y botones a ancho completo. Desde 900px: dos columnas (1.5fr / 1fr).
- Qué abre la agenda:

| Lugar | Botón | Destino |
|---|---|---|
| Menú (header) | "Agendar cita" (Primario) | `#agendar` |
| Hero | "Agendar cita en línea" (Primario) + WhatsApp | `#agendar` |
| Tarjeta del consultorio (Sedes) | "Agendar cita" (Primario) | Google Calendar |
| Sección `#agendar` | "Reservar cita en línea" | Google Calendar |
| FAQ "¿Cómo agendo una cita?" | enlace en el texto, con el horario | Google Calendar |
| CTA final | "Agendar en línea" (Claro) + WhatsApp + Llamar | Google Calendar |
| Footer | horario bajo la dirección del consultorio + enlace "Agendar en línea"; "Agendar" en la navegación del pie | Google Calendar / `#agendar` |

- WhatsApp se mantiene siempre al lado como atención asistida (botón flotante incluido). El CTA final va siempre apilado (texto arriba, sus 3 botones debajo) para que el título no se comprima.

### Medios de pago
- Sección `#pagos` entre Agenda en línea y Preguntas frecuentes, con fondo `section-alt`; enlace "Pagos" en el menú y en el pie.
- Exactamente 4 medios, en este orden: **Efectivo, Transferencia, Tarjeta de crédito, Sistecrédito**. No se nombran bancos, billeteras (Nequi, Bancolombia…) ni franquicias de tarjeta hasta que estén confirmados; tampoco tasas, plazos ni recargos.
- Cada medio es un `li.pay-card`: fondo blanco, borde 1px `--color-border`, `--radius-lg`, `--shadow-sm`, sin hover (no es clicable). Contiene un emblema, un H3 (1.125rem) y una nota de una frase en `--color-text-muted`.
- Emblema (`.pay-emblem`): cuadro de 56×56px, `--radius-lg`, icono SVG en línea estilo Lucide de 28px, con `aria-hidden="true"`. **No se usan logos de marcas de terceros** (tampoco el de Sistecrédito): el nombre va en el texto.

| Medio | Icono | Fondo | Trazo |
|---|---|---|---|
| Efectivo | `#i-cash` (billete) | `#CCFBF1` | `#134E4A` |
| Transferencia | `#i-transfer` (flechas opuestas) | `#E0F2FE` | `#0C4A6E` |
| Tarjeta de crédito | `#i-card` (tarjeta) | `#FEF3C7` | `#92400E` |
| Sistecrédito | `#i-installments` (calendario con check: pago a cuotas) | `#0C4A6E` | `#FFFFFF` |

- Grilla: 1 columna en móvil (emblema a la izquierda del texto), 2 columnas desde 640px y 4 desde 1200px (emblema arriba del texto).
- Cierra con un bloque `.pay-cta` (`--radius-xl`) con una pregunta y un botón de WhatsApp con el mensaje "Hola, quisiera información sobre los medios de pago."

### Tarjetas de sede
- `--radius-xl`, borde superior de 4px con el acento de la sede.
- Etiqueta (badge) con nombre del tipo de sede, dirección, qué se hace ahí, botón "Cómo llegar" (Google Maps) + botón de WhatsApp.

### FAQ
- `<details>/<summary>` nativo (accesible sin JS). Ítem con `--radius-md`, borde 1px `--color-border-strong`.
- Icono "+" que rota 45° al abrir.

### Botón flotante de WhatsApp
- 60×60px, `--radius-full`, `--shadow-lg`, `bottom: 20px; right: 20px`, `z-index: 40`.

### Escala de z-index
`10` contenido elevado · `30` header · `40` botón flotante · `50` menú móvil.

---

## 9. Iconografía
- SVG en línea, estilo **Lucide** (trazo 2px, `stroke-linecap: round`, viewBox 24×24).
- Tamaños: 20px (en botones), 24px (en tarjetas), 28px (destacados).
- **Prohibido usar emojis como iconos.**
- Logo de WhatsApp: ruta oficial de Simple Icons.

---

## 10. Layout y responsive
- Mobile‑first. Breakpoints: `640px`, `900px`, `1200px`. Probar en 375, 768, 1024 y 1440px.
- Grillas: servicios 1 → 3 columnas; sedes 1 → 2 columnas; FAQ en una columna de máx. 800px.
- Sin scroll horizontal en ningún ancho.
- `scroll-margin-top: 88px` en secciones (compensa el header fijo).

---

## 11. Reglas estrictas de UI (obligatorias)

1. Contraste mínimo 4.5:1 en todo texto; 7:1 en el cuerpo principal.
2. Objetivos táctiles ≥ 44×44px (botones de la web: 48px).
3. `:focus-visible` con anillo de 3px `#0EA5E9` y `outline-offset: 2px` en todo elemento interactivo. Nunca `outline: none` sin reemplazo.
4. `cursor: pointer` en todo lo clicable.
5. Un único H1 por página; jerarquía H2 → H3 sin saltos.
6. HTML semántico: `header`, `nav`, `main`, `section` con `aria-labelledby`, `footer`, `address`.
7. Iconos decorativos con `aria-hidden="true"`; botones de solo icono con `aria-label`.
8. Enlaces externos (WhatsApp, Maps) con `target="_blank" rel="noopener"` y aviso para lectores de pantalla.
9. Teléfono siempre clicable (`tel:+573005921766`) y WhatsApp siempre como `https://wa.me/573005921766` con mensaje prellenado.
10. Datos de contacto idénticos en todo el sitio:
    - Consultorio odontológico: **Transversal 34F sur # 31-25, Envigado, Antioquia**
    - Laboratorio dental: **Diagonal 30 # 35 sur 19, Barrio La Sebastiana, Envigado, Antioquia**
    - Celular / WhatsApp: **300 592 1766**
11. No inventar testimonios, cifras, precios, horarios ni títulos profesionales. Lo que no esté confirmado se remite a WhatsApp. El único horario confirmado es el de la agenda en línea (ver "Agenda en línea").
12. Sin emojis, sin carruseles automáticos, sin popups al entrar.
13. Tiempo de transición 150–300ms; nada por encima de 500ms.
14. Sitio funcional sin JavaScript (JS solo mejora: menú móvil, sombra del header, animaciones de entrada, año del footer).
15. Usar solo tokens de este documento: nada de colores, tamaños, radios o sombras "sueltos" en el CSS.

---

## 12. Checklist previo a publicar
- [ ] Sin emojis como iconos; todos los iconos SVG del mismo set.
- [ ] Hover sin desplazamiento de layout.
- [ ] Foco visible navegando solo con teclado.
- [ ] Contraste verificado (texto ≥ 4.5:1).
- [ ] Responsive en 375 / 768 / 1024 / 1440px, sin scroll horizontal.
- [ ] Contenido no queda oculto bajo el header fijo.
- [ ] `prefers-reduced-motion` respetado.
- [ ] Direcciones y número revisados contra la sección 11.10.
