FormAnalyzer Pro - CrossFit & HYROX es una aplicación web de análisis biomecánico en tiempo real diseñada para evaluar la técnica, contar repeticiones válidas o inválidas (NO-REPs) y medir la fatiga en movimientos de gimnasio y competencias híbridas, procesando todo directamente en el navegador sin enviar videos a servidores externos.
Funcionalidades Principales
• Arquitectura Multipágina por Movimiento: Incluye una pantalla de inicio (#home) para seleccionar el ejercicio y 5 vistas independientes con reglas de juez específicas:
• Wall Balls / Sentadillas (#wallball)
• Sandbag Lunges / Desplantes con Saco (#sandbag_lunges)
• Walking / Bodyweight Lunges / Desplantes sin Saco (#bodyweight_lunges)
• Push Press / Thrusters / Overhead (#overhead)
• Peso Muerto / Kettlebell Swings (#deadlift)
• Visión Artificial Local con MediaPipe Pose: Detecta hasta 4 personas simultáneamente en cada fotograma (numPoses: 4) y dibuja sobre el video el esqueleto articular y los arcos angulares en vivo.
• Selección de Atleta en Escenas Multi-Persona: Permite fijar al atleta objetivo haciendo clic directamente sobre su figura en el video o filtrando por el color de su vestimenta, ignorando a otras personas que crucen por el gimnasio.
• Múltiples Fuentes de Video (PC y Celular): Funciona con archivos de video locales (MP4, MOV, WebM con cámara lenta 0.25x/0.5x y avance cuadro por cuadro), cámara trasera o frontal en tiempo real (con modo espejo), y un modo de simulación demo.
• Conteo de Repeticiones y Control Postural: Evalúa profundidad, extensión final e inclinación del torso mediante una máquina de estados, emitiendo alertas visuales ante fallos técnicos.
• Telemetría de Fatiga y Exportación: Mide la velocidad concéntrica de subida (°/s), la pérdida de ritmo (%) y la caída de velocidad (%) respecto a las primeras 3 repeticiones válidas, permitiendo descargar el historial completo en CSV o JSON.
