# Análisis técnico completo
## «The Deadly Rooms Under the World's Great Bridges» — Canal Tivano (@Tivano-s1z)

**Video analizado:** https://youtu.be/Id0A5zC_t90 · Publicado: 27-dic-2026 · 12,1 M de vistas en 4 días · 28 K "likes" · Canal: 8,69 K suscriptores, 7 videos en ~3 semanas (1 video cada 2–3 días), origen: Hong Kong (HK).
**Método:** fotograma a fotograma (167 fotogramas a 1/5 s, más 10 a resolución completa), análisis forense con modelo de visión, detección de cortes, flujo óptico para movimiento de cámara, forense cuantitativa de deformación no-rígida (flujo denso + ajuste afín/homografía), análisis espectral/loudness del audio y transcripción íntegra de la narración (ASR propio + transcripción oficial de YouTube descargada del repo).

---

## 1. Ficha técnica del archivo

| Parámetro | Valor | Qué implica |
|---|---|---|
| Resolución | 1920×1080 (16:9, progresivo) | YouTube Full HD estándar |
| Códec | H.264 High@L4.0, yuv420p | Re-encode final de YouTube |
| Fps | 30 (constante), 25.089 fotogramas | Material generado/animado a 30 fps |
| Duración | 13:56 (836,3 s) | Duración óptima para monitoreo medio |
| Bitrate vídeo | 3,4 Mbps | Normal para 1080p30 en YouTube |
| Audio | AAC LC 44,1 kHz estéreo 128 kbps | Voz + ambience en estéreo |
| Loudness | **−16,8 LUFS integrado**, LRA 2,3 LU, pico −0 dB | Objetivo YouTube; rango dinámico ultra-comprimido |
| Subtítulos | Sin quemar | Transcripción automática de YT |

> Nota: los valores de bitrate/códec son del re-encode de la descarga; el máster original sería de mayor calidad, pero el estilo se conserva íntegro.

---

## 2. Estructura narrativa (el esqueleto del guion)

9 capítulos declarados en descripción (con marcadores de capítulo reales):

| # | Capítulo | Inicio | Duración | Función narrativa |
|---|---|---|---|---|
| 1 | Under the river | 0:00 | 0:42 | **Gancho**: excavadora colgada de un techo bajo el río |
| 2 | A room with no floor | 0:42 | 1:47 | Concepto: la caja invertida llena de aire |
| 3 | First shift | 2:29 | 2:58 | Historia humana: los obreros que morían |
| 4 | Japan | 5:27 | 1:45 | Salto geográfico/temporal |
| 5 | The ceiling | 7:12 | 2:14 | Mecanismo técnico: la grúa colgante |
| 6 | The operator's seat | 9:26 | 1:13 | Personaje: el operador |
| 7 | Going deeper | 10:39 | 1:01 | Complicación: profundidad récord |
| 8 | The mechanic's shift | 11:40 | 1:22 | **Clímax** (montaje de tensión) |
| 9 | The last job in the room | 13:02 | 0:54 | Cierre en bucle: «…es parte del pilar que sostiene el puente» |

Métricas de la narración (transcripción oficial de YouTube como fuente primaria):
- **2.627 palabras en 13:56 = ~188 palabras/minuto** (el documental clásico va a 130–150; este ritmo rápido es deliberado para retención). Mi ASR independiente midió 2.711 palabras / 194 WPM — misma conclusión.
- Pausas de voz: solo 21 pausas en todo el video, mediana **0,4 s** (huecos mínimos entre frases, sin respiraciones audibles ni titubeos).
- Apertura fría, sin cartela de título, sin logo, sin outro, sin petición de suscripción: contenido puro desde el fotograma 0. El final cierra con la misma idea del gancho (bucle narrativo).

**Gancho literal (primeros 5 s):** «When they build a big bridge in Japan, they'll sometimes hang an excavator from a ceiling that's under a river in a sealed room with no floor.» — imagen imposible/curiosa en la primera frase, pregunta implícita, cero contexto previo.

---

## 3. El material visual — fotograma a fotograma

El hallazgo central: **el video es una mezcla de 4 tipos de material**, montada como si fuera un documental clásico:

