# Compilar desde el código

## Requisitos

- JDK 25
- Conexión a internet (Gradle descarga Minecraft y las dependencias la primera vez)

Comprueba tu versión de Java con:

```
java -version
```

## Pasos

Dentro de la carpeta del proyecto:

```
./gradlew build          # Linux / macOS
.\gradlew.bat build      # Windows (PowerShell)
```

El resultado queda en `build/libs/`:

- `dayscounter-1.0.0.jar`: el mod, el que va en `mods`.
- `dayscounter-1.0.0-sources.jar`: código fuente, no se instala.

## Versiones de dependencias

Se definen en `gradle.properties`:

| Propiedad | Significado |
|---|---|
| `minecraft_version` | Versión de Minecraft |
| `loader_version` | Fabric Loader |
| `loom_version` | Plugin Fabric Loom |
| `fabric_api_version` | Fabric API |

Los valores recomendados para cada versión se consultan en <https://fabricmc.net/develop>.

## Problemas al compilar

Si aparece `cannot find symbol`, normalmente es un nombre de clase o método que cambió en esa versión de Minecraft. Revisa [Compatibilidad y portado](Compatibilidad-y-portado).
