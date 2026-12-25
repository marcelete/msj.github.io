# PENDIENTES — Instrucciones para un agente (Claude en Chrome)

## Novedades al 11/11/2026

- [x] `turnero.html` envía el evento **`generate_lead`** a Analytics cada vez que el servidor acepta una reserva. Parámetros: `currency: 'ARS'`, `value` = precio del servicio elegido (no la seña) y `service` = código del servicio (`sesion60`, `sesion90`, `sesion120`, `4manos`, `entrenamiento`). No se manda ningún dato personal. Probado en local con el servidor simulado: con reserva aceptada sale el evento; con reserva rechazada (`taken`) no sale.
- [x] CSP comprobada en el sitio publicado (11/11/2026): `index.html` y `turnero.html` llegan a `www.google-analytics.com` sin errores de "Content Security Policy".
- [x] Precios: `index.html` y `turnero.html` coinciden desde el 5/11/2026 (ver la fila "Precios" de la tabla).
- [x] **Analytics: `generate_lead` marcado como evento clave** (11/11/2026, propiedad bellstudio.com.ar de la cuenta bellizia.wellness.studio@gmail.com). Dónde: Administrar → Visualización de datos → Eventos → "Crear evento" → nombre `generate_lead`, "Marcar como evento clave" activado, "Crear con código". Sin valor predeterminado (usa el `value` que manda el turnero) y recuento "Una vez por evento". Ya figura en la pestaña "Eventos clave".
- [ ] Opcional: Administrar → Definiciones personalizadas → crear la dimensión personalizada `service` (ámbito: evento) para ver qué servicio se reserva más.
- [x] El flujo de datos "Bell Studio web" (G-ZBFBKDN4E0) recibe tráfico (11/11/2026). La propiedad vieja de marcebellizia@gmail.com (G-EM5K1XNP3L) ya no recibe datos, como era de esperar.
- [ ] Comprobar en Analytics → Tiempo real que el evento aparece con la próxima reserva real (no hace falta hacer una reserva de prueba).

## Novedades al 5/11/2026

- [x] Search Console: sitio https://bellstudio.com.ar/ agregado y verificado con la cuenta bellizia.wellness.studio@gmail.com (etiqueta meta google-site-verification en index.html: NO borrarla) y sitemap.xml enviado.
- [x] Analytics movido a la cuenta bellizia.wellness.studio@gmail.com (5/11/2026): cuenta "Bell Studio", propiedad bellstudio.com.ar, ID de medición G-ZBFBKDN4E0 ya puesto en index.html y turnero.html. La propiedad vieja (G-EM5K1XNP3L, de marcebellizia@gmail.com) queda sin uso. Verificar en 24–48 h que lleguen datos.
- [x] Search Console: se pidió la indexación de la home y de turnero.html.
- [x] Analytics: marcar la reserva enviada del turnero como evento clave. → Hecho el 11/11/2026 (ver Novedades al 11/11/2026).
- [ ] Pendiente decidir: pasar la planilla/Apps Script (hoy en marcebellizia@gmail.com) a la cuenta del estudio; por ahora se dejan donde están.
- [ ] Crear la cuenta de Instagram del negocio (el sitio enlaza instagram.com/bell.studio.arg: confirmar que exista y sea del negocio).
- [ ] Agregar Google Analytics a la cuenta de Instagram (vincular la medición del perfil/enlace de Instagram con la propiedad de Analytics, por ejemplo con enlaces con UTM en la bio).
- [ ] Google Business Profile: verificación por video. Guía para filmar en VIDEO_VERIFICACION_GOOGLE.md; recordatorio en el calendario de marcebellizia@gmail.com para el sábado 7/11/2026 a las 11:00. Decisión (5/11): intentar primero con la dirección visible (el perfil ya existe sin verificar en la cuenta del estudio); si Google rechaza el video, pasar a negocio de servicios con dirección oculta y zona de servicio. Después: actualizar horarios en el perfil.

Este archivo es una lista de tareas **para que las ejecute un agente de IA que maneja el navegador** (la extensión *Claude in Chrome*) con la sesión de Google del dueño ya abierta. También sirve como checklist para hacerlas a mano.

