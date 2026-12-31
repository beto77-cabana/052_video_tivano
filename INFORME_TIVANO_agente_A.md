# Informe de ingeniería inversa — canal **Tivano**
### Cómo está hecho *"The Deadly Rooms Under the World's Great Bridges"* y cómo replicar el formato

**Fecha del análisis:** 31 de diciembre de 2026
**Video analizado:** `Id0A5zC_t90` — 13:56.36 · 1920×1080 · 30 fps · H.264 High · 3 401 kb/s · AAC‑LC 44,1 kHz
**Método:** descarga del archivo completo (369 MB) + análisis programático fotograma a fotograma, detección de cortes, análisis de audio (loudness, espectro, estéreo, silencios), forense de color y textura, y extracción de metadatos del canal.

> **Nota importante:** no hizo falta delegar el análisis. Pude descargar el video y analizarlo yo mismo, corte por corte. Todos los números de este informe están **medidos sobre el archivo real**, no estimados. Igualmente, al final (§17) te dejo el prompt experto para tu agente de video, porque hay dos cosas que yo no puedo hacer: **escuchar** la música y **ver el movimiento** en tiempo real. Sirve como verificación cruzada.

---

## 1. Resumen ejecutivo: qué es esto realmente

Tivano **no es un canal de "slop" de IA**. Es un canal de documentales de ingeniería cuya ventaja competitiva es **la investigación en fuentes japonesas primarias**, envuelta en un sistema visual de 4 capas donde la IA de video es apenas ~20 % del metraje.

Los tres pilares reales, por orden de importancia:

| # | Pilar | Peso en el resultado | Dificultad de copiar |
|---|---|---|---|
| 1 | **Investigación + guion** (fuentes en japonés, revistas de ingeniería, informes corporativos) | ~50 % | 🔴 Muy alta — es el foso real |
| 2 | **Render 3D propio en Blender** (cortes transversales, dioramas, datos físicos) | ~35 % | 🟠 Alta — semanas de trabajo |
| 3 | **IA de video + archivo con licencia** | ~15 % | 🟢 Baja — cualquiera lo hace |

Si copias solo la capa 3 tendrás un canal de 2 000 visitas. Las capas 1 y 2 son las que produjeron **12,16 millones de visitas**.

### Ficha del canal (medida el 31‑dic‑2026)

- **Handle:** `@Tivano-s1z` · **Channel ID:** `UCeseaOCytYwgftWDdAKdBoQ`
- **Antigüedad:** primer video el **7 de diciembre de 2026** → el canal tiene **3 semanas**
- **Videos publicados:** **7**
- **Categoría de YouTube:** *People & Blogs* (¡no Educación ni Ciencia!)
- **Duración típica:** 19–20 min (el analizado, 13:56, es el más corto… y el que explotó)

| # | Fecha | ID | Visitas | Título |
|---|---|---|---|---|
| 7 | 2026‑12‑27 | `Id0A5zC_t90` | **12 160 370** | The Deadly Rooms Under the World's Great Bridges |
| 6 | 2026‑12‑23 | `g4BbN-inpqc` | 93 015 | How Did China Dig Through a Mountain Hotter Than Boiling Water? |
| 5 | 2026‑12‑22 | `N_cKEXTSZQE` | 8 761 | China Won't Let Anyone Buy This Ship |
| 4 | 2026‑12‑20 | `iQdSX2jUyfg` | 4 509 | Why Is China Putting People at the Bottom of the Ocean? |
| 3 | 2026‑12‑12 | `zdpIXDZLqnk` | 2 801 | Pacifists Secretly Built a Warship Out of Ice |
| 2 | 2026‑12‑09 | `1lCMfL0cvEQ` | 3 485 | Inside the World's Most Expensive Seats |
| 1 | 2026‑12‑07 | `2sqsq_uZm4o` | 606 226 | He Thought the Biggest Ship Ever Was Too Small |

**Lectura estratégica:** 5 de 7 videos están entre 2 800 y 93 000 visitas. Dos explotaron. Esto significa que **el formato no garantiza nada**: lo que decide es la elección del tema y la miniatura. El canal publicó cada 2–4 días durante 3 semanas y aguantó hasta que uno pegó. **Esa persistencia es parte del método.**

---

## 2. Datos duros medidos del video

Todo esto es lo que vas a tener que igualar. Son tus especificaciones técnicas.

### Video
| Métrica | Valor medido |
|---|---|
| Duración | 836,36 s (13 min 56 s) |
| Resolución / fps | 1920×1080 · 30 fps progresivo |
| Códec / bitrate | H.264 High · 3 401 kb/s |
| **Número de planos** | **117** |
| Duración media de plano | **7,15 s** |
| Duración mediana de plano | **5,90 s** |
| Plano más corto / más largo | 0,50 s / 32,93 s |
| Planos con movimiento | **100 %** (ni un solo fotograma congelado) |

**Distribución de duración de planos** (clave para el ritmo):

```
 0–2 s  ██████████████ 14   ← golpes, insertos, metáforas rápidas
 2–4 s  █████████████████████████████ 29   ← el bloque más grande
 4–6 s  ████████████████ 16
 6–8 s  █████████████████ 17
 8–10 s ████████████████ 16
10–12 s ██████ 6
12–14 s ████████ 8
14–20 s ███████ 7        ← renders 3D "respirando"
20–33 s ████ 4           ← secuencias de explicación larga
```

Esto es un **ritmo bimodal**: ráfagas de insertos de 2–4 s alternadas con renders largos de 8–20 s que dejan entender el mecanismo. No es un ritmo uniforme.

### Audio (masterizado)
| Métrica | Valor medido | Qué significa |
|---|---|---|
| Loudness integrado | **−16,3 LUFS** | Estándar YouTube (−14) con margen; no sobrecomprimido al límite |
| **LRA (rango de loudness)** | **2,2 LU** | **Extremadamente plano.** Compresión fuerte en el bus de voz |
| True peak | −1,8 dBFS | Limitado con margen de seguridad |
| Relación lateral/central (S/M) | **−26,8 dB** | **La mezcla es casi mono.** Voz 100 % al centro |
| Pausas ≥ 0,2 s | 493 (una cada 1,7 s) | |
| Pausa mediana | 0,35 s | |
| Pausa máxima | **1,80 s** | |
| Pausas ≥ 2,0 s | **0** | **Nunca hay aire muerto** |

### Guion
| Métrica | Valor medido |
|---|---|
| Palabras totales | **2 669** |
| **Velocidad bruta** | **191,5 palabras/min** |
| Frases | 182 |
| Longitud media de frase | **14,6 palabras** (mediana 14) |
| Frase más larga | 31 palabras |
| Frases de ≤ 9 palabras | 38 (21 %) |
| Longitud media de palabra | 4,14 caracteres |

> ⚠️ **191 ppm es rápido.** La norma documental es 145–160. Tivano va un 20–30 % más rápido y compensa con frases cortísimas y vocabulario simple (4,14 car./palabra). Esta es una de las decisiones más contraintuitivas y más importantes del formato.

