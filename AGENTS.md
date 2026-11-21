# Contexto del Proyecto — videojuego-tanques-java

## Propósito del proyecto
Videojuego de artillería en 2D por turnos inspirado en *Pocket Tanks*, desarrollado para entorno de escritorio. Permite combates de 2 a 6 jugadores (humanos o bots IA), con terrenos procedurales destructibles en tiempo real, balística con viento y gravedad configurable, tienda de municiones entre rondas y tabla clasificatoria.

## Stack tecnológico
- **Lenguaje:** Java (Java SE 17+ / Java 20).
- **Framework Gráfico y Multimedia:** JavaFX (módulos `controls`, `fxml`, `media`, `graphics`, `swing`, `base`).
- **Sistema de construcción:** Apache Ant / NetBeans Ant Project (`Terreno/build.xml`).
- **Arquitectura:** Modelo GUI con JavaFX Canvas y Scene Graph, desacoplado mediante clases de estado (`Globales`, `ListaJugadores`).

## Estructura de carpetas
```
videojuego-tanques-java/
├── Terreno/
│   ├── build.xml                 # Script Ant de construcción
│   ├── manifest.mf               # Manifiesto de la aplicación
│   ├── nbproject/                # Metadatos del proyecto NetBeans (project.xml, project.properties)
│   └── src/terreno/              # Código fuente Java del paquete `terreno`
│       ├── *.java                # Clases del juego (lógica, UI, modelos, balística)
│       ├── img/                  # Sprites, texturas y fondos gráficos
│       └── music/                # Efectos de sonido y música de fondo
├── .gitignore                    # Reglas de exclusión para Git
├── AGENTS.md                     # Directrices para agentes (este archivo)
└── README.md                     # Documentación general del videojuego
```

## Comandos de desarrollo

> **Nota de entorno:** En el sistema actual de desarrollo no se encuentra instalado un JDK/JRE ni Apache Ant en el `PATH`. Los comandos a continuación son los estándar verificados para el stack:

### Compilación y ejecución (CLI)
> **Directorio de trabajo:** Los comandos deben ejecutarse dentro del subdirectorio `Terreno/`. `Musica.java` resuelve las pistas de audio mediante rutas relativas directas al disco (`new File("src/terreno/music/...")`); al situarse en `Terreno/`, la ruta es válida y no se requiere copiar `music` a `bin/`. Las imágenes se cargan vía classpath (`getResourceAsStream`), por lo que solo se copia `src/terreno/img` a `bin/terreno/`.

```bash
cd Terreno

# Compilar fuentes Java hacia directorio bin/
javac --module-path /ruta/a/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml,javafx.media -d bin src/terreno/*.java

# Copiar recursos gráficos al classpath
cp -r src/terreno/img bin/terreno/

# Ejecutar el juego
java --module-path /ruta/a/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml,javafx.media -cp bin terreno.PantallaInicial
```

### Compilación y ejecución con Apache Ant
> **Consideraciones fuera de NetBeans IDE:**
> 1. `ant jar`: Falla en compilación si `${libs.JavaFX.classpath}` no está definido (al no contar con `nbproject/private/private.properties` en instalaciones limpias sin NetBeans). Debe pasarse la propiedad por CLI: `ant -Dlibs.JavaFX.classpath=/ruta/a/javafx-sdk/lib jar`.
> 2. `ant run`: Falla si `run.jvmargs` en `Terreno/nbproject/project.properties` apunta a la ruta Windows inexistente `.\\lib`. Requiere actualizar `run.jvmargs` en `project.properties` con la ruta al SDK de JavaFX (o sobreescribirla vía CLI).

```bash
cd Terreno
ant -Dlibs.JavaFX.classpath=/ruta/a/javafx-sdk/lib jar   # Genera el artefacto ejecutable en dist/
ant run                                                 # Ejecuta la aplicación (tras actualizar run.jvmargs)
ant clean                                               # Limpia los artefactos generados en build/ y dist/
```

### Pruebas y análisis estático
- El proyecto no cuenta con suite automatizada de pruebas unitarias (JUnit). La validación se realiza mediante comprobación visual del canvas y consola (`System.out`).
- Linter/Verificación sintáctica: mediante compilador `javac -Xlint:all` o análisis estático del IDE.

## Convenciones de código
- **Paquete:** Todo el código fuente reside en el paquete `terreno`.
- **Nomenclatura:**
  - Clases en `UpperCamelCase` (`ListaJugadores`, `VentanaEmergente`).
  - Métodos y variables en `camelCase` o `snake_case` idiomático existente (`cambiarEscena`, `alto_resolucion`).
  - Constantes en `UPPER_SNAKE_CASE` (`FPS`).
- **Manejo de recursos:** Imágenes cargadas vía classpath mediante `getClass().getResourceAsStream(...)`; audio cargado directamente mediante rutas relativas (`File`) al directorio de trabajo (`Terreno/src/terreno/music/`).
- **Higiene:** Mantener libres los archivos de imports no utilizados, variables huérfanas y bloques `catch` vacíos (restaurar hilo interrumpido con `Thread.currentThread().interrupt()`).

## Reglas de seguridad
- **Sin secretos en el repositorio:** PROHIBIDO commitear credenciales, API keys, contraseñas o tokens.
- **Variables de entorno:** Cualquier parámetro sensible o configurable de entorno debe leerse mediante `System.getenv("VARIABLE")`.
- **Archivos `.env`:** Nunca versionar archivos `.env` o `.env.local`; solo `.env.example` con valores ficticios (`CHANGE_ME`).

## Flujo Git
- **Ramas de trabajo:** Trabajar siempre en ramas de características o limpieza con prefijo `dev/*` (ej. `dev/cleanup-2026-11`).
- **Destino de integración:** Las ramas `dev/*` deben integrarse hacia `develop-AGENTS`, **nunca directo a `main` ni `master`**.
- **Commits:** Mensajes pequeños bajo el estándar *Conventional Commits* en inglés (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`).
- **Prohibiciones:** Prohibido reescribir historia (`rebase`, `reset --hard`, `commit --amend` ajenos) y prohibido interactuar directamente con remotos (`git push`, `git fetch`) salvo indicación explícita del orquestador.