> Los pendientes del código del turnero están aparte, en `PENDIENTES_TURNERO.md`. El plan de marca y crecimiento está en `MARCA_Y_CRECIMIENTO.md`. Lo hecho en SEO y seguridad está en `SEO_Y_SEGURIDAD.md`.

## Reglas para el agente (leer primero)

1. **El dueño es quien inicia sesión.** Nunca pidas, leas ni escribas contraseñas, códigos de verificación en 2 pasos ni datos de tarjetas. Si aparece un login, un captcha o un código, pausá y pedile al dueño que lo resuelva en su pantalla.
2. **Detenete y preguntá antes de:** pagar o activar cualquier cosa con costo (Google Ads, upgrades), aceptar términos legales en nombre del dueño, borrar o fusionar perfiles/propiedades existentes, publicar contenido que no figure en este archivo, o responder reseñas.
3. **No inventes datos.** Usá solo los datos de la sección "Datos del negocio". Si falta uno (por ejemplo precios definitivos), preguntá.
4. **Verificá y mostrá evidencia.** Al terminar cada tarea, describí qué quedó configurado (URLs, capturas de pantalla o textos visibles) y marcá el `[ ]` correspondiente en tu informe al dueño.
5. **Prometer "primero en Google Maps" es imposible:** el orden lo decide Google según relevancia, distancia y prominencia. Este plan maximiza esas tres cosas de forma honesta y gratuita. No uses técnicas prohibidas (nombre con palabras clave agregadas, reseñas falsas o compradas, direcciones falsas, varios perfiles para el mismo local): Google suspende el perfil.

## Datos del negocio (fuente de verdad)

| Campo | Valor |
|---|---|
| Nombre | **Bell Studio** (exactamente así, sin agregar palabras clave) |
| Responsable | Marcelo Bellizia — Profesor Superior de Educación Física y Masoterapeuta |
| Dirección | Combate de los Pozos 1680 — entre Av. Brasil y Av. Juan de Garay — Ciudad Autónoma de Buenos Aires, Argentina |
| Barrio | Parque Patricios (limítrofe con Constitución, San Cristóbal, Nueva Pompeya y Barracas) |
| Teléfono / WhatsApp | +54 9 11 6511-8935 |
| Sitio web | https://bellstudio.com.ar/ |
| Reservas (link de turnos) | https://bellstudio.com.ar/turnero.html |
| Instagram | https://instagram.com/bell.studio.arg |
| Atención | **Solo con turno previo.** **Verano 2027:** en enero, los días impares, y en febrero, los días pares, de 10:00 a 22:00; el resto, cerrado (cargado en "Excepciones" con `cargarHorarioVerano2027()`; anunciado en las preguntas frecuentes de `index.html`; falta cargarlo en Google Business Profile como horario especial). Resto del año: Lunes 10:00–11:30 y 20:00–24:00; miércoles 18:30–24:00; martes y jueves cerrado; fines de semana libres y feriados según la planilla (fin de semana común: vie 18:30–24, sáb y dom 8–24, lun 8–11:30; fin de semana largo/feriado: 8–24). Fuente de verdad: pestañas "Horario semanal" y "Excepciones" de la planilla (ver ADMIN_HORARIOS.md). index.html ya actualizado el 5/11/2026 (horarios y precio Express $45.000). **Pendiente: actualizar estos horarios en Google Business Profile.** |
| Categoría principal | Masajista / Terapeuta de masajes (en inglés: *Massage therapist*) |
| Categorías secundarias | Servicio de masajes, Entrenador personal, Centro de bienestar (usar solo las que Google ofrezca en la lista) |
| Servicios | Masaje Express 60 min · Masaje Integral 90 min · Inmersión Total 120 min · Masaje a 4 manos 60 min · Entrenamiento personalizado 60 min |
| Precios | Iguales en `index.html` y `turnero.html` desde el 5/11/2026: Express 60 min $45.000 · Integral 90 min $70.000 · Inmersión Total 120 min $90.000 · 4 manos 60 min $100.000 · Entrenamiento 60 min $25.000. La seña es el 50%. ⚠️ Confirmar con el dueño antes de cargarlos en Google o en redes, y antes de comunicar cualquier promoción, pack o voucher (esos precios no están definidos). |
| Descripción corta (≤ 750 caracteres) | "Bell Studio es un estudio de masajes terapéuticos y descontracturantes y entrenamiento personalizado en Parque Patricios, Ciudad de Buenos Aires. Atiende Marcelo Bellizia, Profesor Superior de Educación Física y Masoterapeuta. Cada sesión empieza con una evaluación para tratar contracturas, dolores de espalda, tensión por trabajo de oficina o desgaste deportivo. Atendemos a vecinos de Parque Patricios, Nueva Pompeya, Barracas, San Cristóbal y Constitución. Reservá tu turno online." |
| Fotos disponibles | `img/marcelo.png` del repositorio. El resto (fachada/entrada, interior, camilla, ambiente) las tiene que aportar el dueño. |