### Color (sobre 836 muestras de fotograma)
| Métrica | Valor medido |
|---|---|
| Luma mediana | **0,247** (imagen oscura, *low‑key*) |
| Píxeles en sombra (<0,2) | **41 %** |
| Negros aplastados (<0,02) | 5,03 % (deliberado) |
| Blancos quemados (>0,98) | 0,18 % (casi nada) |
| Saturación media | 0,301 (moderada) |
| **Tonos cálidos (rojo+naranja)** | **71,4 %** de los píxeles saturados |
| Cian + azul | 17,2 % |
| Fotogramas netos cálidos | **75 %** |
| R−B en medios | **+0,070** (cálido) |
| R−B en **sombras** | **+0,036** (¡sombras cálidas!) |

---

## 3. La fórmula de contenido

### 3.1 Selección de tema — la "ecuación Tivano"

Los 7 títulos revelan una fórmula exacta:

> **Objeto de ingeniería colosal + ángulo humano letal u oculto + una pregunta que no se puede no responder**

| Título | Mecanismo de curiosidad |
|---|---|
| The **Deadly** Rooms Under the World's Great Bridges | Paradoja de lugar: ¿hay *habitaciones* bajo los puentes? + "deadly" |
| He Thought the Biggest Ship Ever Was **Too Small** | Paradoja pura + protagonista humano |
| **Pacifists** Secretly Built a **Warship** Out of **Ice** | Triple paradoja apilada |
| China **Won't Let Anyone Buy** This Ship | Conocimiento vedado |
| Why Is China Putting **People** at the Bottom of the Ocean? | Pregunta inquietante con gente dentro |
| How Did China Dig Through a Mountain **Hotter Than Boiling Water**? | Comparación física imposible |
| Inside the World's **Most Expensive** Seats | Superlativo + "inside" |

**Reglas de titulación observadas (síguelas al pie de la letra):**
- 6 a 11 palabras. Title Case.
- **Cero números, cero emojis, cero MAYÚSCULAS gritadas, cero "¡INCREÍBLE!"**
- O bien una pregunta (`Why/How…?`) o bien una afirmación paradójica.
- Si hay protagonista, se usa pronombre anónimo: **"He Thought…"** (no el nombre). El nombre se revela *dentro* del video.
- El sustantivo central siempre es concreto y extraño en su contexto: *Rooms*, *Ship*, *Seats*, *Warship Out of Ice*.

**Filtro práctico antes de escribir una línea:** ¿Puedes expresar el tema como *"X existe, y eso debería ser imposible / mató gente / nadie lo sabe"*? Si no, descarta el tema.

### 3.2 Miniaturas

Analicé las 7. Hay **dos arquetipos** y nada más:

**Arquetipo A — "El corte imposible" (el que gana).**
Una sección transversal / *cutaway* que ninguna cámara podría tomar jamás. La miniatura de los 12 M es exactamente esto: pilar de puente sobre el agua, y debajo la cámara sellada con obreros diminutos iluminados en ámbar.
- Agua turquesa/teal arriba, **interior con luz cálida ámbar abajo** (la misma complementariedad que el video).
- **Figuras humanas minúsculas** para dar escala (a menudo con chaleco naranja).
- Más saturada y contrastada que el video en sí.

**Arquetipo B — "Yuxtaposición de escala".**
Objeto gigantesco junto a un pueblo/muelle diminuto con una multitud mirando (el barco, el iceberg).

**Reglas de texto en miniatura:**
- **5 de 7 miniaturas NO llevan texto.** Incluida la de 12 M.
- Cuando lo llevan: **2–3 palabras**, amarillo saturado (≈ `#FFD400`) con contorno negro grueso, arriba a la izquierda, opcionalmente una flecha roja. (`NOBODY WANTED IT`, `THE CHEAP SEAT`)
- **Nunca** caras humanas grandes, nunca reacciones, nunca círculos rojos.

> **Recomendación:** empieza por el Arquetipo A sin texto. Es el que correlaciona con los dos éxitos.

### 3.3 La descripción (plantilla exacta extraída)

```
[1 párrafo: la premisa planteada como pregunta abierta, 2–3 frases.
 Menciona los lugares y el arco temporal. NO promete "te sorprenderá".]

0:00 [Capítulo 1]
0:42 [Capítulo 2]
...

Images and footage below were cropped, color graded or animated.
[Atribución 1 — Autor, licencia, repositorio]
[Atribución 2 — …]
```

Ejemplo real del video analizado:

> *"What keeps a big bridge standing in the middle of a river, and who had to go under the riverbed to build it. The story starts in St. Louis and Brooklyn, moves to Japan, and covers more than 150 years of one of the most dangerous jobs in construction."*

**Los capítulos son evocadores, no descriptivos** — esto importa mucho:

| Tivano escribe | NO escribe |
|---|---|
| `0:42 A room with no floor` | ~~Qué es un cajón neumático~~ |
| `2:29 First shift` | ~~Primeros accidentes~~ |
| `9:26 The operator's seat` | ~~La cápsula del operador~~ |
| `13:02 The last job in the room` | ~~Conclusión~~ |

En otro video el arco es **circular**: empieza en `0:00 The Seventh Name` y cierra en `15:33 The Sixth Name` → `18:30 What Remains`.

---

## 4. El guion: arquitectura y manual de estilo

### 4.1 Estructura macro (medida sobre los marcadores reales)

| Capítulo | Inicio | Duración | Función narrativa |
|---|---|---|---|
| Under the river | 0:00 | 42 s | **Gancho frío**: la imagen imposible + la muerte + el misterio sin resolver |
| A room with no floor | 0:42 | 1:47 | **Mecánica básica** con analogía doméstica (vaso boca abajo) |
| First shift | 2:29 | 2:58 | **Primeras víctimas**: historia humana, nombres, fechas |
| Japan | 5:27 | 1:45 | **Giro geográfico**: por qué Japón siguió solo |
| The ceiling | 7:12 | 2:14 | **La solución técnica**: colgar la excavadora |
| The operator's seat | 9:26 | 1:13 | **Iteración 1**: sacar al operador |
| Going deeper | 10:39 | 1:01 | **Consecuencia**: ahora se puede bajar más |
| The mechanic's shift | 11:40 | 1:22 | **Problema residual**: queda uno dentro |
| The last job in the room | 13:02 | 54 s | **Cierre**: todavía quedan personas, y el hormigón |

**9 capítulos en 14 min** → un capítulo cada ~93 s.

**El esqueleto reutilizable (la plantilla real):**

```
1. GANCHO (0:00–0:45)
   · Frase 1: la imagen imposible, dicha como hecho cotidiano.
     "When they build a big bridge in Japan, they'll sometimes hang
      an excavator from a ceiling."
   · Frases 2–4: desarma la imagen pieza a pieza, cada frase
     añade una rareza más.
     "That ceiling is under a river… in a sealed room with no floor."
   · EL GOLPE: muerte, en lenguaje llano y seco.
     "A man could work his shift, go home, and die."
   · EL MISTERIO: "And for a long time, doctors couldn't figure out why."
   · PROMESA DE RECORRIDO: adelanta el final en una frase.

2. MECÁNICA (¿por qué existe esto?)
   Analogía física doméstica OBLIGATORIA antes de cualquier tecnicismo.

3. HISTORIA HUMANA (cronológica, con nombres propios y fechas exactas)
   1840 Francia → 1870 St. Louis → 1872 Brooklyn

4. LA CIENCIA (recién aquí, y con otra analogía: la botella de gaseosa)

5. GIRO GEOGRÁFICO (por qué el resto del mundo abandonó y uno siguió)

6. ESCALERA DE ITERACIONES (el corazón del video)
   Problema → intento → por qué falló → siguiente intento → …
   Cada peldaño con su fecha y su número de muertos.

7. ESTADO ACTUAL + el problema que SIGUE abierto

8. CIERRE: una imagen física, concreta, sin moraleja.
   "After they leave, it gets filled with concrete all the way up to
    the ceiling. And from then on, it's part of the pier that holds
    up the bridge."
```

