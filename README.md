# ANTAÑA: La Memoria del Sol

Sitio estático para presentar la cinemática audiovisual y documentar sus recursos de producción.

## Estructura del repositorio

```text
assets/
├── audio/
│   ├── musica_ambiente/    # Tres pistas de ambiente
│   ├── segmentos/          # Narración, diálogos y voz de archivo
│   └── guion_audio.txt     # Diseño sonoro y guion de voces
├── mockup/
│   ├── imagenes_maestras/  # Referencias visuales iniciales
│   └── keyframes/          # Planos maestros del storyboard
└── videos/
    ├── final/              # Video final exportado
    └── kf_*.mp4            # Clips de producción generados con IA
css/styles.css              # Estilos de la interfaz
js/script.js                # Datos y renderizado de las galerías
contexto.txt                # Pipeline audiovisual y narrativa
desarrollo.txt              # Tecnologías, herramientas y desarrollo
markdown.md                 # Registro resumido del proyecto
index.html                  # Punto de entrada de la web
```

## Uso local

Abre `index.html` desde un servidor estático para que todos los reproductores multimedia funcionen de forma consistente. No requiere instalación de dependencias.

## Actualizar recursos

Al agregar una imagen, clip o audio, incorpora también su referencia y descripción en `js/script.js`. Así se mantiene sincronizado el inventario mostrado en la web.
