# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Static website for Bell Studio (masajes terapéuticos y entrenamiento, Argentina), served by GitHub Pages at `bellstudio.com.ar` (see `CNAME`). The site content and the docs are in Spanish (Argentine); keep user-facing text and commit messages in Spanish.

There is **no build system, package manager, linter or test suite**. Every page is a hand-written, self-contained HTML file with inline `<style>` and `<script>`. To preview, open the file in a browser or serve the folder (`python3 -m http.server`). Work happens directly on `main` (the owner's instruction); changes pushed to it are published directly by GitHub Pages.

## Files

- `index.html` – landing page (hero, services, about, contact). Multilanguage via `data-i18n` attributes plus an inline translations object and a language switcher. When adding visible text, add it to every language.
- `turnero.html` – the appointment booking flow (multi-step form, ~1300 lines). All logic is inline.
- `PENDIENTES_TURNERO.md` – detailed handoff notes on how the turnero works and the prioritized to-do list (read it before touching booking logic).
- `apps-script/Codigo.gs` – copia del Apps Script (v2; la versión 9 de la implementación, del 25/12/2026, agrega escaneos de QR y la columna L "origen"; **hasta que el dueño la publique, lo publicado es la versión 8 del 5/11/2026**): candado, validación, anti-bots, pre-reservas que vencen a las 24 h, y lectura de horarios desde la planilla. No se despliega desde acá: hay que pegarlo a mano en el proyecto de Apps Script y publicarlo como *nueva versión* de la implementación existente. Mantener esta copia igual a la publicada.
- `ADMIN_HORARIOS.md` – cómo cambiar horarios, fines de semana libres y feriados desde la planilla (sin tocar código).
- `SEO_Y_SEGURIDAD.md` – what SEO/security work exists and the owner's manual to-do list.
- `PENDIENTES.md` – step-by-step task list written for a browser agent (Claude in Chrome): Google Business Profile, Analytics, Search Console. `MARCA_Y_CRECIMIENTO.md` – brand and growth plan (público, tono, contenido, lo que NO hay que hacer): leerlo antes de escribir textos de marketing o redes. Business data (address, hours, phone, prices) lives in `PENDIENTES.md` ("Datos del negocio"); keep it in sync with `index.html` and `turnero.html`. Si dos `.md` se contradicen, manda el código publicado y la sección con fecha más reciente.
- `q.html` – puerta de entrada de los QR impresos por zona (`q.html?z=<zona>`): anota el escaneo en el Apps Script (`GET ?action=scan`) y redirige a `turnero.html` con UTM (`utm_source=tarjeta&utm_medium=qr&utm_content=<zona>`). `noindex`, fuera de `sitemap.xml`. **No cambiar su nombre ni su parámetro `z`: hay tarjetas impresas que apuntan ahí.** Las tarjetas se generan fuera del repo, en `Bell Studio Manager\QR Publicitario\`.
- `robots.txt`, `sitemap.xml` – update `sitemap.xml` when adding pages.
- `automation_plan.md` – aspirational plan (n8n + Supabase + WhatsApp); **not implemented**. The real backend is the Google Apps Script described below.
- `img/` – static images.

## Turnero architecture (`turnero.html`)

There is no own server. The page talks to a **Google Apps Script web app** (`GOOGLE_SCRIPT_URL`) attached to a Google Sheet. The Apps Script lives in the Google account (proyecto "Agendar y enviar comprobantes de turno de Bell Studio", planilla "Reservas Bell Studio"); `apps-script/Codigo.gs` es su copia. Los cambios se hacen allá y se vuelven a publicar como *nueva versión de la implementación existente* (una implementación nueva cambia la URL y rompe la página).

- `GET ?action=scan&z=<zona>&r=<0|1>` → anota un escaneo de QR en la pestaña "Escaneos" (lo llama `q.html`; tope `MAX_SCANS_PER_HOUR`). La reserva (`POST`) lleva `origin` (UTM de la visita, `visitOrigin` en el turnero), que se guarda en la columna L.
- `GET` → lista de turnos ocupados, un texto por turno (`7/11/2026|08:30|sesion90`: fecha, hora, código de servicio). `GET ?action=schedule` → horarios de atención en JSON (`weekly` y `exceptions`, en minutos desde las 00:00). `parseBookedDate`/`parseBookedTime`/`buildOccupancy` siguen aceptando los formatos viejos y **fallan cerrado** (no ofrecen turnos) ante un formato desconocido o si los horarios no se pueden leer.
- `POST` → creates the booking (sheet row + emails to owner and client), sent as plain text (no custom headers) so the JSON response (`{ok, reason}`) is readable; if the response can't be read, availability is re-fetched to detect whether the booking landed. Client-side abuse guards: honeypot `#website`, `MIN_FILL_SECONDS`, `MAX_BOOKINGS_PER_DAY` via localStorage — these are bypassable; real enforcement belongs in the Apps Script. Availability is re-fetched on day selection, tab focus, and right before confirming (`AVAILABILITY_MAX_AGE_MS`).
- Superposición: `isSlotTaken` usa la duración del servicio elegido y la duración real de cada turno tomado (`SERVICE_MINUTES`); los turnos viejos sin servicio se asumen de `BOOKED_SLOT_MINUTES` (90).
- All dates/times are interpreted in Buenos Aires time (`STUDIO_TZ`, fixed `-03:00` offset), regardless of the visitor's timezone.
- Analytics (`G-ZBFBKDN4E0`, cuenta del estudio): después de `rememberBooking()` —es decir, solo cuando el servidor aceptó la reserva— se envía `gtag('event', 'generate_lead', { currency: 'ARS', value: <precio del servicio>, service: <código> })`, envuelto en `try` para que la medición nunca frene una reserva. Nunca mandar a Analytics nombre, email, teléfono ni comentarios.

Los horarios de atención **ya no están en el código**: salen de la planilla (pestañas `Horario semanal` y `Excepciones`, ver `ADMIN_HORARIOS.md`). Un turno puede empezar cada 30 minutos y tiene que terminar dentro del tramo. Constantes que quedan arriba del script: `SERVICE_MINUTES`, `MIN_NOTICE_MINUTES`, `BOOKED_SLOT_MINUTES`. Los feriados ya no se cargan en el código: se agregan en `Excepciones`. El horario de verano 2027 (enero impares, febrero pares, 10–22) lo carga `cargarHorarioVerano2027()`; la pregunta frecuente de horarios de `index.html` lo anuncia hasta el 28/2/2027.

`index.html` links to `turnero.html` from several "Reservar/Agendar Turno" buttons, so keep that filename.

## Security / SEO conventions

- Both pages set a CSP via `<meta>` (GitHub Pages can't set headers). Any new external script/style/image/connect host must be added to that meta in every page or it will be blocked.
- La dirección se publica **sin piso ni departamento** ("Combate de los Pozos 1680"), por pedido del dueño (29/11/2026).
- Font Awesome se carga con SRI: al cambiar de versión hay que actualizar el hash en las dos páginas, o no se ve ningún ícono.
- Never put user-supplied text into `innerHTML`; use `textContent`.
- `index.html` carries JSON-LD (business + FAQ); keep the FAQ markup and JSON-LD in sync.

## Regla de trabajo

Después de **cada cambio** (código del sitio, Apps Script, estructura de la planilla, horarios, textos de negocio) hay que actualizar los `.md` que lo describen: como mínimo `CLAUDE.md`, `PENDIENTES_TURNERO.md`, `SEO_Y_SEGURIDAD.md` y, si cambian datos del negocio, `PENDIENTES.md`; y dejar `apps-script/Codigo.gs` igual a lo publicado. Es una instrucción permanente del dueño.