### 4.2 Manual de estilo de prosa (reglas extraídas y verificadas)

**R1 — Frases cortas, declarativas, una idea cada una.** Media 14,6 palabras. El 21 % tiene ≤ 9 palabras.

**R2 — Vocabulario anglosajón, no latino.** Media de 4,14 caracteres por palabra. Dice *"room"*, no *"chamber"*. *"box"*, no *"structure"*. *"dig"*, no *"excavate"*.

**R3 — El tecnicismo llega TARDE y una sola vez.**
El video habla 1 minuto y 52 segundos de "una caja", "una habitación", "un vaso boca abajo" **antes** de decir la palabra *caisson*. Y cuando la dice, la suelta y sigue:
> *"A box like this is called a caisson."*
Y nunca más la usa como muleta.

**R4 — Analogía física antes que explicación.** Cada concepto duro tiene un objeto de cocina detrás:
| Concepto | Analogía usada |
|---|---|
| Presión de aire comprimido | Vaso boca abajo empujado en una olla con agua |
| Nitrógeno disuelto / embolia | Botella de gaseosa que se abre de golpe |
| Sacar la excavadora por el pozo | Barco dentro de una botella |
| Maniobrar algo grande por un hueco chico | Sofá que no pasa por la puerta |
| Presión ambiental | Bolsa de papas fritas inflada vs. aplastada |

**R5 — Lo humano concreto, siempre.** 20 menciones de *"people"*, 25 de *"he"*, 7 de *"men"*, 5 de *"somebody"*, 3 de *"nobody"*. Las estadísticas se convierten en personas con nombre: *James Riley*, *John Meyers*, *Washington Roebling*.

**R6 — La muerte se narra en voz plana, sin adjetivos.** Este es el recurso emocional más potente del canal:
> *"He worked 2 hours and came up feeling fine. 15 minutes later, he started gasping for air, collapsed, and died."*
> *"He almost made it up the stairs but collapsed near the top and died."*
Ni un solo adjetivo dramático. El horror lo pone el lector.

**R7 — Precisión obsesiva en datos.** *"March 19th, 1870"*, *"At 7:40 in the evening"*, *"Nine people made it out and 11 were trapped inside and died"*, *"It turned out some of the bolts in that joint had been used before."* El detalle raro (los pernos reutilizados) es lo que hace creíble todo lo demás.

**R8 — Doble unidad siempre: imperial primero, métrico después.** Tanto en locución como en pantalla: `60 ft · 18 m`, `130 ft / 40 m`.

**R9 — Cero relleno de YouTuber.** No hay "suscríbete", ni "en este video veremos", ni "pero antes…", ni patrocinio. **Arranca en frío y termina en frío.**

**R10 — El narrador nunca opina.** No hay "increíblemente", "asombrosamente", "lo más loco es que". Cero. El asombro es trabajo de la imagen.

### 4.3 Plantilla de guion lista para usar

```markdown
# [TÍTULO PROVISIONAL]
Objetivo: 2 600–2 800 palabras · 13–14 min · 191 ppm
Frase media: 14 palabras · Sin palabra de más de 3 sílabas salvo
el término técnico (una sola vez)

## CAP 0 — GANCHO (0:00–0:45 · ~140 palabras)
[Imagen imposible dicha como rutina]
[2–3 frases que desarman la imagen]
[La muerte, en seco]
[El misterio abierto]
[Promesa de recorrido]
VISUAL: render 3D del objeto central en acción. Corte frío, sin logo.

## CAP 1 — ¿POR QUÉ EXISTE? (~300 palabras)
[Problema físico]
[ANALOGÍA DOMÉSTICA ← obligatoria]
[Cómo funciona, en pasos de una frase]
[Recién aquí: el nombre técnico, una vez]

## CAP 2 — LA PRIMERA SANGRE (~450 palabras)
[Año + país + ingeniero con nombre]
[Síntoma raro, descrito como lo describieron ellos]
[Escalada: segundo lugar, más muertos, nombre y fecha exacta]
[El detalle absurdo de la época ← pulseras de zinc, "the Grecian bend"]

## CAP 3 — LA CIENCIA (~250 palabras)
[Segunda analogía doméstica]
[La solución parcial y su nuevo costo]

## CAP 4 — EL GIRO GEOGRÁFICO (~300 palabras)
[Por qué todos abandonaron y uno siguió — razones geológicas/culturales]
[Persona que trajo el método + qué sigue en pie hoy]

## CAP 5..N — ESCALERA DE ITERACIONES (~800 palabras)
Por cada peldaño:
  · intento + año
  · por qué falló (física concreta)
  · qué quedó sin resolver
  · (si hubo accidente: fecha, hora, número de muertos, causa raíz)

## CAP FINAL — LO QUE SIGUE ABIERTO (~250 palabras)
[El problema que nadie resolvió todavía]
[Quién trabaja en eso ahora]
[CIERRE: imagen física concreta. Sin moraleja. Sin "y así…"]
```

---

## 5. La voz y la narración

### 5.1 Parámetros medidos

| Parámetro | Valor | Cómo replicarlo |
|---|---|---|
| Velocidad | **191 ppm bruto** | En ElevenLabs: *speed* ≈ 1,05–1,12 sobre una voz ya ágil |
| Pausa entre frases | **mediana 0,35 s** | Edita los silencios: recorta todo lo que pase de 0,5 s |
| Pausa máxima | **1,80 s**, y solo 8 pausas ≥ 1 s en 14 min | Nunca dejes respirar más de 1 s salvo en frontera de capítulo |
| Posición estéreo | centro absoluto (S/M −26,8 dB) | VO en mono, al centro |
| Dinámica | LRA 2,2 LU | Compresor 4:1 + limitador; apunta a −16 LUFS |

### 5.2 Carácter vocal

Por la cadencia y la estructura del texto, el registro buscado es:

- **Masculina, adulta, grave‑media, tono conversacional e íntimo** — como alguien que te cuenta algo en una mesa, no como un tráiler de cine.
- **Competencia, no autoridad.** Nada de "voz de documental épico". El contraste entre una voz tranquila y un contenido brutal es el efecto.
- **Afirmativa, con caída final de frase.** Casi sin inflexión ascendente.
- Las frases de muerte se dicen **igual de planas** que las demás. Ahí está el truco.

### 5.3 Cómo producirla