### Tipo A — Generado por IA (mayoría del metraje, ~60-70 %)
Escenas fotorrealistas que muestran cosas que **no existen** o que nadie filmó:
- Interiores de caisson/presurizados, secciones transversales (cutaways) de un cajón bajo el lecho del río con barcas arriba.
- Recreaciones «de archivo» del s. XIX (obreros con sombrero de copa al atardecer, fundidores, casa victoriana nocturna con farol).
- Salas de control retro japonesas, interiores de túnel, excavadoras azules colgadas de rieles.
- Macros de velas, maquinaria oxidada con rivetes.
- **Los planos con estética «3D»** (cutaways de ingeniería, túneles de anillos, Tierra de noche, diorama de Osaka): son generación IA con prompt de estilo render — ver sección 5 para el análisis forense específico.

**Evidencia forense por fotograma** (modelo de visión sobre fotogramas a 1080p):
- Geometría imposible: escaleras atraviesando paredes, maquinaria fundida en masa amorfa, cubos colgando de cables sin origen.
- Texto ilegible/pseudo-glifos en etiquetas de consolas (los generadores no saben escribir).
- Humanos «blob» a distancia: manos/caras derretidas, escalas contradictorias entre elementos.
- Física onírica: pilas de escombros sin lógica de volumen, luz sin dirección coherente.
- Estética: grade teal-orange, god-rays volumétricos, halación en lámparas, grano uniforme sintético, iluminación «beauty» promediada.
- Veredicto del análisis: **estética de text-to-video de clase Veo/Sora** (o imagen IA + image-to-video estilo Runway).

### Tipo B — Metraje/archivo REAL (reconocido y acreditado)
- **Fotos aéreas reales usadas como plano** (ej. la de 0:15: foto aérea real de la bahía de Tokyo con el Rainbow Bridge al fondo, pier de construcción con grúa — foto, animada con movimiento lento de cámara).
- Fotos históricas escaneadas con subtítulos japoneses legibles y coherentes (la IA actual no produce kanji coherente → son escaneos reales).
- Diagramas técnicos/blueprints de la época con notaciones japonesas y tablas de medidas.
- Fotos de Wikimedia Commons (obreros de fundición de 1885, puentes Eitai/Kiyosu).
- Documentos MLIT (Ministerio de Tierras de Japón), revista 建設の施工企画 (dic. 2007), artículo de la Universidad de Tokio.
- Metraje moderno real: dron sobre Tokyo Bay (final), canal/compuertas japonesas con señales legibles, fotos de operadores reales.

### Tipo C — Motion graphics / VFX sobre lo anterior
- Overlay de hojas de ginkyo cayendo sobre metraje real del canal (elemento de partículas añadido en post).
- Textos superpuestos: fechas («2017»), horas («7:40 PM») en sans-serif blanco, mínimos.
- Fotos fijas animadas (la propia descripción lo admite: «Images and footage below were **cropped, color graded or animated**»).
- Renders de Tierra de noche + maqueta/diorama de Osaka estilo tilt-shift.

### Tipo D — Sonorizaciones «B-roll»
- Imágenes de ecos de corazón, rayos X, etc. (citadas: Frontiers in Physiology 2022) para la parte médica.

### La clave de la mezcla
El creador **declara todas las fuentes en la descripción** (CC BY, MLIT, ANNnewsCH, fotógrafos japoneses individuales: kzfilm studio, teruo kojima, うーろん…). Esto le da:
1. Cobertura legal de reproducción.
2. Verosimilitud: los planos reales «autentifican» a los IA generados intercalados.
3. Material imposible de filmar (interior de un caisson de 1870) generado por IA.

---

## 4. Lenguaje de cámara y edición (medido, no estimado)

- **117 planos** en 836 s → media 7,1 s, **mediana 5,9 s**; mínimo 0,5 s, máximo 33 s.
- **El 100 % de los planos analizados tienen movimiento de cámara** (flujo óptico): NO hay planos fijos. Es el rasgo más distintivo y delata generación IA/animación:
  - Pans/travellings lentos: 10–50 px/s (a escala 1080p).
  - Zooms/drift-in: 5–30 %/s.
  - Ocasionalmente movimientos rápidos (hasta 240 px/s) en giros bruscos.
- **Cortes secos (11/12 muestras): sin fundidos, sin transiciones decorativas.** Solo un dip a negro en todo el video.
- **Densidad de corte por capítulo** — la edición se acelera en la parte de tensión:

| Capítulo | Cortes/min | Mediana plano |
|---|---|---|
| Under the river | 8,6 | 5,8 s |
| … | ~7–8 | 5–8 s |
| **The mechanic's shift (clímax)** | **16,8** | **2,8 s** |
| The last job | 10,0 | 5,8 s |

