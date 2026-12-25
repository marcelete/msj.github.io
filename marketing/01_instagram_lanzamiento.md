---
published: false
---

# Kit de lanzamiento de Instagram — Bell Studio

Todo lo de este archivo está listo para copiar. Nada está publicado. Los datos (servicios, precios, horarios, dirección) salen de `index.html` y de `PENDIENTES.md` al 11/11/2026; si cambiás un precio o un horario en el sitio, cambialo también acá.

Donde dice **«COMPLETAR»** falta un dato que solo vos tenés. No lo inventé.

---

## 1. Antes de crear la cuenta

**Una corrección al plan original.** `MARCA_Y_CRECIMIENTO.md` hablaba de "6 a 9 publicaciones fijadas". Instagram solo deja fijar **3** publicaciones arriba del perfil. Por eso este kit trae 9 publicaciones de apertura (la primera grilla completa, 3 filas de 3) y te indica cuáles 3 fijar.

**Orden recomendado:**

1. Crear la cuenta como **cuenta profesional → Empresa** con el mail del estudio (bellizia.wellness.studio@gmail.com), para que quede junto con Google, Analytics y Search Console.
2. Cargar perfil, bio, link y botones (sección 2).
3. Hacer la sesión de fotos y videos (sección 6). Sin fotos reales no conviene lanzar: hoy la única foto real del sitio es `img/marcelo.png`, y la imagen grande de la portada es de banco de imágenes. En Instagram no uses fotos de banco.
4. Subir las 9 publicaciones de apertura en 3 días (3 por día), con la cuenta todavía sin difundir.
5. Subir los destacados (sección 5).
6. Recién ahí avisarles a tus contactos y poner el link en WhatsApp y en Google.

**Fecha objetivo:** grilla completa antes del lunes 30/11/2026, porque el calendario de diciembre (`02_calendario_diciembre_2026.md`) arranca el martes 1/12 con el lanzamiento del voucher.

---

## 2. Perfil

| Campo | Qué poner |
|---|---|
| Usuario | `bell.studio.arg` (es el que ya enlaza el sitio; si no está disponible, avisame porque hay que cambiar el link en `index.html`) |
| Nombre | `Bell Studio · Parque Patricios` (30 caracteres). El nombre es lo que Instagram usa para las búsquedas, por eso conviene que incluya el barrio. |
| Categoría | Masajista (si no aparece, "Salud/belleza") |
| Foto de perfil | Tu foto (la misma de `img/marcelo.png`, recortada al rostro). Todavía no hay logo en archivo, y en un estudio unipersonal una cara genera más confianza que un monograma. Usá la misma foto en WhatsApp Business y en Google. |
| Link | El de la fila "Bio de Instagram" de la tabla de links (sección 3) |
| Botón de acción | "Reservar" o "Reservar ahora" → mismo link. Segundo botón: WhatsApp. |
| Dirección | **Decisión tuya.** El sitio ya publica la dirección completa (Combate de los Pozos 1680, 7° B). Mi propuesta para Instagram es mostrar solo el barrio en la bio y dar la dirección exacta en la publicación "Dónde queda" y al confirmar el turno. |

### Bio (máximo 150 caracteres)

**Opción A, la que recomiendo** (146 caracteres). Pone primero qué hacés y cierra con el diferencial del horario:

```
Masajes descontracturantes con evaluación profesional
📍 Parque Patricios · solo con turno
🌙 Lunes y miércoles hasta la medianoche
👇 Reservá online
```

**Opción B** (144 caracteres). Suma el entrenamiento y tu título:

```
Masajes terapéuticos y entrenamiento 1 a 1
Prof. de Ed. Física y masoterapeuta
📍 Parque Patricios · con turno
🌙 Atiendo hasta las 24 h
👇 Reservá
```

**Opción C** (136 caracteres). Abre con el problema de tu público principal:

```
¿Salís tarde de trabajar? Atiendo hasta la medianoche
Masajes con evaluación profesional
📍 Parque Patricios · con turno
👇 Reservá online
```

En diciembre, mientras dure la campaña, cambiá la última línea por `🎁 Vouchers de regalo: escribime`.

---

## 3. Links con seguimiento (UTM)

Estos links llevan al mismo turnero de siempre. La parte que empieza con `?utm_` le dice a Analytics de dónde vino la visita. Así, cuando alguien reserve, vas a poder ver si llegó desde Instagram, desde WhatsApp o desde Google. Probé que el turnero abre bien con estos agregados.