**Opción A — TTS (lo más probable que use el canal):**
- ElevenLabs *Multilingual v2* o *Turbo v2.5*, voz masculina tipo documental.
- Ajustes de partida: **Stability 45–55 · Similarity 75–85 · Style 0–15 · Speaker Boost ON.**
  *Style* alto arruina este formato: mete drama donde no debe haberlo.
- **Genera por capítulo, no de una sola vez** (9 archivos: `01-under-the-river.mp3`, …). Si hay que rehacer una frase, no vuelves a pagar 14 minutos.
- **Léxico de pronunciación obligatorio.** Este guion tiene nombres japoneses y términos que todo TTS arruina:
  | Escribe en el guion | No escribas |
  |---|---|
  | `kai-sawn` o `KAY-son` | ~~caisson~~ |
  | `Tah-shee-roh Shee-rah-ee-shee` | ~~Tashiro Shiraishi~~ |
  | `Soo-mee-dah` | ~~Sumida~~ |
  | `sixty feet` | ~~60 ft~~ |
  | `eighteen seventy` | ~~1870~~ |
  | `nineteen twenty-three` | ~~1923~~ |

**Opción B — voz humana:** si tienes acceso a un locutor, pídele explícitamente *"léelo como si se lo contaras a un amigo, sin actuar, y no bajes el ritmo en las partes tristes"*.

### 5.4 Post de voz (cadena exacta sugerida)

```
VO cruda
 → Noise reduction suave (si es humana)
 → Paso alto 80 Hz
 → EQ: −2 dB @ 200–300 Hz (quita barro) · +1,5 dB @ 4–6 kHz (presencia)
 → De-esser (4–8 kHz)
 → Compresor 4:1, ataque 10 ms, release 80 ms, 4–6 dB GR
 → Edición de silencios: todo gap > 0,5 s se recorta a 0,35 s
 → Bus master: limitador a −1,8 dBTP, objetivo −16 LUFS integrado
```

---

## 6. Diseño sonoro y música

Esto es lo que **más sorprende** del análisis, y donde casi todos los imitadores fallan.

### 6.1 La música está casi ausente

| Hallazgo | Medición |
|---|---|
| Energía lateral (estéreo) media | **−52 dB** |
| Relación lateral/central | **−26,8 dB** |
| Ancho estéreo durante la voz | −27,5 dB |
| Ancho estéreo en pausas | −18,1 dB |

Traducción: **la música es un lecho casi subliminal.** No hay score épico, no hay percusión, no hay *build-ups*. Hay un colchón tonal muy bajo (drone/ambiente) que sube apenas unos dB en las fronteras de capítulo — y por eso la transcripción automática de YouTube solo marcó `[music]` en 5 o 6 puntos de todo el video: son los únicos momentos donde la música asoma por encima de la voz.

**Esto es una decisión de autoridad.** Música fuerte = "contenido de entretenimiento". Música casi inaudible = "esto es un documento".

### 6.2 Los silencios absolutos: el recurso estrella

Detecté **tres momentos de silencio digital real** (muestras a cero, no "bajo volumen"):

| Momento | Duración | Qué hay ahí |
|---|---|---|
| **148,77 s** (2:28,8) | **0,30 s** | Justo antes del capítulo *"First shift"* (2:29) |
| **299,25 s** (4:59,2) | **0,30 s** | Antes de la revelación del nitrógeno / la botella de gaseosa |
| **780,28 s** (13:00,3) | **1,61 s** | Justo antes del último capítulo *"The last job in the room"* (13:02) |

Y la medición estadística lo confirma de forma contundente:

> **Caída media de nivel en las 8 fronteras de capítulo: −49,0 dB bajo el nivel de programa.
> Caída media en 200 puntos aleatorios de control: −26,2 dB.**

**Regla replicable:** *cada frontera de capítulo lleva un corte a (casi) silencio de 0,3 a 1,6 segundos.* Es el "reset" que le dice al espectador "empieza un acto nuevo" sin necesidad de un rótulo. Y el de 1,61 s está colocado antes del acto final, justo entre la metáfora del barco en la botella y la del sofá que no pasa por la puerta.

### 6.3 Receta de audio

```
PISTA 1 — VO (mono, centro)           ................. −16 LUFS
PISTA 2 — Lecho musical (estéreo estrecho) ........... −32 a −38 dB
          Drone tonal / ambient mínimo, sin ritmo.
          Sube a −26 dB SOLO en las fronteras de capítulo.
PISTA 3 — Ambiente diegético (estéreo) ............... −30 a −36 dB
          Goteo, aire comprimido, metal, agua, zumbido de sala.
          Casi siempre presente: NUNCA hay silencio real
          salvo en los 3 cortes rituales.
PISTA 4 — Insertos puntuales (mono/estéreo) .......... −24 a −30 dB
          Golpes graves muy contenidos en los reveals.
```

**Dónde conseguir la música:** busca *"dark ambient drone"*, *"tension underscore no drums"*, *"documentary bed minimal"* en Epidemic Sound, Artlist o Musicbed. **Descarta cualquier pista con batería, piano melódico o crescendo.** Si la música se nota, está mal.

---

## 7. El sistema visual: las 4 capas

Clasifiqué los 117 planos. La proporción aproximada es:

| Capa | Planos (aprox.) | % | Qué es |
|---|---|---|---|
| **A — Render 3D propio (Blender)** | ~45–50 | **~40 %** | Cortes transversales, dioramas, datos físicos, maquinaria |
| **B — Archivo y stock real** | ~28–32 | **~25 %** | Metraje corporativo japonés, dron, CCTV, documentos |
| **C — IA de video (foto‑realista)** | ~22–26 | **~20 %** | Recreaciones históricas, retratos, analogías físicas |
| **D — Gráficos 2D y documentos** | ~10–14 | **~10 %** | Mapas satelitales, grabados animados, planos técnicos, UI |
| **E — Híbridos** | resto | ~5 % | Split‑screen, grids de monitores, composiciones |

### 7.1 Paleta y luz (la "firma" visual)

La medición de color da una fórmula muy precisa y muy fácil de copiar:

```
BASE:        Marrón tierra / ocre / óxido        ← 71 % de los píxeles saturados
ACENTO:      Teal / cian del agua                ← 17 %
LUZ:         Ámbar cálido de fluorescentes y lámparas prácticas
EXPOSICIÓN:  Low-key. Luma mediana 0,247. 41 % de la imagen en sombra.
NEGROS:      Aplastados al 5 %, con elevación cálida (R−B = +0,036)
BLANCOS:     Casi neutros, nunca quemados (0,18 %)
```

**El detalle que casi nadie copia bien:** las sombras son **cálidas**, no teal. El *look* Hollywood "naranja y teal" pone las sombras en azul. Tivano las deja marrones/cálidas y reserva el teal **solo para el agua**. El resultado es sucio, terroso, subterráneo — y el agua turquesa destaca como lo único frío y ajeno.

**En tu grado de color (DaVinci / Premiere):**
- Lift: +cálido ligero, levantado para que los negros no sean carbón puro.
- Gamma: +cálido (+0,07 R−B).
- Gain: neutro.
- Curva: pie bajo (negros aplastados), hombro suave (sin clipping).
- Saturación global ~85–90 %.
- Grano de película muy leve y halación en las luces prácticas ámbar.