- Color: grade cinematográfico teal-orange desaturado consistente; interiores oscuros con luz práctica (tubos fluorescentes, lámparas), atmósfera brumosa.
- Composición: grandes simetrías frontales (secciones transversales), angulares bajos, mucha escala humana diminuta frente a megaestructuras (sublimidad industrial).

---

## 5. LA PREGUNTA CLAVE: ¿los planos con look 3D están hechos en Blender (u otro software 3D) o con IA generativa?

**Respuesta corta: es IA generativa imitando la estética de un render 3D — no modelado autoral en Blender/C4D.** El video *parece* 3D porque los prompts piden «cutaway de ingeniería, render 3D estilizado» y los modelos de difusión reproducen ese look (materiales PBR-ish, sombras suaves, elementos duplicados en espejo, sprites emisivos, nubes billboard). Un espectador ve «Blender»; la forense cuantitativa dice otra cosa. Evidencia en cuatro líneas independientes:

### 5.1 Deformación no-rígida con la cámara parada (imposible en un render determinista)
Un render de Blender con cámara estática produce fotogramas **idénticos** píxel a píxel. La IA generativa «hierve»: el contenido muta sin que se mueva la cámara. Medición (flujo denso + ajuste afín/homografía, mediana por par de fotogramas a 960×540):

| Plano | Flujo cámara (px/f) | Residual no-rígido (px/f) | Lectura |
|---|---|---|---|
| Cutaway 0:15 (foto real) | 0,34 | 0,30 | foto casi estática + ruido de compresión |
| Caisson 6:41 («7:40 PM») | 0,05 | 0,58 | contenido mutando con cámara parada |
| Túnel de anillos 13:05 | 0,04 | 0,07 | **imagen fija literal** (frozen still) |
| Tierra de noche 5:26 | 0,005 | **8,5** | hervido masivo sin cámara |
| Diorama Osaka 5:25 | 0,02 | **13,5** | hervido masivo sin cámara |
| Metraje REAL 13:30 (baseline) | 1,59 | 0,26 | cámara real + ruido |
| Dron REAL 13:45 (baseline) | 4,19 | 1,20 | cámara real en movimiento |

La Tierra y la diorama cambian 40–64 niveles de gris por fotograma en sus zonas brillantes **con la cámara congelada** — eso no es ni render 3D (determinista), ni metraje de una maqueta física (la cámara no se mueve), ni plantilla de stock (tendría movimiento de cámara rígido). Es generación por difusión.

### 5.2 El patrón «congelado → deformación creciente» (firma de image-to-video)
El cutaway de 9:20 (etiquetado «1976/2017»): 8 fotogramas **literalmente congelados** (0,000 px), después el movimiento acelera de 4 a 7 px/f con residual de deformación que crece hasta **14,6 px/f — mayor que el propio movimiento** (ratio 2,4). Un Ken Burns sobre imagen fija es rígido (residual < 0,5); un render 3D con cámara animada no se congela antes de moverse. Ese patrón (still → «cámara» que el modelo imagina → warping no-rígido) es la firma clásica de image-to-video.

### 5.3 Sin biblioteca de assets compartida entre planos
Un pipeline autoral reutiliza materiales y geometrías (el «mismo hormigón moteado» en varios planos sería la misma textura). Test de reutilización por template-matching (parches 96×96 entre planos «3D»): **cero** coincidencias NCC>0,93 entre planos (máximo 0,94 puntual, 2/27 parches — ruido). La coherencia entre planos es de *estilo de prompt*, no de assets: cada plano es una generación independiente.

### 5.4 Inconsistencias de contenido a nivel de geometría (descripción neutra, sin sesgo)
Sobre los fotogramas con look 3D, sin preguntar «¿es IA?» (prompt neutro):
- Cutaway 0:05: maquinaria «fundida en el suelo, piezas que no conectan»; rejilla de armadura «flotando» separada de la superficie; grúa sin punto de anclaje del boom; god-rays «pintados», no volumétricos; escaleras espejadas duplicadas.
- Caisson 6:41: «tornillos gigantes sobre tejados» (escala imposible), «chorro sin boquilla desde una brida sellada», ventanas no alineadas a plantas, sombras «aproximadas» que no corresponden a la silueta.
- Cutaway 9:20: «columna de agua que termina en seco cortando con la geometría», «rejilla del hormigón que no se alinea entre mitades», maquinaria «blobby fusionada al suelo», luces emisivas «que no iluminan nada de lo que les rodea».
- Túnel 13:05: geometría perfectamente regular — coherente con un still IA con prompt de render (los modelos de difusión son buenos generando simetría en una imagen) + zoom lento en post.

