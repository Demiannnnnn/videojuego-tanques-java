# Videojuego de Tanques (Java / JavaFX)

Juego de combate de tanques por turnos en 2D desarrollado en **Java** utilizando **JavaFX**, inspirado en clásicos de artillería como *Worms* y *Pocket Tanks*.

## Características principales

- **Modos de juego:** Soporta de 2 a 6 jugadores, con soporte para oponentes controlados por inteligencia artificial (bots).
- **Terrenos destructibles y dinámicos:**
  - 3 biomas generados proceduralmente: Nieve (*Frozen*), Desierto y Bosque (*Aram*).
  - Deformación de terreno en tiempo real mediante matrices de píxeles y cráteres de impacto.
  - Físicas de caída de tanques con daño proporcional a la altura de caída.
- **Balística y físicas:**
  - Control de ángulo y velocidad de disparo con cálculo parabólico (`deltaTiempo`).
  - 3 tipos de munición con diferente daño, radio de impacto y coste: 60mm, 80mm y 105mm.
  - Gravedad configurable (Normal, 15.81 m/s², 5.81 m/s²).
  - Simulación de viento dinámico con ráfagas aleatorias que desvían la trayectoria.
- **Economía y tienda:**
  - Sistema de recompensas monetarias por ronda basado en eliminaciones y penalizaciones por suicidio.
  - Tienda entre rondas para comprar proyectiles con opción de devolución de compra.
- **Audio y música:**
  - Banda sonora ambiental e interactiva según la escena (menú, tienda, partida, victoria, empate).
  - Efectos de sonido para disparos, colisiones, explosiones y compras.
- **Configuración de partida:**
  - Selector de resolución dinámico con reescalado de interfaz (800x800, 900x900, 1920x1080).
  - Número de rondas configurables (1 a 20), número de jugadores y bots.
  - Tabla de posiciones, KDA y pantalla de victoria final.

## Estructura del proyecto

```
videojuego-tanques-java/
├── Terreno/
│   ├── build.xml               # Script de construcción Apache Ant
│   ├── manifest.mf             # Manifiesto JAR
│   ├── nbproject/              # Configuración del proyecto NetBeans
│   └── src/terreno/            # Código fuente Java y recursos
│       ├── Bala.java           # Lógica y balística del proyectil
│       ├── Clasificacion.java  # Tabla de puntuaciones y fin de ronda
│       ├── Globales.java       # Parámetros globales y estado compartido
│       ├── Interfaz.java       # HUD, controles y visualización en juego
│       ├── Jugador.java        # Modelo de jugador/bot y estadísticas
│       ├── Jugar.java          # Bucle principal, turnos y física
│       ├── ListaJugadores.java # Gestor de turnos y lista de tanques
│       ├── MenuOpciones.java   # Menú de configuración y resolución
│       ├── Musica.java         # Gestor de audio y efectos de sonido
│       ├── PantallaInicial.java# Punto de entrada (main / Stage inicial)
│       ├── Tank.java           # Modelo visual, cañón y hitbox del tanque
│       ├── Terreno.java        # Generación de dunas, canvas y colisiones
│       ├── Tienda.java         # Interfaz de compra de proyectiles
│       ├── VentanaEmergente.java# Mensajes temporales en pantalla
│       ├── Victoria.java       # Pantalla de victoria final y ganador
│       ├── img/                # Texturas, sprites e iconos
│       └── music/              # Pistas de audio (mp3, wav)
├── .gitignore
├── AGENTS.md
└── README.md
```

## Requisitos de ejecución

- **Java JDK:** OpenJDK 17 o superior (el proyecto fue configurado originalmente con JavaFX 20).
- **JavaFX SDK:** Módulos `javafx.controls`, `javafx.fxml`, `javafx.media`, `javafx.graphics`, `javafx.swing`, `javafx.base`.
- **Herramienta de construcción:** NetBeans IDE 17+ o Apache Ant 1.8+.

## Compilación y ejecución

### Vía NetBeans IDE
1. Abrir NetBeans IDE.
2. Ir a `File` -> `Open Project` y seleccionar la carpeta `Terreno`.
3. Configurar la librería JavaFX en las propiedades del proyecto (`Properties` -> `Libraries`).
4. Ejecutar el proyecto (`F6` o botón *Run*). La clase principal es `terreno.PantallaInicial`.

### Vía Línea de comandos (con JavaFX instalado)
> **Nota de directorio:** La compilación y ejecución deben realizarse ingresando previamente al subdirectorio `Terreno/` para que la aplicación resuelva correctamente las rutas relativas del sistema de audio (`src/terreno/music/`). No es necesario copiar los archivos de audio al directorio binario, únicamente los recursos gráficos (`img/`).

```bash
# Ingresar al directorio del proyecto
cd Terreno

# Compilación de fuentes Java hacia directorio bin/
javac --module-path /ruta/a/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml,javafx.media -d bin src/terreno/*.java

# Copia de recursos gráficos al directorio binario
cp -r src/terreno/img bin/terreno/

# Ejecución
java --module-path /ruta/a/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml,javafx.media -cp bin terreno.PantallaInicial
```

### Vía Apache Ant
Para compilar y ejecutar desde terminal fuera de NetBeans:
```bash
cd Terreno

# Empaquetar JAR indicando la ruta del SDK de JavaFX
ant -Dlibs.JavaFX.classpath=/ruta/a/javafx-sdk/lib jar

# Ejecutar el proyecto (requiere configurar la ruta al SDK en run.jvmargs dentro de nbproject/project.properties)
ant run
```