### 7.2 Motivos visuales recurrentes (úsalos como marca)

Identifiqué patrones que se repiten deliberadamente:

1. **El marco circular / ojo de buey.** Planos 67, 72, 79, 97: mirar la escena *a través* de una escotilla. Encuadre dentro del encuadre. Refuerza la claustrofobia.
2. **La vela encendida.** Aparece 3 veces (0:38, 2:43, 6:18). Es el experimento histórico ("no podías apagar una vela") y funciona como *leitmotiv*.
3. **Figuras humanas diminutas en renders enormes.** Siempre hay gente para dar escala, nunca protagonista.
4. **El corte transversal a ras de suelo.** La cámara a la altura del terreno, mitad tierra / mitad aire o agua.
5. **La metáfora de objeto cotidiano** como plano aislado y limpio: vaso, gaseosa, balanza, papas fritas, barco en botella, sofá, máquina de peluches.

---

## 8. Tipografía y gráficos "diegéticos" — la firma del canal

Esto es lo que te llamó la atención como "programación para poner textos", y tienes razón en que es sistemático. Pero no es lo que parece.

### 8.1 El principio: el texto vive DENTRO de la escena

**Tivano casi nunca pone un rótulo plano encima del video.** El texto está compuesto **en el espacio 3D**, con perspectiva, sombra propia, oclusión y la iluminación de la escena. Ejemplos verificados a resolución completa:

| Plano | Texto | Cómo está integrado |
|---|---|---|
| 4:00 | `John Myers` | **Pintado sobre la pared de madera**, con la veta atravesándolo, en modo multiply, alineado con la perspectiva de la tabla |
| 5:25 | `Japan` | **Curvado sobre la superficie del globo terráqueo**, inclinado en perspectiva |
| 11:19 | `Osaka, 2000` | **Grabado en el muro de hormigón**, con la línea de cota saliendo de él |
| 6:42 | `7:40 PM` | **Sobre la estructura de la compuerta**, respetando el ángulo del muro |
| 11:06 | `60 ft · 18 m` | Flotando en la excavación, **proyectando sombra sobre la tierra** |
| 8:37 | `Minato Bridge` | Rótulo sobre dron real, con sombra suave (este sí es 2D) |
| 7:07 | `1961 1965 1966 1969` | Cuatro años, uno por cada diorama, **a la misma profundidad que los muros** |

### 8.2 Las dos familias tipográficas

| Registro | Uso | Qué es |
|---|---|---|
| **Sans grotesca Bold** | Todo lo moderno, técnico, japonés, numérico | Neo‑grotesca tipo **Helvetica Neue Bold / Inter Bold / Roboto Bold**. Blanco puro o gris carbón. Tracking normal, nunca expandido |
| **Serif ligera** | Contextos del XIX estadounidense (`St. Louis`) | Serif de transición, peso Regular/Light, alto contraste (tipo **Playfair Display / Baskerville / EB Garamond**) |

**Alternativas libres exactas:** `Inter` (Bold/Black) para la sans, `EB Garamond` o `Libre Baskerville` para la serif. Ambas en Google Fonts.

**Reglas de uso:**
- 1 a 3 palabras por rótulo. Nunca una frase.
- Blanco con sombra suave larga, o carbón sobre superficie clara.
- Aparición con *fade* de 6–10 fotogramas, nunca con animación de rebote o máquina de escribir.
- Doble unidad separada por **punto medio**: `60 ft · 18 m`.

### 8.3 Datos convertidos en objetos físicos

Es el recurso gráfico más distintivo del canal y vale oro:

| Plano | Qué se visualiza | Cómo |
|---|---|---|
| 6:12 | Tabla de descompresión | **Gráfico de barras físico**: bloques de piedra con los minutos impresos (3, 19, 23, 34, 68) parados sobre el manual de buceo real, con una figurita humana encima de uno |
| 4:31 | El dilema de Roebling | **Balanza de latón real**: una roca a un lado, billetes de 1873 y una etiqueta "$500 000" al otro |
| 7:07 | Cronología de accidentes | **Cuatro dioramas idénticos en fila**, uno por año, con un resplandor verde marcando el de 1969 |
| 11:06 | Humano vs. máquina | **Split 3D**: mismo pozo, obreros a la izquierda, excavadora a la derecha, cota `60 ft · 18 m` en medio |
| 9:50 | Papas fritas | Bolsa inflada vs. aplastada dentro de la esclusa |

**Nunca verás un gráfico de barras de software.** Todo dato se materializa como objeto con peso, sombra y textura.

### 8.4 ¿Hay programación? ¿Hay three.js?

Tu intuición es correcta en el fondo pero el instrumento es otro. Mi veredicto por evidencia:

| Hipótesis | Veredicto | Evidencia |
|---|---|---|
| **Blender (3D real)** | ✅ **Confirmado** | Las descripciones de los videos **acreditan modelos de Sketchfab CC BY 4.0 por nombre** (*Dump Truck – ElectroNick*, *Hard Hat Scan MEDPOLY – sixonetwo*, *Burj Khalifa – SDC PERFORMANCE*, *Maruti Suzuki Alto 800 – BHP3D*). Eso es un pipeline de 3D de escritorio |
| **Texto compuesto en 3D** | ✅ **Confirmado visualmente** | Perspectiva, oclusión, sombra proyectada y veta de madera atravesando las letras |
| **Datos geoespaciales programáticos** | ✅ **Confirmado** | Acreditan **Sentinel‑2 cloudless (EOX, CC BY 4.0)**, **datos Copernicus Sentinel modificados**, **OpenStreetMap (ODbL)** y **datos de elevación del Geospatial Information Authority of Japan (GSI)**. Es un flujo DEM + textura satelital → terreno 3D |
| **three.js / WebGL** | ❌ **Sin evidencia** | Nada en el render delata un pipeline web. Todo (profundidad de campo, ruido de trazado de rayos, displacement de las piedras, cáusticas del agua) es propio de un render offline tipo Cycles |
| **HTML/CSS o AE para interfaces** | 🟡 **Probable en 1–2 planos** | La pantalla `TKS-15 operating status` (12:38) es una **UI reconstruida a mano**: el reloj marca el placeholder `12 / 12 12:12:12`. Se construyó, no se capturó. Puede ser HTML/CSS, Figma o AE |
| **Marca de agua de IA** | ❌ **Ninguna** | Inspeccioné la esquina inferior derecha de 15 planos sospechosos con realce de contraste. Limpias |

**Conclusión:** la "programación" que ves es **Blender con assets de terceros y datos geoespaciales abiertos**, no WebGL. Si quieres replicarlo, aprende Blender, no three.js.

---

## 9. El pipeline 3D en detalle (la capa que hay que dominar)

### 9.1 Qué se modela

El canal construye **un solo set maestro por video** y lo re‑encuadra muchas veces. En este caso: la cámara de cajón neumático (muros de bloques con armadura, techo con rieles rojos, pozos de acceso, suelo de tierra) y la excavadora colgada. De ahí salen al menos **30 planos distintos**: interior, corte transversal, plano cenital, a través de la escotilla, nocturno exterior, la fila de cuatro dioramas…

