# SEO y seguridad: qué se hizo y qué falta hacer vos

## Lo que ya está en el código (3/11/2026)

**SEO (`index.html`, `robots.txt`, `sitemap.xml`)**
- Título, descripción y H1 con la búsqueda real: "masajes en Parque Patricios" + Barracas, Pompeya, San Cristóbal y Constitución.
- Datos estructurados (JSON-LD): negocio local con `areaServed` por barrio y preguntas frecuentes (pueden aparecer como resultado enriquecido en Google).
- Secciones nuevas con texto indexable: "Masajes en Parque Patricios y barrios cercanos" y "Preguntas frecuentes".
- `robots.txt` + `sitemap.xml`, canonical, Open Graph / Twitter, dimensiones de imágenes, link de LinkedIn roto eliminado.

**Seguridad**
- `turnero.html` / `index.html`: política de contenido (CSP) por meta, `referrer`, SRI en Font Awesome, `rel="noopener"` en links externos.
- `turnero.html`: campo trampa anti-bot, tiempo mínimo de llenado, máximo 2 reservas por navegador cada 24 h, `maxlength` en los campos, y ahora **lee la respuesta** del servidor (si el horario ya estaba tomado vuelve al paso 2).
- `apps-script/Codigo.gs`: plantilla de backend endurecido (ver abajo). **Publicado y activo desde el 5/11/2026 (Apps Script v8): las protecciones del servidor ya están en producción.**

**Medición (11/11/2026)**
- Analytics `G-ZBFBKDN4E0` (cuenta del estudio) en las dos páginas.
- `turnero.html` envía el evento `generate_lead` cuando el servidor acepta una reserva (`currency: 'ARS'`, `value` = precio del servicio, `service` = código del servicio). No viaja ningún dato personal. Marcado como evento clave en Analytics el 11/11/2026.
- CSP comprobada en el sitio publicado: las dos páginas llegan a Google Analytics sin errores de "Content Security Policy".

## Cambios del 25/12/2026
- Nueva página `q.html` (destino de los QR de las tarjetas): `noindex, nofollow`, fuera de `sitemap.xml`, con CSP propia (`default-src 'none'`; solo se conecta a `script.google.com` y `script.googleusercontent.com`). No carga Analytics: la visita se mide en el turnero, que recibe los UTM.
- El escaneo no guarda IP ni datos personales: zona, fecha y hora, y si el teléfono ya había escaneado (marca `bs_qr` en `localStorage`). El Apps Script limita los escaneos anotados a `MAX_SCANS_PER_HOUR` y limpia la zona (solo `a-z`, `0-9` y `-`).
- `origin` (UTM de la visita) viaja con la reserva; nunca se manda a Analytics junto con datos personales.

## Cambios del 29/11/2026
- El sitio (texto, preguntas frecuentes, datos estructurados) y los eventos de calendario del turnero publican solo "Combate de los Pozos 1680", sin piso ni departamento.
- Se corrigió el hash SRI de Font Awesome 6.4.0 en `index.html` y `turnero.html`: el anterior no coincidía, el navegador bloqueaba la hoja de estilos y no se veía ningún ícono. Si se cambia la versión, hay que actualizar también el hash.

## Lo que tenés que hacer vos (en orden de impacto)

1. ✅ **HECHO (5/11/2026): `apps-script/Codigo.gs` publicado** como nueva versión de la implementación existente (v8). Activos: candado anti-simultáneas, validación de día/hora/servicio, tope por hora, tope de pre-reservas por persona, pre-reservas sin seña que vencen a las 24 h, horarios leídos de la planilla (pestañas "Horario semanal" y "Excepciones", ver ADMIN_HORARIOS.md) y columnas nuevas J (servicio) y K (estado: pendiente/confirmado/cancelado) en "Hoja 1".
2. **La planilla**: dejala privada (solo vos), con verificación en 2 pasos en tu cuenta de Google. No la compartas con "cualquiera con el enlace". El Apps Script debe estar como *Ejecutar como: yo* / *Acceso: cualquier persona* (es lo que necesita el turnero), pero el GET solo devuelve fecha/hora/servicio, sin datos personales.
3. ✅ **HECHO (5/11/2026): Google Search Console**: bellstudio.com.ar verificado con la cuenta del estudio, `sitemap.xml` enviado e indexación pedida para la home y el turnero.
4. **Perfil de Empresa en Google (Google Business Profile)**: es lo que más pesa para "masajes cerca de mí / Parque Patricios". El perfil ya existe en la cuenta del estudio pero **falta verificarlo** (por video: guía en `VIDEO_VERIFICACION_GOOGLE.md`). La dirección (Combate de los Pozos 1680, sin piso ni departamento desde el 29/11/2026) ya está en el sitio y en los datos estructurados; el paso a paso está en `PENDIENTES.md` (Tema 1), pensado para que lo ejecute un agente en Chrome.
5. **Reseñas y menciones**: pedir reseñas en Google a cada cliente; vincular Instagram y el sitio entre sí.
6. **Opcional, más fuerte contra bots**: agregar Cloudflare Turnstile (gratis) al formulario; requiere crear una clave en Cloudflare y verificarla en el Apps Script.
7. **Dominio**: en GitHub (Settings → Pages) activar "Enforce HTTPS"; y cuenta de GitHub con 2FA.

## Cosas a revisar
- Los pendientes de Google Maps, Analytics y Search Console están en `PENDIENTES.md`; el plan de marca en `MARCA_Y_CRECIMIENTO.md`.
- ✅ Resuelto el 5/11/2026: los precios de la home y del turnero coinciden (Express $45.000).
- Las secciones nuevas (zonas, preguntas) están solo en español; los 4 idiomas siguen cubriendo el resto de la home.
- ✅ Resuelto el 11/11/2026: la CSP se probó en el sitio publicado y no bloquea a Google Analytics. Si se agrega otro servicio externo (mapa, Instagram embebido, etc.), hay que sumar su dominio a la CSP de cada página.