| Dónde va | Link |
|---|---|
| Bio de Instagram | `https://bellstudio.com.ar/turnero.html?utm_source=instagram&utm_medium=social&utm_campaign=bio` |
| Sticker de link en historias | `https://bellstudio.com.ar/turnero.html?utm_source=instagram&utm_medium=social&utm_campaign=historias` |
| Respuestas de WhatsApp | `https://bellstudio.com.ar/turnero.html?utm_source=whatsapp&utm_medium=chat&utm_campaign=respuestas` |
| Perfil de Google (link de reservas) | `https://bellstudio.com.ar/turnero.html?utm_source=google&utm_medium=organic&utm_campaign=perfil_google` |
| QR en flyers o tarjetas | `https://bellstudio.com.ar/q.html?z=<zona>` (anota el escaneo y abre el turnero con `utm_source=tarjeta&utm_medium=qr&utm_content=<zona>`; ver `Bell Studio Manager\QR Publicitario\`) |

Link directo a tu WhatsApp con el mensaje ya escrito, para usar en publicaciones e historias:

- Consulta general: `https://wa.me/5491165118935?text=Hola%2C%20vengo%20de%20Instagram%20y%20quiero%20hacer%20una%20consulta.`
- Voucher: `https://wa.me/5491165118935?text=Hola%2C%20quiero%20regalar%20un%20voucher%20de%20Bell%20Studio.`

Dónde se ven los resultados: Analytics (cuenta del estudio) → Informes → Adquisición → Adquisición de tráfico. Las reservas figuran como el evento clave `generate_lead`.

---

## 4. Las 9 publicaciones de apertura

**Formato de los carruseles:** 1080 × 1350 px (vertical 4:5). Fondo crema `#FDFCFB`, títulos en *Playfair Display* color tierra `#7A694A`, texto en *Inter* gris oscuro. Poco texto por placa: una idea por placa, letra grande. Dejá el título centrado, porque la grilla del perfil recorta los bordes.

**Hashtags:** pocos y locales. Usá siempre este grupo y no agregues veinte más:
`#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio`

**Orden de subida:** de la 9 a la 1 (la última que subís queda arriba a la izquierda). Así la grilla se lee en el orden de esta lista.

**Las 3 que hay que fijar:** la 1 (presentación), la 4 (servicios y precios) y la 8 (cómo reservar). En diciembre, reemplazá la 1 por la publicación del voucher.

---

### Publicación 1 — Presentación (carrusel, 4 placas) · FIJAR

**Placas:**
1. `Masajes con evaluación profesional` / abajo, más chico: `Parque Patricios · Buenos Aires`
2. `No es un spa.` / `Cada sesión empieza con una evaluación: te pregunto, te mido y recién ahí trabajo.`
3. `Para vos si:` / `· pasás muchas horas sentado` / `· entrenás y te cuesta recuperar` / `· venís arrastrando una contractura`
4. `Lunes y miércoles hasta la medianoche.` / `Reservá online. Link en la bio.`

**Texto:**
```
Hola, soy Marcelo Bellizia, profesor de Educación Física y masoterapeuta. Esto es Bell Studio.

Acá un masaje no arranca en la camilla: arranca con una evaluación. Te pregunto qué te pasa, cómo trabajás, cómo entrenás, y mido lo que haga falta. Con eso armo la sesión. Lo que no se mide no se puede mejorar.

Atiendo en Parque Patricios, solo con turno, los lunes y miércoles hasta la medianoche y algunos fines de semana.

Reservás online desde el link de la bio: elegís servicio, día y horario.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

---

### Publicación 2 — Quién soy (foto tuya, o Reel de 30 segundos hablando a cámara)

**Si es Reel, guion:**
- 0–3 s (gancho, mirando a cámara): "Antes de tocarte la espalda, te voy a hacer preguntas."
- 3–20 s: "Soy Marcelo, profesor de Educación Física y masoterapeuta. Conozco en carne propia los dolores de la oficina y del entrenamiento. Por eso cada sesión empieza con una evaluación: quiero saber qué hacés todo el día antes de decidir cómo trabajarte."
- 20–30 s: "Atiendo en Parque Patricios, con turno. Reservás desde el link de la bio."
- Texto en pantalla: `Marcelo Bellizia · Prof. de Educación Física y masoterapeuta`

**Texto:**
```
Soy Marcelo Bellizia, Profesor Superior de Educación Física y masoterapeuta.

Entiendo desde mi propia experiencia los dolores del trabajo de oficina, el desgaste del deporte y el de la vida cotidiana. Por eso trabajo de una manera: primero evalúo, después trato. Anamnesis, composición corporal y rangos de movimiento, para que la mejora se pueda ver y no solo sentir un rato.

Es un trabajo artesanal con base científica.

Si querés empezar, el link para reservar está en la bio.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

---

### Publicación 3 — Cómo es tu primera sesión (carrusel, 6 placas)

**Placas:**
1. `Tu primera sesión, paso a paso`
2. `1. Charlamos` / `Qué te duele, desde cuándo, cómo trabajás, si entrenás.`
3. `2. Medimos` / `Composición corporal y rangos de movimiento. Queda registrado para comparar más adelante.`
4. `3. Trabajamos` / `Técnicas descontracturantes y estiramientos asistidos, según lo que salió en la evaluación.`
5. `4. Te llevás un plan` / `Qué cuidar en casa y cuándo conviene volver.`
6. `Reservá tu primera sesión` / `Link en la bio.`

**Texto:**
```
Si nunca viniste, esto es lo que pasa cuando llegás.

Primero charlamos: qué te molesta, cómo es tu día, si hacés deporte. Después mido lo que haga falta (composición corporal y rangos de movimiento). Con eso decido cómo trabajar, y recién ahí pasamos a la camilla.

Al terminar te cuento qué encontré y qué te conviene hacer hasta la próxima.

Para una primera vez recomiendo el Masaje Integral de 90 minutos: da tiempo para evaluar y trabajar sin apuro.

Reservás desde el link de la bio.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

> **«COMPLETAR»**: confirmame que la placa 5 es cierta tal como está (si al final de la sesión das indicaciones para casa). Si no lo hacés siempre, la saco.

---

### Publicación 4 — Servicios y precios (carrusel, 6 placas) · FIJAR

**Placas:**
1. `Sesiones y precios` / `Vigentes a noviembre de 2026`
2. `Masaje Express · 60 min · $45.000` / `Una zona puntual: espalda alta o piernas. Para una contractura que no te deja seguir.`
3. `Masaje Integral · 90 min · $70.000` / `El estándar de la casa: descontracturante profundo, estiramientos asistidos y aromaterapia.`
4. `Inmersión Total · 120 min · $90.000` / `Dos horas para trabajar todo el cuerpo en detalle. Para deportistas o épocas de mucho estrés.`
5. `Masaje a 4 manos · 60 min · $100.000` / `Dos terapeutas trabajando en espejo.` · `Entrenamiento personalizado · 60 min · $25.000` / `Clases 1 a 1 de movilidad y fuerza funcional.`
6. `Se reserva online con una seña del 50 %.` / `Link en la bio.`

**Texto:**
```
Estos son los servicios y los precios, sin vueltas.

· Masaje Express, 60 min: $45.000
· Masaje Integral, 90 min: $70.000
· Inmersión Total, 120 min: $90.000
· Masaje a 4 manos, 60 min: $100.000
· Entrenamiento personalizado, 60 min: $25.000

¿No sabés cuál elegir? Si es tu primera vez, el Integral. Si tenés una sola zona cargada y poco tiempo, el Express. Si querés trabajar todo el cuerpo sin mirar el reloj, la Inmersión Total.

El turno se reserva online y se confirma con una seña del 50 % por transferencia.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

Cuando cambies un precio, editá el texto de esta publicación y rehacé las placas. Una publicación fijada con precios viejos genera reclamos.

---

### Publicación 5 — Express, Integral o Inmersión Total: cuál elegir (carrusel, 5 placas)

Esta publicación es la que más ayuda a vender sesiones de 90 y 120 minutos.

**Placas:**
1. `¿60, 90 o 120 minutos?` / `Cómo elegir tu sesión`
2. `60 min · Express` / `Te alcanza si el problema es una sola zona: espalda alta o piernas.`
3. `90 min · Integral` / `Si te duele más de una zona, o si es tu primera vez. Hay tiempo para evaluar, trabajar y estirar.`
4. `120 min · Inmersión Total` / `Cuerpo completo, con detalle. Para quien entrena fuerte o viene de semanas de mucha carga.`
5. `La diferencia entre 90 y 120 minutos son $20.000.` / `Media hora más de trabajo sobre lo que más lo necesita.`

**Texto:**
```
La pregunta que más me hacen: "¿cuánto tiempo necesito?".

Depende de cuántas zonas haya que trabajar. En 60 minutos se resuelve bien una zona puntual. Si la molestia está en el cuello y además en la zona lumbar, 60 minutos quedan cortos: ahí conviene el Integral de 90.

La Inmersión Total son dos horas: cuerpo completo, sin apuro. Es la que eligen quienes entrenan seguido o llegan con mucha tensión acumulada.

Si dudás, escribime por WhatsApp y te digo cuál te conviene según lo que me cuentes.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

---

### Publicación 6 — Hasta la medianoche (imagen única o Reel corto)

**Imagen:** foto del estudio de noche, con luz cálida. Texto encima: `Lunes y miércoles hasta la medianoche`.

**Texto:**
```
¿Salís de trabajar a las 8 o a las 9 de la noche y ya no encontrás turno en ningún lado?

En Bell Studio atiendo los lunes de 20 a 24 y los miércoles de 18:30 a 24. El último Masaje Integral del día empieza a las 22:30.

También abro algunos fines de semana y feriados, de 8 a 24. Las fechas disponibles se ven en el calendario del turnero.

Reservá tu horario desde el link de la bio.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

---

### Publicación 7 — Dónde queda (foto de la entrada o del estudio)

**Texto:**
```
Bell Studio queda en Parque Patricios, en Combate de los Pozos 1680, entre Av. Brasil y Av. Juan de Garay.

Estamos a pocos barrios de Constitución, San Cristóbal, Barracas y Nueva Pompeya.

Se atiende solo con turno. Cuando reservás te llega un mail con los datos, y cualquier duda para llegar me la escribís por WhatsApp.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

> **«COMPLETAR»**, tres datos que la gente pregunta y que no tengo: cómo llegar en transporte público (subte o colectivos cercanos), si hay dónde estacionar, y si querés publicar piso y departamento o darlos recién al confirmar el turno.

---

### Publicación 8 — Cómo reservar (carrusel, 5 placas) · FIJAR

**Placas:**
1. `Cómo reservar tu turno` / `En 3 pasos, desde el celular`
2. `1. Entrá al link de la bio` / `Elegís servicio, día y horario. Ves la disponibilidad real.`
3. `2. Completá tus datos` / `El turno queda pre-reservado por 24 horas.`
4. `3. Transferí la seña del 50 %` / `Me mandás el comprobante por WhatsApp y el turno queda confirmado.`
5. `Importante` / `El turno empieza puntual. La tolerancia es de 15 minutos.`

**Texto:**
```
Reservar lleva dos minutos y se hace todo online.

1. Entrás al link de la bio y elegís servicio, fecha y horario.
2. Completás tus datos. El turno queda pre-reservado.
3. Transferís la seña del 50 % y me mandás el comprobante por WhatsApp. Con eso queda confirmado.

Si la seña no llega dentro de las 24 horas, el horario se libera para otra persona.

El turno empieza puntual y la tolerancia es de 15 minutos: pasado ese tiempo el turno se pierde y la seña no se devuelve.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

---

### Publicación 9 — Preguntas frecuentes (carrusel, 6 placas)

**Placas:**
1. `Preguntas frecuentes`
2. `¿Duele?` / `Un descontracturante trabaja con presión, pero la intensidad la regulamos entre los dos durante la sesión.`
3. `¿Cada cuánto conviene venir?` / `Depende de cada caso. Lo vemos en la evaluación.`
4. `¿Atendés fines de semana?` / `Algunos sí, de 8 a 24. Las fechas se ven en el turnero.`
5. `¿Cómo se paga?` / `Seña del 50 % por transferencia al reservar.` + «COMPLETAR: cómo se paga el resto»
6. `¿Otra duda?` / `Escribime por WhatsApp.`

**Texto:**
```
Junté las preguntas que más me llegan.

Si la tuya no está, escribime por WhatsApp y te respondo. Y si tenés un dolor fuerte, que no cede o que baja por un brazo o una pierna, primero consultá con tu médico: un masaje no reemplaza esa consulta.

#masajesparquepatricios #masajedescontracturante #parquepatricios #masajescaba #bellstudio
```

> **«COMPLETAR»**: cómo se paga el saldo el día de la sesión (efectivo, transferencia, Mercado Pago).

---

### Publicación 10 (cuando exista) — Primera reseña real

No la escribí porque todavía no hay reseñas, y no hay que inventarlas. Cuando llegue la primera reseña en Google, pedile permiso a esa persona y publicala así:

- **Imagen:** captura de la reseña sobre fondo crema.
- **Texto:** `Gracias, [nombre], por tomarte el tiempo de contarlo. Si vos también pasaste por el estudio, tu reseña en Google me ayuda muchísimo: el link está en los destacados.`

---

## 5. Destacados

Las tapas: círculo crema con un ícono simple en color tierra. Nombres de hasta 10 caracteres para que no se corten.

| Destacado | Historias que lleva (en este orden) |
|---|---|
| **Reservar** | 1) `Cómo reservar en 3 pasos` (las placas 2, 3 y 4 de la publicación 8, una por historia). 2) Grabación de pantalla del turnero, 15 segundos, eligiendo día y horario. 3) `Reservá acá` con sticker de link (el de "historias" de la tabla). |
| **Servicios** | Una historia por servicio: nombre, duración, precio y una línea de para quién es. Usá los textos de las placas de la publicación 4. La última, con sticker de link. |
| **1ª vez** | Las placas de la publicación 3, una por historia, y un video de 10 segundos de la zona de evaluación. |
| **Horarios** | 1) `Lunes 10 a 11:30 y 20 a 24` 2) `Miércoles 18:30 a 24` 3) `Algunos fines de semana y feriados, de 8 a 24. Mirá las fechas en el turnero.` Acá también guardás cada semana la historia de "turnos disponibles". |
| **Dónde** | Foto de la entrada, captura del mapa, y los datos de cómo llegar («COMPLETAR», igual que en la publicación 7). |
| **Regalos** | Solo en diciembre. Las historias de la campaña de voucher (`03_campana_voucher_fiestas.md`). Sacalo el 1/1 o dejalo si seguís vendiendo vouchers todo el año. |
| **Reseñas** | Vacío al principio. Sumá cada reseña real que llegue, con permiso. |