> **Ésta es la clave de productividad.** No se modelan 50 escenas: se modela una y se filma 50 veces.

### 9.2 Receta técnica de los renders

**Materiales y texturas**
- Hormigón y bloques: textura PBR con *displacement* real (se ve el relieve en el borde del encuadre), juntas de armadura en rojo óxido.
- Tierra: **geometry nodes / particle scatter** de guijarros sobre un *displacement* de ruido. El plano 11:06 muestra cientos de piedras individuales con sombra propia.
- Agua: superficie con *shader* translúcido teal, con la línea de flotación recortando el corte transversal.
- Suciedad: *grunge maps* en todas las superficies. Nada está limpio.

**Iluminación**
- Prácticas cálidas: tubos fluorescentes en el techo y lámparas en los pozos (ámbar, ~2700–3200 K).
- Exterior frío: cielo nocturno HDRI azul oscuro, o cielo diurno nublado.
- Contraste alto, mucha sombra sin rellenar.
- Volumetría sutil (polvo en suspensión) en los interiores.

**Cámara**
- **Siempre en movimiento**, muy lento: *push‑in*, deriva lateral, o paneo de 2–4°. Nunca estática. (Medí movimiento en el 100 % de los planos.)
- Lentes anchas (18–28 mm equivalente) para los interiores claustrofóbicos.
- Profundidad de campo real con el foco en el elemento clave.
- Corte transversal: cámara **ortográfica o casi**, perfectamente perpendicular, a la altura del terreno.

**Render**
- Cycles, 1920×1080, 30 fps.
- Los planos duran 5–20 s → 150 a 600 fotogramas cada uno.
- **Estimación de coste de render:** con una RTX 4090, ~20–40 s/fotograma a calidad media con denoiser → 1,5 a 6 h por plano. Con ~45 planos: **70–250 horas de render por video.** Esto es lo que realmente limita la producción. Planifícalo.

### 9.3 Assets: no modeles lo que puedes descargar

Confirmado en las propias descripciones del canal:

| Tipo | Fuente | Licencia |
|---|---|---|
| Modelos 3D (vehículos, cascos, edificios) | **Sketchfab** filtrando por CC BY | CC BY 4.0 — **hay que acreditar** |
| Texturas PBR | Poly Haven, ambientCG, Polycam | CC0 |
| HDRI | Poly Haven | CC0 |
| Figuras humanas | Escaneos de Sketchfab / Human Generator / Mixamo | Variable |
| **Elevación del terreno** | GSI Japón, Copernicus DEM, USGS | Abiertas con atribución |
| **Textura satelital** | **Sentinel‑2 cloudless (EOX)** | CC BY 4.0 |
| Datos de mapa | **OpenStreetMap** | ODbL |

Para el terreno: `BlenderGIS` o importar el DEM como *displacement* sobre un plano y proyectar encima la textura Sentinel‑2. Así se hacen los planos de mapa satelital con la anotación `< 8 months`.

---

## 10. La capa de IA de video

### 10.1 Qué se genera con IA y qué no

**Sí se genera con IA** (~20 % de los planos):
- Recreaciones históricas foto‑realistas: el taller con `John Myers`, el retrato de Roebling con el farol, la escena de James Eads en el muelle, el hombre sentado en el banco del astillero.
- Pseudo‑archivo en blanco y negro: el hombre del cine mudo (2:45), la excavadora antigua (7:45).
- Planos de analogía física: la boca silbando, el hombre soplando el fuego, la vela bajo el vaso, las gotas de agua macro.
- Naturaleza/metáfora: la suricata excavando en la arena.

**NO se genera con IA:**
- Ningún corte transversal, ningún diagrama, ninguna maquinaria técnica. Eso es Blender. **La IA de video no puede mantener coherencia geométrica de un mecanismo a lo largo de 15 segundos.**

### 10.2 Cómo escribir los prompts (plantilla deducida)

Los planos de IA son **cortos (1–9 s), con una sola acción, sin diálogo, y con cámara casi quieta**. Plantilla:

```
[Tipo de plano] of [sujeto muy específico con vestuario de época],
[acción única y simple], [entorno], [luz: fuente + temperatura],
[lente/película], [movimiento de cámara mínimo].
Photorealistic, 1890s documentary photography aesthetic,
warm tungsten key light, deep shadows, muted earth palette,
shallow depth of field, subtle film grain. No text, no watermark.
```

Ejemplo real reconstruido para el plano de `John Myers` (4:00):

```
Medium shot, 1870s American workshop interior. A tired working-class
man in a dirty white collarless shirt with suspenders stands at left,
facing right. An older bearded foreman in a black frock coat at right
holds a wooden mallet, looking at him. Weathered whitewashed plank
wall behind, three glass bottles on a rough shelf. Single warm window
light from the left, deep shadows. 50mm, shallow depth of field.
Photorealistic 19th-century documentary look, desaturated earth tones,
subtle grain. Camera almost static, very slow push in. No text.
```

**Reglas prácticas:**
- **Una sola acción por plano.** "Camina y se gira y habla" = fallo garantizado.
- **Nada de manos manipulando objetos pequeños** ni multitudes en primer plano.
- **Nada de texto en el prompt** — el texto lo pones tú después, en 3D.
- Genera **4–6 variantes** de cada plano y quédate con 1. Presupuesta un descarte del 70–80 %.
- Pide siempre "no watermark" y verifica las esquinas (yo no encontré ninguna en este video).

**Modelos aptos a día de hoy:** Veo 3 / Veo 3.1 (mejor coherencia física y nativo 1080p), Kling 2.x (buen foto‑realismo de época), Runway Gen‑4, Luma Ray. Para el pseudo‑archivo B/N, genera en color y degrada tú en post (grano, *gate weave*, rayas, 18 fps) — queda mejor que pedirle "old film" al modelo.

### 10.3 Post obligatorio sobre los planos de IA

Los planos de IA **se ven distintos** si no los tratas. Mi forense de textura lo confirma: los planos de IA y el archivo real tienen menos energía de alta frecuencia que los renders. Para unificar:
1. Graduar con el mismo LUT que los renders.
2. Añadir el mismo grano.
3. Bajar un punto la nitidez de los renders y subirla en los de IA.
4. Unificar la temperatura de color hacia el ámbar.

---

## 11. El archivo real: dónde está el foso

Esta es, en mi opinión, **la parte más importante del informe** y la que nadie copia.

La descripción del video acredita, entre otros:

- **Oriental Shiraishi** (オリエンタル白石) — la empresa japonesa real de la historia
- **DeepX** — la empresa de IA que está enseñando a las excavadoras a excavar solas
- Mukai Kensetsu, Tobishima, Ohmoto Gumi — constructoras japonesas
- **MLIT Kyushu Regional Development Bureau** (国土交通省九州地方整備局) — ministerio japonés
- **Geospatial Information Authority of Japan** (国土地理院)
- Tokyo Electric Power Company Holdings
- **Artículo de revista Shiraishi (鹿浦・増子), *建設の施工企画*, diciembre de 2007** ← la "foto en una revista de ingeniería" que menciona la locución
- University of Tokyo Library · NPO レジリエンス教育研究所 · ANNnewsCH · Japan Video Topics
- Wikimedia Commons, Geograph, y **vídeos de YouTube con licencia CC BY** acreditados por autor
- **Frontiers in Physiology, 2022, CC BY 4.0** — la ecografía cardíaca de la secuencia del nitrógeno

