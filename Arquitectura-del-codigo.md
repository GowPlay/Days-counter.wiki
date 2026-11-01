# Arquitectura del código

Todo el código está en `src/main/java/com/dayscounter/`.

```
src/main/
├── java/com/dayscounter/
│   ├── DaysCounterClient.java    # Punto de entrada, teclas y dibujo
│   ├── DaysCounterConfig.java    # Configuración en JSON
│   ├── CounterPosition.java      # Enum: LEFT / CENTER / RIGHT
│   └── CounterFont.java          # Enum: tipografías disponibles
└── resources/
    ├── fabric.mod.json           # Metadatos del mod
    └── assets/dayscounter/
        ├── font/                 # Definiciones de fuentes y archivos .ttf
        └── lang/                 # Traducciones de los nombres de teclas
```

## `DaysCounterClient`

Implementa `ClientModInitializer`, por lo que el mod solo se carga en el cliente. En `onInitializeClient()`:

1. Carga la configuración (`DaysCounterConfig.load()`).
2. Registra tres `KeyMapping` (posición, tipografía, mostrar/ocultar).
3. Registra un `ClientTickEvents.END_CLIENT_TICK` que lee las pulsaciones con `consumeClick()`.
4. Registra un elemento del HUD con `HudElementRegistry.attachElementAfter(VanillaHudElements.MISC_OVERLAYS, ...)`.

### Cálculo del día

```java
long days = Math.floorDiv(mc.level.getOverworldClockTime(), 24000L);
if (config.startAtOne) days += 1;
```

Minecraft cuenta 24000 ticks por día. Se usa el reloj del Overworld, que avanza al dormir o al usar `/time`, igual que los días del juego.

### Dibujo

Cada fotograma, `render(...)`:

1. Construye el texto con `String.format(config.format, days)`.
2. Aplica el estilo: tipografía (`CounterFont.apply`) y negrita.
3. Calcula la coordenada X según `CounterPosition`, usando el ancho del texto escalado.
4. Dibuja con `graphics.text(...)`, usando `pose().translate/scale` para aplicar el tamaño.
5. Si hay un aviso activo, lo dibuja debajo durante 2 segundos.

El HUD se oculta solo con F1, porque Minecraft no dibuja los elementos del HUD en ese modo.

## `DaysCounterConfig`

Clase simple con los campos de configuración, serializada con Gson en `config/dayscounter.json`.

- `load()`: lee el archivo; si no existe o falla, crea uno con valores por defecto.
- `save()`: guarda el estado actual. Se llama al cambiar algo con las teclas.
- `colorRgb()`: convierte el texto hexadecimal a un entero ARGB opaco; si es inválido devuelve blanco.

## `CounterPosition`

Enum con `LEFT`, `CENTER`, `RIGHT` y un método `next()` que cicla entre ellos.

## `CounterFont`

Enum con cada tipografía. Cada valor guarda un nombre legible y el identificador de la fuente (`namespace:path`). El método `apply(Style)` devuelve el estilo con esa fuente. `DEFAULT` no cambia el estilo, por lo que usa la fuente normal de Minecraft.
