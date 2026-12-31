Para que un agente de IA te genere videos largos de 12 a 15 minutos, lo más importante es entender una regla de oro: ninguna tecnología genera 15 minutos coherentes de una sola vez. Ni el mejor agente va a hacer un "clic" y escupir un video perfecto de 15 minutos.

Lo que el agente hace mejor es dirigir una línea de ensamblaje (un pipeline) donde el video se divide en bloques pequeños (escenas de 10 a 30 segundos), se generan por separado y luego se unen con código.

Según el hardware que tienes (tu ASUS ROG G750JW con 16 GB de RAM en Windows) y lo que ya sabes manejar con código y automatización, estas son tus 3 mejores rutas para lograrlo:

Opción 1: La ruta de Código 100% (Remotion o Three.js + Python/FFmpeg)
Esta es la opción más estable, barata y automatizable para un agente.

Qué es: En lugar de renderizar un video pesado en 3D o editar a mano, el agente escribe código (HTML/CSS/React con Remotion, o Three.js para gráficos 3D simples, partículas y fondos dinámicos) donde todo es programático.

Cómo funciona el flujo del agente:

El agente divide el guion de 15 minutos en ~30–40 escenas y genera un archivo JSON con los tiempos exactos (basado en el audio de la locución y los timestamps de Whisper).

Para cada escena, genera el código visual (subtítulos animados, gráficos, zooms a imágenes de stock o fondos en Three.js).

Un script en tu PC renderiza todo automáticamente y FFmpeg lo ensambla en el .mp4 final.

Por qué te conviene: Es muy liviano para tu notebook, el agente tiene control matemático exacto de cada milisegundo y, si una escena queda mal, solo corriges ese bloque de código y no pierdes todo el video.

Opción 2: Blender controlado por Python (bpy)
Ideal si buscas un estilo visual 3D consistente, escenarios virtuales o personajes tipo caricatura/low-poly.

Qué es: Blender tiene una API de Python completa. Un agente no necesita "mover el mouse" en la interfaz: puede escribir scripts en Python que crean objetos, iluminan, mueven la cámara y disparan el render.

Cómo funciona el flujo del agente:

Preparas 1 o 2 escenarios base (un estudio, un fondo oscuro, una habitación) y el agente solo cambia las cámaras, los textos 3D y las animaciones.

El agente genera un script por escena y ejecuta Blender en modo consola (blender --background --python escena_01.py).

Clave de rendimiento: Obliga al agente a usar el motor Eevee (tiempo real) y una resolución de 1080p a 24 o 30 fps.

Por qué te conviene: Tiene una estética mucho más cinematográfica que el código plano. El contra: Renderizar 15 minutos en 3D en un portátil consume tiempo; tendrás que dejarlo renderizando por tandas o usar escenas cortas reciclables.

Opción 3: El Híbrido "Faceless" (Stock/IA + Motion Graphics + Python)
La fórmula más rápida para canales de YouTube largos (como los de misterio, historia o psicología).

Qué es: Mezclar clips de stock (Pexels), imágenes generadas por IA estáticas con efecto Ken Burns (zoom/paneo lento) y solo usar Three.js o Blender para las transiciones o gráficos explicativos clave.

Cómo funciona el flujo del agente:

El agente procesa el guion y el audio con timestamps.

Asigna a cada frase un tipo de recurso: clip_stock, imagen_ia_con_zoom, o grafico_codigo.

MoviePy o FFmpeg unen los 15 minutos en pocos minutos de procesamiento.

Por qué te conviene: Es la opción más rápida para producir volumen sin quemar tu PC ni pagar APIs de video carísimas.

¿Qué te recomiendo hacer hoy? (Comparativa)
Si buscas...	Usa este motor	Por qué
Máxima velocidad y control total	Opción 1 (Remotion / Three.js)	El agente programa muy bien y el render no mata tu RAM.
Look 3D / Estilo animado único	Opción 2 (Blender + bpy)	Creas plantillas una vez y el agente solo anima las cámaras y textos.
Videos tipo documental / YouTube largo	Opción 3 (Híbrido con FFmpeg)	Combina imágenes, clips y gráficos solo donde realmente aportan.

El secreto para que no falle: No le pidas al agente "hazme un video de 15 minutos". Arma una estructura en tu proyecto donde el agente trabaje sobre un timeline.json. Ese archivo debe decir: "Del segundo 0 al 15: audio X + escena visual Y + subtítulo Z". Si separas el guion, el audio y el render visual en fases, cualquier agente moderno podrá generar tus videos largos de forma predecible.

¿Qué estilo visual tienes en mente para esos videos (ej. documentales con clips e imágenes, animación tipo explicador con gráficos/texto, o un personaje/escenario 3D)? Con eso podemos definir la arquitectura exacta de carpetas y scripts para que se la pases al agente.

