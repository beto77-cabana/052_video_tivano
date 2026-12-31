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