---

## 6. Sesión de fotos y videos (una sola, de 60 a 90 minutos)

Con una sesión cubrís la grilla de apertura y buena parte de diciembre. Celular en vertical, con trípode o apoyado, luz cálida, sin flash. Para las tomas de masaje necesitás a alguien que haga de modelo: un amigo o amiga que te dé permiso por escrito (alcanza un WhatsApp) para publicar. No hace falta que se le vea la cara.

**Fotos (verticales):**
- El estudio completo, de día y de noche.
- La camilla preparada.
- La zona donde hacés la evaluación y las mediciones.
- Vos, de frente, sonriendo, con la ropa de trabajo (para "Quién soy").
- Tus manos trabajando cuello, espalda alta y zona lumbar.
- La entrada del edificio.
- Detalles: aceites, toallas, difusor.

**Videos (5 a 10 segundos cada uno, quietos, sin hablar):**
- Manos trabajando trapecio, espalda y piernas (varias tomas).
- Un estiramiento asistido.
- Vos midiendo un rango de movimiento.
- Vos preparando la camilla.
- La ventana o el estudio de noche.
- Vos llegando o abriendo la puerta.

**Videos hablando a cámara (los guiones están en el calendario de diciembre):** grabalos todos seguidos el mismo día, con la misma ropa y el mismo fondo. Es lo que más tiempo ahorra.

Si llegaste a armar la pared de evaluación que tenías pensada, usala de fondo en los videos hablando a cámara: es lo que más te diferencia visualmente de cualquier otro estudio.

---

## 7. Lo que no hay que hacer en la cuenta

- Publicar fotos o videos de clientes sin su permiso.
- Prometer resultados: nada de "cura", "elimina el dolor" ni "garantizado". Usá "alivia", "afloja", "ayuda a".
- Usar fotos de banco de imágenes.
- Comprar seguidores o participar de grupos de "me gusta por me gusta".
- Dejar un mensaje sin responder más de unas horas. Para eso está el mensaje de ausencia de WhatsApp (`04_whatsapp_business.md`).