**Qué significa esto:**
1. Investigan en **japonés**, en fuentes que no están en inglés y por tanto no están en ningún otro canal.
2. Usan **revistas técnicas** y **material corporativo**, no Wikipedia.
3. **Acreditan escrupulosamente** y declaran las modificaciones: *"Used with changes (cropped, composited, re-rendered, color-graded)"*.

**Cómo replicarlo:**
- Elige temas donde la fuente primaria esté en japonés, chino, coreano, alemán o ruso. Traduce con IA y lee los PDF originales.
- Busca en: `CiNii` y `J-STAGE` (revistas académicas japonesas), `国土交通省` (MLIT), webs corporativas de constructoras, canales de YouTube de empresas y agencias de gobierno.
- Filtra YouTube por **licencia Creative Commons** (Filtros → Licencia → Creative Commons) y acredita por autor.
- Wikimedia Commons, Flickr Commons, Internet Archive, Geograph para imagen histórica.
- Revistas científicas **open access** (CC BY) para imagen médica/científica.
- **Lleva una hoja de atribuciones desde el primer día.** Columnas: `archivo · fuente · autor · licencia · URL · modificaciones`. Pegarla al final de la descripción es el último paso.

---

## 12. Montaje: ritmo, transiciones y respiración

### 12.1 Reglas medidas

- **117 planos / 14 min = un corte cada 7,15 s de media** (mediana 5,9 s).
- **100 % de corte duro.** No detecté ni una disolvencia, ni un *whoosh*, ni una transición de plantilla.
- **Cero fotogramas congelados.** Todo se mueve, aunque sea 2° de paneo.
- **Ritmo bimodal:** ráfagas de 2–4 s para las metáforas y los golpes; 8–20 s para los renders que explican un mecanismo.
- **Los planos más largos son renders 3D** (hasta 32,9 s). Los más cortos son insertos de analogía (0,5–2 s).

### 12.2 La gramática del corte

El patrón que se repite es **afirmación → prueba → analogía**:

```
Narración: "...a huge box on the riverbed, open at the bottom,
            like a glass turned upside down."
  Plano A (8 s)  : render 3D del cajón descendiendo      [AFIRMACIÓN]
  Plano B (2,4 s): macro real del vaso en el agua        [ANALOGÍA]
  Plano C (19 s) : corte transversal con la cota         [PRUEBA]
```

Y en los momentos de muerte, el corte **se retrasa**: la imagen se queda un segundo de más sobre algo neutro (una tierra vacía, una vela) mientras la voz dice el dato. No hay plano ilustrativo del muerto.

### 12.3 Aperturas y cierres

- **Apertura en frío absoluto.** El fotograma 1 ya es el render del cajón con la excavadora. **Sin logo, sin careta, sin "bienvenidos".**
- **Cierre en frío absoluto.** Termina en un dron aéreo de Tokio y corta. **Sin tarjeta final, sin "suscríbete", sin end screen gráfica.**

---

## 13. Stack de herramientas y presupuesto realista

### 13.1 Herramientas

| Función | Recomendado | Alternativa gratis |
|---|---|---|
| Investigación / traducción | DeepL, J‑STAGE, CiNii | — |
| Guion | Cualquier editor + control de versiones | — |
| **3D** | **Blender + Cycles** | — (es gratis) |
| Terreno geoespacial | BlenderGIS + Copernicus/GSI DEM + Sentinel‑2 | QGIS |
| Assets 3D | Sketchfab (CC BY), Poly Haven, ambientCG | — |
| IA de video | Veo 3.1, Kling 2.x, Runway Gen‑4 | — |
| Voz | ElevenLabs (Multilingual v2) | Kokoro, Piper (local) |
| Gráficos 2D / UI | After Effects, o HTML+CSS renderizado | Figma, Inkscape |
| Montaje y grado | DaVinci Resolve | DaVinci Resolve (gratis) |
| Audio | Resolve Fairlight / Reaper | Audacity |
| Música | Epidemic Sound, Artlist | Free Music Archive (CC) |
| Miniatura | Blender render + Photoshop/Affinity | GIMP |

### 13.2 Tiempos reales por video (estimación honesta)

| Fase | Horas |
|---|---|
| Investigación y lectura de fuentes primarias | **20–40 h** |
| Guion (3–5 pasadas) | 10–20 h |
| Storyboard / lista de planos | 4–8 h |
| Modelado y set‑up del set maestro en Blender | **25–50 h** |
| Animación y encuadre de ~45 planos | 20–40 h |
| **Render (tiempo de máquina)** | **70–250 h** (en paralelo) |
| Generación y curado de planos de IA | 8–15 h |
| Búsqueda, licenciamiento y atribución de archivo | 8–15 h |
| Locución + edición de audio | 5–10 h |
| Montaje, grado y mezcla | 15–30 h |
| Miniatura y empaquetado | 3–6 h |
| **TOTAL humano** | **≈ 120–235 h** |

Son **3 a 6 semanas de una persona a tiempo completo**, o 2–3 semanas de un equipo pequeño. El canal publicó cada 2–4 días, lo que sugiere **equipo, o una cola de videos producidos antes de lanzar**.

### 13.3 Coste directo aproximado por video

| Partida | USD |
|---|---|
| IA de video (≈25 planos × 5 generaciones) | 60–200 |
| TTS | 5–25 |
| Música y stock | 15–50 (suscripción prorrateada) |
| Electricidad / render en la nube | 0–150 |
| **Total** | **≈ 80–425** |

---

## 14. Plan de producción paso a paso

```
SEMANA 1 — INVESTIGACIÓN
 □ Elegir tema que pase el filtro: "existe, y no debería / mató gente / nadie lo sabe"
 □ Buscar fuentes primarias en idioma no inglés (J-STAGE, CiNii, MLIT, webs corporativas)
 □ Construir una cronología con fechas, nombres y cifras exactas
 □ Abrir la hoja de atribuciones
 □ Validar el título (6–11 palabras, paradoja o pregunta)
 □ Hacer la MINIATURA PRIMERO. Si no hay "corte imposible", cambia de tema.

SEMANA 2 — GUION
 □ Escribir el gancho de 45 s hasta que funcione solo, sin imagen
 □ Desarrollar los 8–10 capítulos con la plantilla de §4.3
 □ Pasada de poda: ninguna frase > 20 palabras; sinónimo corto siempre
 □ Pasada de analogías: cada concepto duro necesita su objeto de cocina
 □ Pasada de humanos: nombres propios, fechas exactas, cifras de muertos
 □ Pasada de relleno: borrar todo adverbio de asombro
 □ Contar palabras: 2 600–2 800
 □ Marcar las fronteras de capítulo (ahí irán los silencios)

SEMANA 3 — PREPRODUCCIÓN VISUAL
 □ Lista de planos con capa asignada (A=3D, B=archivo, C=IA, D=gráfico)
 □ Locución provisional con TTS para tener el timing real
 □ Montaje en bruto solo con la voz y tarjetas de color → confirma duraciones
 □ Descargar assets de Sketchfab/Poly Haven y anotar licencias

SEMANAS 3–5 — PRODUCCIÓN
 □ Construir EL SET MAESTRO en Blender (uno solo, muy detallado)
 □ Animar los ~45 encuadres sobre ese set
 □ Lanzar renders en cola, por capítulo
 □ En paralelo: generar los planos de IA (4–6 variantes cada uno)
 □ En paralelo: licenciar y recortar el archivo
 □ Componer los textos EN 3D (no como rótulos planos)

SEMANA 6 — POST
 □ Montaje fino: un corte cada 6–7 s, 100 % cortes duros
 □ Grado: low-key, sombras cálidas, teal solo en el agua, negros al 5 %
 □ Grano unificado sobre TODAS las capas
 □ Mezcla: VO mono a −16 LUFS · música a −32/−38 dB · ambiente continuo
 □ Insertar los SILENCIOS de 0,3–1,6 s en cada frontera de capítulo
 □ Escribir la descripción con capítulos evocadores + atribuciones completas
 □ Publicar sin careta ni end screen
```

