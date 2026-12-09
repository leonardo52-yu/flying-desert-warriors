Flying Desert Warriors

Videojuego arcade de desplazamiento lateral infinito (endless flyer) desarrollado en Unity con C#.
El jugador controla un ave guerrera que debe mantenerse en el aire, recolectar monedas para aumentar su puntuación y esquivar bombas mientras la velocidad,
el escenario y la música evolucionan.

Características principales
Selección de personajes con habilidades únicas:
Cluck (Ligero como pluma): Gravedad reducida para un vuelo más suave y fácil de controlar.
Azulito (Más monedas y más peso): Otorga puntos adicionales por cada moneda recolectada a cambio de mayor peso/gravedad.
Sombra (¿Una vida más?): Cuenta con una vida extra que permite resistir el impacto de una bomba antes del Game Over.

Progresión dinámica:
Incremento gradual de la velocidad de desplazamiento al alcanzar hitos de puntuación.
Cambios de fondo con transiciones de desvanecimiento (fade in / fade out).
Transiciones musicales suaves (crossfade) entre pistas conforme avanza la partida.
Tabla de mejores puntuaciones (Top 5):
Persiste durante la sesión entre escenas y permite registrar el nombre del jugador al entrar en el Top 5.
Efectos audiovisuales: Partículas de explosión y fuegos artificiales, efectos de sonido de rebote, recolección y colisión.



Tecnologías y requisitos
Motor: Unity 2020.1.0f1 (o superior compatible)
Lenguaje: C#
Paquetes principales: TextMesh Pro, Unity UI (uGUI), Physics 3D, Particle System, Audio.



Estructura del proyecto
text
Assets/
├── Scenes/
│   ├── mainMenu.unity              # Menú principal y selector de personajes
│   └── Prototype 3.unity           # Escena prototipo de referencia
├── Challenge 3/
│   ├── Challenge 3.unity           # Escena principal del juego
│   └── Scripts/
│       ├── PlayerControllerX.cs    # Control de vuelo, colisiones, música, fondos y puntajes
│       ├── MoveLeftX.cs            # Desplazamiento de obstáculos, monedas y fondo
│       ├── RepeatBackgroundX.cs    # Bucle infinito del fondo
│       ├── SpawnManagerX.cs        # Generación periódica de bombas y monedas
│       ├── ScoreManager.cs         # Persistencia del Top 5 de puntuaciones
│       └── SceneTransition.cs      # Efecto fade in / fade out para cambios de escenario
├── scripts/
│   ├── GameManager.cs              # Singleton persistente con el personaje seleccionado
│   ├── CharacterSelector.cs        # Instanciación de modelos 3D y habilidades por personaje
│   ├── menuController.cs           # Lógica del menú principal y selección de personaje
│   └── BombColission.cs            # Acciones de reinicio y retorno al menú tras Game Over
└── _Scripts/                       # Scripts base del prototipo inicial




Escenas incluidas en Build Settings
Assets/Scenes/mainMenu.unity — Menú de inicio y selección de personaje.
Assets/Challenge 3/Challenge 3.unity — Escena jugable principal.
Assets/Scenes/Prototype 3.unity — Escena prototipo base.



Créditos y assets utilizados
Modelos 3D: 3D Birds Prototype Pack / Quirky Series - Birds Bundle
Música: FREE MUSIC PACK - Aila Scott
Interfaz (UI): Violet Theme UI / TechnoGami 2D UI Button / TextMesh Pro
Base de aprendizaje: Unity Learn (Course Library)