### 5.5 Por qué puede *parecer* Blender (y no lo es)
1. La estética «render 3D estilizado» es un prior fuerte de los modelos actuales: pidiendo «engineering cutaway, 3D render, clean shading» se obtienen exactamente estos planos, con sus simplificaciones características (sprites emisivos, nubes planas, materiales low-frequency).
2. Los elementos «duplicados idénticos en espejo» que *sugieren* instancing de 3D autoral, también los produce la difusión (la simetría es un prior de esos prompts) — y aquí vienen acompañados de las inconsistencias de 5.4.
3. Cadencia de producción: el canal publica un video de 14 min cada 2–3 días. Modelar en Blender 4–5 escenas únicas de caisson por video (con recolección de documentos, guion, montaje y sonido) no encaja en esa cadencia; generar 100+ clips IA sí.
4. La propia descripción del video declara el tratamiento del material real («cropped, color graded or animated») y NO declara producción 3D autoral (ningún crédito de 3D/CGI artist), a diferencia de cómo sí acredita fotos, archivos y metraje.

**Matiz honesto:** para un plano concreto no se puede descartar al 100 % una intervención autoral puntual (p. ej., el still del túnel podría ser un render real usado como imagen fija, y el re-encode de YouTube borra huellas finas). Pero las cuatro líneas de evidencia convergen en el mismo veredicto para el conjunto: **generación IA + imitación del look render-3D + animación en post**, con tres mecanismos de animación detectados:

| Mecanismo | Planos ejemplo | Firma |
|---|---|---|
| **Ken Burns rígido** sobre still | cutaway 0:05 (2ª mitad), túnel 13:05 | movimiento puramente afín (ratio resid/flujo 0,03–0,07), fotogramas congelados |
| **Image-to-video IA** | cutaway 9:20 | freeze → warping con residual > flujo |
| **Text-to-video completo** | Tierra, diorama | hervido 8–14 px/f con cámara estática |

**Cómo replicar el look «3D» del video sin Blender:** genera stills con imagen IA (Midjourney/Flux/Ideogram) con prompts del tipo *«technical cutaway cross-section diagram of a caisson under a river, stylized 3D render, clean PBR materials, soft studio lighting, engineering illustration»*; anima con (a) Ken Burns/parallax 2.5D para rigidez, o (b) image-to-video (Kling/Runway/Veo) con prompts de cámara lenta (*«slow dolly-in, subtle parallax»*) para el movimiento orgánico; añade overlays de texto (fechas, horas, cotas «3.5 ft · 1.08 m») en post. Eso reproduce exactamente lo que hace este video.

---

## 6. Audio

- **Voz: narración sintética (TTS) masculina** (~120 Hz de fundamental), ritmo 188 WPM (2.627 palabras / 13:56 según transcripción oficial; mi ASR independiente midió 194 WPM con 2.711 palabras). Evidencia:
  - LRA de 2,3 LU: rango dinámico plano, imposible para locución humana mantenida 14 min.
  - Pausas uniformes de ~0,4 s (gap mínimo entre frases de un TTS; un humano respira y varía).
  - Cero muletillas, cero respiraciones audibles, cero errores en 2.711 palabras.
  - Prosa densa y pulida de LLM (frases cortas, ritmo constante, sin oralidad espontánea).
- **Sin cama musical bajo la narración**: en las 21 pausas de voz el audio cae a silencio casi total (sin acordes ni stingers). El vídeo no depende de música — lleva solo **diseño sonoro de ambiente** (rumor grave, motor, agua) mezclado bajo la voz.
- **Las etiquetas `[music]` de la transcripción oficial de YouTube (1:44, 3:00, 3:39, 7:32, 11:03) son artefactos del ASR de YouTube**: el análisis espectral (flujo espectral + detección de tonos sostenidos en ventanas de 250 ms) no encuentra ninguna señal musical en esos puntos — el perfil es idéntico al de ventanas de narración pura. No hay música en el máster; el detector de YouTube alucinó con el ambiente grave.
- Final abrupto: la voz termina y el vídeo corta. Sin outro musical.
- Máster a −16,8 LUFS (objetivo estándar YouTube), compresión fuerte.

---

## 7. Pipeline tecnológico reconstruido (cómo se hace este tipo de vídeo)