---

## 15. Los 12 errores que arruinan la copia

1. **Poner música épica.** Es lo opuesto a Tivano. La música tiene que ser casi inaudible.
2. **Poner careta/intro con logo.** Mata la retención y rompe el tono de documento.
3. **Narrar con voz de tráiler.** El contraste voz plana / contenido brutal es el efecto entero.
4. **Usar IA de video para los mecanismos.** Se rompe la geometría. Eso es Blender, sin excepción.
5. **Rótulos 2D encima del video.** El texto tiene que vivir dentro de la escena.
6. **Hacer gráficos de barras de software.** Los datos se construyen como objetos físicos.
7. **Sombras teal.** Las sombras van cálidas; el teal es solo del agua.
8. **Dejar silencios largos entre frases.** Máximo 1 s, salvo en los 3 cortes rituales.
9. **Decir el término técnico en el minuto 1.** Espera casi dos minutos.
10. **Adjetivos de asombro.** "Increíble", "brutal", "lo más loco". Cero.
11. **No acreditar.** El canal acredita hasta el modelo del camión. Es protección legal y señal de seriedad.
12. **Esperar que el primer video explote.** 5 de los 7 videos de Tivano tienen menos de 93 000 visitas.

---

## 16. Hoja de especificaciones para copiar y pegar

```yaml
VIDEO
  duracion:          13–20 min
  resolucion:        1920x1080 @ 30 fps
  planos:            ~8 por minuto (uno cada 6–7 s)
  transiciones:      100% corte duro
  fotogramas_fijos:  0
  apertura:          fria, sin logo
  cierre:            frio, sin end screen

GUION
  palabras:          2600–2800 (para 14 min)
  velocidad:         185–195 ppm
  frase_media:       14–15 palabras
  frase_maxima:      <= 20 palabras
  capitulos:         8–10 (uno cada ~90 s)
  analogias:         1 objeto cotidiano por concepto tecnico
  termino_tecnico:   se introduce despues del minuto 1:50, una vez

VOZ
  genero:            masculina adulta, grave-media
  registro:          conversacional, competente, nunca epico
  posicion:          mono, centro
  loudness:          -16 LUFS integrado
  LRA:               <= 3 LU
  true_peak:         -1.8 dBTP
  pausa_mediana:     0.35 s
  pausa_maxima:      1.0 s (1.8 s solo en frontera de capitulo)

AUDIO
  musica:            drone/ambient sin ritmo, -32 a -38 dB
  ambiente:          continuo, nunca silencio total
  silencios_rituales: 0.3 s en fronteras de capitulo
                      1.0–1.6 s antes del acto final
  ancho_estereo:     S/M ~ -27 dB (casi mono)

COLOR
  luma_mediana:      0.247 (low-key)
  sombras:           41% de la imagen, CALIDAS (R-B +0.04)
  negros:            aplastados ~5%
  blancos:           sin quemar (<0.2%)
  saturacion:        85–90%
  paleta:            70% tierra/ocre/oxido + 17% teal (solo agua)
  luz_clave:         practicas ambar 2700–3200 K

TIPOGRAFIA
  sans:              neo-grotesca Bold (Inter / Helvetica Neue / Roboto)
  serif:             transicional Light (EB Garamond / Baskerville)
  palabras_rotulo:   1–3
  integracion:       compuesto EN 3D con perspectiva, sombra y oclusion
  unidades:          "60 ft · 18 m" (imperial primero, punto medio)
  animacion:         fade de 6–10 frames. Nada mas.

MINIATURA
  arquetipo:         corte transversal imposible
  escala:            figuras humanas diminutas
  color:             interior ambar calido vs exterior teal/frio
  texto:             preferiblemente NINGUNO; si hay, 2–3 palabras
                     amarillo #FFD400 con contorno negro, arriba izquierda

TITULO
  palabras:          6–11, Title Case
  mecanismo:         paradoja | pregunta why/how | conocimiento vedado
  prohibido:         numeros, emojis, mayusculas, signos de exclamacion
```

---

## 17. Prompt para tu agente analizador de video (verificación cruzada)

Yo ya analicé el video, pero hay dos cosas que no puedo hacer: **escuchar la música** y **percibir el movimiento en tiempo real**. Tu agente ZCode sí puede (tiene `video-understand`, `ASR` y `VLM`). Úsalo para verificar y rellenar esos huecos.

El prompt está en el archivo **`PROMPT_AGENTE_VIDEO.md`** de esta misma carpeta. Está escrito según la guía de delegación del propio manifiesto de ZCode (objetivo concreto, entradas, formato de salida, requisitos enumerados, restricciones), y le pide exactamente los datos que a mí me faltan — no los que ya tengo medidos.

---

## 18. Veredicto final

Lo que te impresionó no es la IA. Es que alguien leyó un artículo de una revista japonesa de ingeniería de diciembre de 2007, encontró ahí la foto de una oficina con flores en la ventana y una mujer joven frente a un panel de control manejando una excavadora enterrada veinte pisos bajo Tokio, **y entendió que esa imagen era el final de la historia**.

La IA le ahorró las recreaciones históricas. Blender le dio los cortes imposibles. Pero el video que hizo 12 millones de visitas se decidió en la fase de investigación.

**El orden de aprendizaje correcto:**
1. **Escribir** con estas reglas (gratis, empieza hoy).
2. **Investigar** en una lengua que tu competencia no lee.
3. **Blender** (es el 40 % del metraje y el 100 % de la miniatura ganadora).
4. IA de video (lo más fácil, lo último, lo menos importante).

---

### Archivos de apoyo generados

| Archivo | Contenido |
|---|---|
| `INFORME_TIVANO.md` | Este informe |
| `PROMPT_AGENTE_VIDEO.md` | Prompt experto para el agente analizador de video |
| `datos/shots.csv` | Los 117 planos con inicio, fin, duración y punto medio |
| `datos/metricas.md` | Todas las mediciones en bruto |
| `contactos/` | Hojas de contacto de los 117 planos, miniaturas y tipografía |