------
El video de referencia (The Deadly Rooms Under the World's Great Bridges de Tivano, ~14 min) no es "IA generativa de video de principio a fin": es un documental técnico narrado armado con material de archivo, fotografías históricas, diagramas/planos de ingeniería, recortes, corrección de color y animaciones sencillas (paneos, zoom, capas y cortes de sección). Para reproducir ese formato con un agente, la mejor opción es la Opción 3 (Híbrido con FFmpeg/Python) combinada con diagramas/planos generados por código (no Three.js ni Stop-Motion como base).

Por qué ese formato encaja con un pipeline de agente
Ritmo guiado por locución: la estructura avanza por capítulos cronológicos y técnicos (por ejemplo, del problema del cajón neumático en [00:42] a la descompresión en [04:46] y la automatización en [09:26]), donde la imagen ilustra el concepto en lugar de competir con el texto.

Reutilización de piezas: el propio crédito del video muestra recortes, color grading y animaciones sobre fotos históricas, informes técnicos y mapas. Un agente puede mantener coherencia visual mucho mejor si ensambla planos estáticos/animados por escena que si intenta inventar 14 minutos de 3D continuo.

Dónde entran Blender y Three.js: solo como insertos puntuales (un corte esquemático simple o un movimiento de cámara sobre un diagrama), nunca como motor principal de todo el metraje.

Qué sí y qué no delegar a un agente (ej. Astra / flujo agéntico)
Sí delegable: investigación de fuentes públicas/CC, guion dividido en bloques con marcas de tiempo, selección/descarga de recursos, generación de un timeline.json (escena, duración, recorte, Ken Burns, subtítulos, música/SFX), scripts de montaje con FFmpeg y revisión de continuidad.

No delegable sin fricción: atribución legal automática y verificación de licencias (en el video de referencia figuran CC BY, CC BY-SA, organismos públicos y archivos institucionales), además del pacing editorial y el tono de narración.

Pipeline práctico para replicar el estilo (12–15 min)
Guion y capítulos: redactar el texto por segmentos cortos (15–40 s) con notas de qué plano documental o diagrama necesita cada frase.

Locución y alineación: generar la voz en off y extraer tiempos por frase/palabra para fijar la duración exacta de cada bloque.

Banco de planos por escena: combinar fotos históricas, mapas/esquemas técnicos y 1–2 cortes simples (si hace falta, renderizados en lote); aplicar encuadre, color grading uniforme y movimiento suave.

Ensamblaje determinista (timeline.json + FFmpeg): que el agente escriba o actualice el manifiesto de escenas y un script reproducible que renderice por bloques y concatene al final (así podés rehacer solo un minuto sin tocar el resto).

Control de calidad: revisar marcas de agua, legibilidad de textos/diagramas, picos de audio y créditos finales antes de publicar.

Si querés avanzar, armamos el esquema exacto del timeline.json y los criterios de selección de planos para tu primer piloto de 2 minutos.
------------

No te equivocas en lo que percibes visualmente, pero sí hay un matiz clave. Para ver cómo está hecho el video de verdad, conviene separar las dos capas que usa Tivano (y casi todos los canales de documentales de ingeniería modernos como Real Engineering o Neo):

1. ¿Qué es lo que SÍ parece hecho en 3D (Blender / CAD)?
Esos cortes transversales limpios del cajón neumático bajo el río, la excavadora colgada de los rieles en el techo y la cámara entrando al pozo casi seguro están hechos con modelado 3D (Blender, Cinema 4D o CAD/Unreal) o con animación 2.5D en After Effects (capas planas puestas en un espacio 3D con cámara virtual).

El truco es que no modelan un mundo realista de 14 minutos:

Arman 1 solo modelo 3D maestro (el cajón con el techo, las paredes, el río arriba y la excavadora).

A ese mismo modelo le sacan 15 o 20 tomas distintas cambiando solo el ángulo de cámara, ocultando una pared (corte transversal) o moviendo una pieza simple (como el brazo de la excavadora o el nivel del agua).

2. ¿Qué NO está hecho en 3D?
El propio autor en la descripción del video aclara que gran parte del metraje son fotos históricas, recortes y videos de archivo (de Wikimedia Commons, MLIT de Japón, empresas constructoras como Oriental Shiraishi, etc.) a los que les hizo color grading, recorte y animación suave (tipo zoom/paneo).

Es decir: el video mezcla ~30%–40% de escenas/esquemas 3D (o 2.5D) para explicar cómo funciona la máquina por dentro, y ~60%–70% de archivo real animado para contar la historia y darle credibilidad.

¿Qué significa esto para tu objetivo con el agente (Astra 6.3)?
Si te gusta ese look de "maqueta 3D limpia", sí puedes pedirle al agente que use Blender o Three.js, pero siguiendo la estrategia inteligente de ese video:

No le pidas 14 minutos de 3D distinto.

Pídele 1 sola escena/maqueta reutilizable por tema (por ejemplo, en Blender con Python bpy, o en Three.js si es más geométrico/esquemático).

El agente graba varias tomas cortas de esa misma maqueta (vista general, zoom al mecanismo, corte lateral) y en el montaje final con FFmpeg/Python las intercala con imágenes, gráficos y clips de archivo.

Así consigues exactamente la misma sensación visual de alto nivel, sin que el agente se vuelva loco ni tu PC tarde días renderizando.
----------
Para que el agente arme escenas 3D reutilizables y las mezcle con archivo en FFmpeg sin perder coherencia ni saturar tu PC, el diseño debe separar activos fijos, coreografía de cámara y montaje determinista. En un flujo de trabajo en Windows con Python y FFmpeg, conviene que el agente nunca edite un video entero de 14 minutos a ciegas; debe producir piezas pequeñas verificables.1. Estructura de carpetas del proyectoproyecto_video/
├── assets/
│   ├── 3d_masters/          # 1 modelo .blend o escena base por concepto (ej. caisson_base.blend)
│   ├── archive/             # Fotos históricas, planos, recortes y clips CC/públicos
│   ├── audio/               # Locución base (WAV), música, SFX
│   └── overlays/            # Títulos, cotas, flechas, mapas
├── renders/
│   ├── 3d_shots/            # Tomas cortas (PNG o ProRes/MP4 sin audio) de cada cámara/corte
│   ├── ken_burns/           # Planos de archivo ya encuadrados y coloreados
│   └── segments/            # Bloques montados de 15–45 s
├── scripts/
│   ├── build_3d_shots.py    # Lanza Blender en consola (--background --python) o captura Three.js
│   ├── prep_archive.py      # Recorte, color grading y paneos con FFmpeg
│   └── assemble_final.py    # Lee timeline.json, arma segmentos y concatena
├── timeline.json            # Contrato único entre el agente y el renderizador
└── attributions.md          # Registro obligatorio de fuentes y licencias
2. Contrato timeline.json (qué debe escribir el agente)El agente no debe "escribir el video"; debe rellenar un manifiesto por bloques con duración derivada del audio:{
  "fps": 30,
  "resolution": [1920, 1080],
  "segments": [
    {
      "id": "seg_01",
      "start_s": 0.0,
      "end_s": 18.5,
      "audio": "assets/audio/nar_01.wav",
      "layers": [
        {
          "type": "3d_shot",
          "master": "assets/3d_masters/caisson_base.blend",
          "camera_preset": "cutaway_ceiling_rail",
          "engine": "BLENDER_EEVEE",
          "output": "renders/3d_shots/seg_01_a.mp4"
        },
        {
          "type": "archive_pan",
          "source": "assets/archive/bridge_1870.jpg",
          "motion": "slow_zoom_in",
          "grade": "cool_slate",
          "output": "renders/ken_burns/seg_01_b.mp4"
        }
      ],
      "captions": "assets/overlays/seg_01.ass"
    }
  ]
}
3. Reglas para la maqueta 3D (Blender vs. Three.js)Blender (bpy) cuando haya cortes técnicos y profundidad real: usá un solo archivo maestro con colecciones separadas (estructura, corte de sección, excavadora, agua) y cámaras guardadas (cam_overview, cam_cutaway, cam_rail_detail). El agente solo activa/desactiva colecciones, mueve un empty o cambia el cuadro inicial/final del shot, y renderiza en lotes cortos (3–8 s por toma).Three.js cuando necesites esquemas limpios, diagramas animados o fondos reactivos: útil para cotas, capas de presión o transiciones geométricas rápidas; conviene exportar a secuencia de cuadros o captura controlada a resolución fija antes de pasar a FFmpeg.Regla anti-retrabajo: prohibí que el agente regenere el modelo base en cada escena. Si cambia el guion, se toca el timeline.json o solo el shot afectado.4. Mezcla y montaje en FFmpegNormalizar antes de unir: cada toma 3D y cada plano de archivo debe salir a la misma resolución, fps y espacio de color (por ejemplo, yuv420p o intermedio sin pérdidas si vas a encadenar) para evitar cortes negros o tirones al concatenar.Renderizar por segmentos: armá primero segments/seg_XX.mp4 (audio + capas + subtítulos del bloque) y al final concatená con un manifiesto de FFmpeg. Si falla un minuto, re-renderizás solo ese segmento.Capa de crédito/licencias: que el agente complete attributions.md en el mismo turno en que agrega cada archivo externo.5. Prueba piloto recomendada (antes de los 12–15 min)Pedile al agente un solo bloque de 60–90 segundos (por ejemplo, la explicación del cajón neumático y un corte de archivo): 1 maqueta 3D, 3 cámaras/tomas cortas, 3 piezas de archivo y el ensamblaje final. Con ese piloto validás tiempos de render, consistencia de color y si el agente respeta el esquema antes de escalar al capítulo completo.