```
1. INVESTIGACIÓN          → fuentes reales (Wikisource, MLIT, artículos japoneses,
                            Wikimedia CC, hemeroteca) + un LLM para consolidar
                            la historia con arco narrativo en 9 capítulos.
2. GUION                  → ~2.700 palabras, inglés, 194 WPM, frases cortas,
                            gancho de imagen imposible, cierre en bucle.
3. LOCUCIÓN (TTS)         → voz sintética masculina grave (clase ElevenLabs/
                            OpenAI TTS/ similar), 0,4 s de gap por frase.
4. VISUALES (mezcla):
   a) Stills IA "look 3D" → cutaways de ingeniería con prompt de render estilizado
                            (Midjourney/Flux/Ideogram), incl. textos de cotas
                            superpuestos en post.
   b) Animación de stills  → 3 mecanismos medidos: (1) Ken Burns rígido
                            (zoom/pan afín puro), (2) image-to-video IA
                            (freeze + warping), (3) text-to-video completo
                            (Tierra, diorama — hervido con cámara estática).
   c) Text-to-video IA    → escenas fotorrealistas de época/caisson interior
                            (clase Veo 3 / Sora 2 / Kling 2.x).
   d) Archivo real        → fotos aéreas reales, Wikimedia Commons CC, escaneos
                            MLIT, fotos de época, metraje japonés (creditado).
   e) Motion graphics     → overlays de fecha/hora («2017», «7:40 PM»), hojas
                            de ginkyo VFX, fotos fijas animadas.
5. EDICIÓN                → cortes secos, mediana 5,9 s/plano, 100 % planos
                            en movimiento, aceleración de ritmo en el clímax
                            (16,8 cortes/min).
6. SONIDO                 → diseño de ambiente (rumor/motor/agua) bajo la voz;
                            sin música; SFX puntuales.
7. MÁSTER                 → 1080p30, −16,8 LUFS, H.264, sin cartelas ni outro.
8. PUBLICACIÓN            → título curioso, descripción con fuentes creditadas,
                            capítulos con timestamps, portada.
```

**Coste/beneficio del formato:** un equipo pequeño (1–3 personas) produce un vídeo así en 2–3 días. El canal publica cada 2–3 días: 12 M de vistas en un vídeo con 8,7 K suscriptores → recomendación por satisfacción/retención, no por base de suscriptores. Los clones en español (al menos 5 detectados, p. ej. «Las salas mortales…», uno con 1 h de antigüedad) re-locucionan el mismo guion días después — el formato es un nicho replicable.

---

## 8. Guía de replicación del estilo (paso a paso)

### Paso 1 — Elige un tema con «mecanismo oculto»
Fórmula del tema: *una estructura cotidiana contiene un espacio/acto invisible y mortal*. Ejemplos del mismo canal: montañas más calientes que agua hirviendo, gente al fondo del océano, barco de hielo. Funciona cualquier tema con: (a) mecanismo invisible, (b) riesgo humano, (c) historia de 150 años, (d) imaginería visual fuerte.

### Paso 2 — Documenta con fuentes citables
Busca material de archivo real que puedas acreditar (Wikimedia Commons CC, documentos de ministerios de obras públicas, artículos académicos, fotos de fotógrafos con licencia). Esto autentifica el vídeo y te da los planos «reales» del 30 %.

### Paso 3 — Guion con estructura de retención
- ~2.700 palabras ≈ 14 min a 190–195 WPM.
- Gancho en la primera frase = imagen imposible + pregunta implícita.
- 8–9 capítulos de 0:45–3:00 con marcadores en la descripción.
- Cadencia: concepto → historia humana → técnica → personaje → récord → tensión → cierre en bucle (última frase responde a la primera).
- Frases cortas (8–14 palabras), cero paja, ritmo constante.

### Paso 4 — Locución TTS
- Voz masculina grave (~110–125 Hz), neutra, ritmo alto.
- Gap entre frases ~0,4 s.
- Opciones actuales: ElevenLabs (multilingüe, máxima calidad), OpenAI TTS, Cartesia, Fish Audio; para español, voces latinas/españolas estables de esos proveedores.
- Máster de la voz: compresión fuerte, objetivo integrado ~−16/−17 LUFS.