---

## TEMA 1 — Aparecer lo más alto posible en Google Maps y anunciarse gratis (Perfil de Empresa de Google)

**Qué es:** el Perfil de Empresa de Google (Google Business Profile, GBP) es la ficha gratuita que aparece en Google Maps y en el panel lateral de la búsqueda. Es la "publicidad gratis" en Maps: no hay que pagar anuncios.

### 1.1 Revisar si ya existe un perfil  `[x]` (5/11/2026: el perfil existe, sin verificar, en la cuenta bellizia.wellness.studio@gmail.com; no crear otro)
1. Con la sesión de Google del dueño, abrir https://business.google.com/ y buscar "Bell Studio".
2. Buscar también en Google Maps "Bell Studio Combate de los Pozos 1680" por si alguien ya creó la ficha.
3. **Si existe una ficha** → no crear otra (duplicar causa suspensión). Reclamarla ("Administrar este perfil") y seguir con 1.3.
4. **Si no existe** → seguir con 1.2.

### 1.2 Crear el perfil  `[ ]`
1. En business.google.com → "Agregar tu empresa". Nombre: **Bell Studio**.
2. Tipo de empresa: la categoría principal de la tabla.
3. Ubicación: **sí, los clientes visitan el local**. Cargar la dirección de la tabla (sin piso ni departamento). Marcar el pin exacto en el mapa sobre Combate de los Pozos 1680.
4. Área de servicio: agregar Parque Patricios, Nueva Pompeya, Barracas, San Cristóbal y Constitución (si Google lo ofrece).
5. Teléfono y sitio web de la tabla.
6. **Verificación:** elegir el método que ofrezca Google (suele ser video o llamada; a veces postal). Si pide video, **detenerse y avisar al dueño**: tiene que mostrar con el celular la calle y la entrada del edificio, el timbre/portero con el nombre o depto B, y el interior donde atiende. El agente no puede hacerlo.

### 1.3 Completar el perfil al 100%  `[ ]`
- Horarios exactos de la tabla (con el día de la semana cerrado donde corresponda) y marcar **"Con cita previa"** / "Solo con cita".
- Descripción: la de la tabla.
- Atributos: elegir los que apliquen y sean ciertos (por ejemplo "Se requiere cita previa").
- Servicios: cargar los cinco con nombre y descripción corta; precios **solo si el dueño los confirmó**.
- Enlace de reservas / cita: https://bellstudio.com.ar/turnero.html
- Redes: agregar el Instagram.
- Fotos: subir `img/marcelo.png` como foto del equipo y pedir al dueño las de fachada, entrada, interior y camilla. Mínimo 10 fotos reales en total, con el tiempo.
- Logo y portada, si el dueño tiene los archivos.

### 1.4 Publicar actividad (anuncio gratuito)  `[ ]`
Con el perfil verificado, crear **3 publicaciones** ("Novedades") con foto real y botón "Reservar" hacia el link de turnos. Proponer los textos al dueño y esperar su OK antes de publicar:
1. Presentación: "Masajes descontracturantes en Parque Patricios — Bell Studio. Reservá tu turno online."
2. Un servicio (Integral 90 min), con qué se trabaja y para quién es.
3. Horarios de atención y cómo reservar.
Repetir una publicación por semana (ver `MARCA_Y_CRECIMIENTO.md`).