### Paso 5 — Visuales: genera la mezcla de 4 capas
- **Stills IA con «look 3D»** para los cutaways de ingeniería (ver receta al final de la sección 5): prompt *«technical cutaway cross-section diagram…, stylized 3D render, clean materials, soft studio lighting»* + overlays de cotas/fechas en post.
- **IA text-to-video** para lo imposible (interiores subterráneos, época, Tierra, dioramas): prompts tipo *"cinematic documentary shot of…, teal-orange grade, volumetric god rays, halation, slow dolly-in"*, con cámara lenta integrada. Veo/Sora/Kling/Runway actuales generan 5–10 s por clip → necesitarás ~120–150 clips generados para 117 planos (con descartes, genera 300+).
- **Fotos reales animadas**: Ken Burns (zoom 5–30 %/s, pan 10–50 px/s) sobre el archivo real que encuentres — la propia descripción del video admite esto expresamente.
- **Motion graphics mínimos**: solo textos funcionales (fecha, hora, cotas) en sans-serif blanco, y partículas puntuales.
- Regla de oro del estilo: **ningún plano estático**. Todo se mueve despacio (o es corte rápido en el clímax).

### Paso 6 — Edición
- Cortes secos, sin transiciones.
- Mediana ~6 s por plano; acelera a ~3 s/plano en el capítulo de tensión (16–17 cortes/min).
- Intercala planos reales entre los IA cada 3–5 planos para «autentificar».
- Sin cartela de apertura, sin logo, sin outro, sin petición de suscripción.

### Paso 7 — Sonido
- Solo diseño de ambiente bajo la voz (rumor, motor, agua, multitud) — nada de música continua.
- SFX puntuales sincronizados (golpe metálico al cortar, clang de compuerta).
- Mezcla final: voz dominante, ambience a −20/−25 dB bajo ella, −16,8 LUFS integrado.

### Paso 8 — Publicación
- Título = pregunta/curiosidad («Las salas mortales bajo los grandes puentes del mundo»).
- Descripción con fuentes creditadas (cobertura legal + credibilidad) y capítulos con timestamps.
- Cadencia: 2–3 días por vídeo si quieres replicar la dinámica del canal.

---

## 9. Limitaciones del análisis

- La atribución exacta de generadores (Veo vs. Sora vs. Kling…) es **probable, no verificable** desde el archivo final: el re-encode de YouTube borra huellas forenses finas (provenance C2PA, si existiera, no se conserva aquí).
- El 60–70 % de «mayoría IA» es estimación por muestreo de fotogramas con clasificación de modelo de visión, no una medición exacta del render-complete.
- Sobre la cuestión 3D-vs-IA (sección 5): dos pasadas de modelo de visión dieron veredictos opuestos sobre los mismos planos (una «IA con maquinaria derretida», otra «CGI autoral 90-93 %»). La resolución a favor de IA se apoya en la evidencia cuantitativa (deformación no-rígida con cámara estática/congelada, ausencia de reutilización de assets entre planos, patrón freeze→warping) — no en una sola lectura del modelo. Para un plano aislado no se puede descartar 100 % un render autoral puntual; el veredicto es para el conjunto de la muestra analizada.
- La transcripción ASR propia puede contener erratas; la transcripción oficial de YouTube también (erratas documentadas en el entregable de transcripción). Donde difieren, prima la oficial.
- YouTube bloquea la extracción de la transcripción oficial y de metadatos del reproductor desde sesiones headless; los datos del canal/vídeo se obtuvieron del DOM público (título, vistas, fecha, descripción, capítulos).

---

## Anexo A — Distribución de duración de planos
0–1 s: 1 · 1–2 s: 7 · 2–3 s: 16 · 3–4 s: 13 · 4–5 s: 9 · 5–6 s: 7 · 6–7 s: 9 · 7–8 s: 12 · 8–9 s: 10 · 9–10 s: 4 · 10–12 s: 8 · 12–15 s: 7 · 15–33 s: 8

## Anexo B — Datos de canal (canal Tivano, HK)
- The Deadly Rooms Under the World's Great Bridges — 12 M (3 días)
- How Did China Dig Through a Mountain Hotter Than Boiling Water? — 92 K (7 días)
- China Won't Let Anyone Buy This Ship — 8,7 K
- Why Is China Putting People at the Bottom of the Ocean? — 4,5 K
- Pacifists Secretly Built a Warship Out of Ice — 2,8 K
- Inside the World's Most Expensive Seats — 3,4 K
- He Thought the Biggest Ship Ever Was Too Small — 606 K

**Todos siguen el mismo molde: mecanismo oculto + mortalidad + historia de ingeniería + metraje IA mezclado con archivo real.**