### 1.5 Reseñas (el factor que más empuja)  `[ ]`
1. Copiar el **link corto para pedir reseñas** (panel del perfil → "Pedir reseñas") y dárselo al dueño para enviarlo por WhatsApp después de cada sesión.
2. Dejar un texto sugerido para el mensaje: "¡Gracias por venir a Bell Studio! Si te sirvió la sesión, ¿me dejás una reseña? Me ayuda muchísimo: [link]".
3. **No** pedir reseñas a cambio de descuentos y **no** escribir reseñas desde cuentas propias.
4. Preparar (sin enviar) respuestas a cada reseña para que el dueño las apruebe.

### 1.6 Consistencia de datos (NAP)  `[ ]`
Verificar que nombre, dirección y teléfono sean **idénticos** en: Google, `index.html` (pie de página y datos estructurados), Instagram (bio) y cualquier directorio. Reportar diferencias; no editar el sitio desde el navegador (eso lo hace Claude Code en el repositorio).

### 1.7 Directorios gratuitos adicionales  `[ ]`
Crear fichas con los mismos datos en: Bing Places (https://www.bingplaces.com/ — permite importar desde Google), Apple Business Connect (https://businessconnect.apple.com/) y Facebook/Instagram Business (dirección y botón de WhatsApp). Preguntar al dueño antes de crear cuentas nuevas.

### 1.8 Medir resultados  `[ ]`
Anotar al final: estado de verificación, cantidad de fotos, cantidad de reseñas y qué aparece al buscar "masajes parque patricios", "masajes pompeya", "masajes barracas", "masajes san cristóbal" y "masajes constitución" (hacerlo desde una ventana de incógnito). Repetir cada 4 semanas.

**Listo cuando:** el perfil está verificado, completo, con link de reservas, ≥ 10 fotos, 3 publicaciones y el link de reseñas en manos del dueño.

---

## TEMA 2 — Google Analytics (medir visitas y reservas)

**Estado actual (11/11/2026):** ambas páginas (`index.html` y `turnero.html`) cargan la etiqueta de Google (`gtag.js`) con el ID **`G-ZBFBKDN4E0`** (cuenta "Bell Studio" de bellizia.wellness.studio@gmail.com). El ID viejo `G-EM5K1XNP3L` (de marcebellizia@gmail.com) ya no se usa. El turnero envía `generate_lead` al confirmar una reserva y ese evento ya está marcado como evento clave (11/11/2026). El flujo recibe datos. Lo que falta es revisar la configuración de 2.2.

### 2.1 Verificar que recibe datos  `[ ]`
1. Abrir https://analytics.google.com/ con la cuenta **bellizia.wellness.studio@gmail.com** y entrar a la propiedad bellstudio.com.ar con el flujo de datos `G-ZBFBKDN4E0` (Administrar → Flujos de datos).
2. Abrir https://bellstudio.com.ar/ en otra pestaña y comprobar en **Informes → Tiempo real** que aparece 1 usuario activo.
3. Repetir con https://bellstudio.com.ar/turnero.html.

### 2.2 Configuración recomendada  `[ ]`
- Zona horaria: Argentina; moneda: ARS.
- Flujo de datos web → **Medición mejorada** activada (páginas vistas, desplazamientos, clics salientes — incluye el clic a WhatsApp e Instagram —, búsqueda en el sitio).
- Retención de datos de eventos: **14 meses**.
- Excluir tráfico interno (IP del dueño) si la conoce: Administrar → Flujos → Configurar etiqueta → Definir tráfico interno.
- Vincular **Search Console** (Administrar → Vinculación de productos) cuando el sitio esté verificado allí.

### 2.3 Medir las reservas como "evento clave"  `[x]` (11/11/2026; queda confirmar con la primera reserva real)
- ✅ **Código (hecho el 11/11/2026):** en `turnero.html`, dentro del handler de `submit`, justo después de `rememberBooking();` (reserva aceptada por el servidor) se envía `gtag('event', 'generate_lead', { currency: 'ARS', value: <precio del servicio>, service: <código del servicio> })`. No se envían nombre, email, teléfono ni comentarios. Si el servidor rechaza la reserva, o si el envío parece de un bot, el evento no sale.
- ✅ **Analytics (hecho el 11/11/2026):** Administrar → Visualización de datos → Eventos → "Crear evento" → `generate_lead`, con "Marcar como evento clave" activado y "Crear con código". (En esta versión de Analytics ya no hay una pantalla aparte de "Eventos clave": están en una pestaña de "Eventos".)
- [ ] Verificar el evento en Tiempo real con la próxima reserva real. No hace falta una reserva de prueba (si se hace, borrar después la fila de la planilla).

### 2.4 Privacidad  `[ ]`
Avisar al dueño que, como se miden visitas y se guardan datos personales de clientes (nombre, email, teléfono), conviene agregar al sitio una **Política de Privacidad** breve conforme a la Ley 25.326 de Protección de Datos Personales. Proponer el texto; no publicarlo sin su OK.

### 2.5 Primer informe  `[ ]`
A las 2–4 semanas, resumir: usuarios, canales de origen (búsqueda orgánica / Instagram / directo), páginas más vistas, ciudad/país, clics a WhatsApp y reservas (`generate_lead`).

**Listo cuando:** Tiempo real muestra visitas en las dos páginas, la medición mejorada está activa y `generate_lead` figura como evento clave.

---

## TEMA 3 — Search Console (necesario para el SEO y para Analytics)

### 3.1 Verificar el sitio y enviar el sitemap  `[x]` (5/11/2026: propiedad "Prefijo de URL" verificada con la etiqueta HTML en la cuenta bellizia.wellness.studio@gmail.com, sitemap enviado, indexación pedida para la home y turnero.html. Queda el punto 4, revisar Rendimiento)
1. https://search.google.com/search-console → agregar propiedad **Dominio** `bellstudio.com.ar` (la verificación pide un registro DNS TXT: si el dueño no tiene acceso al DNS, usar propiedad "Prefijo de URL" `https://bellstudio.com.ar/` con la etiqueta HTML y avisar a Claude Code para que la agregue al `<head>` de `index.html`).
2. Sitemaps → enviar `https://bellstudio.com.ar/sitemap.xml`.
3. Inspección de URL → "Solicitar indexación" para `https://bellstudio.com.ar/`.
4. A las 2 semanas, revisar Rendimiento: consultas que traen clics y posición promedio para "masajes parque patricios", "masajes pompeya", "masajes barracas", "masajes san cristóbal", "masajes constitución".

**Listo cuando:** la propiedad está verificada, el sitemap figura como "Correcto" y la home fue enviada a indexar.

---

## Registro de avance (completar al terminar cada tarea)

| Tarea | Estado | Fecha | Notas / enlaces |
|---|---|---|---|
| 1.1 Revisar perfil existente | hecho | 5/11/2026 | El perfil existe sin verificar en la cuenta del estudio |
| 1.2 Crear y verificar perfil | en curso | | Falta la verificación por video (guía en VIDEO_VERIFICACION_GOOGLE.md). Confirmar con el dueño si ya la hizo |
| 1.3 Completar perfil | pendiente | | |
| 1.4 Publicaciones | pendiente | | |
| 1.5 Reseñas | pendiente | | |
| 1.6 Consistencia NAP | pendiente | | |
| 1.7 Otros directorios | pendiente | | |
| 2.1–2.2 Analytics verificado y configurado | en curso | 11/11/2026 | G-ZBFBKDN4E0 (cuenta del estudio) recibe tráfico; falta revisar la configuración de 2.2 |
| 2.3 Evento de reserva | hecho | 11/11/2026 | El turnero envía `generate_lead` y está marcado como evento clave; confirmarlo en Tiempo real con la primera reserva real |
| 2.4 Política de privacidad | pendiente | | |
| 3.1 Search Console | hecho | 5/11/2026 | Verificado, sitemap enviado, indexación pedida |
