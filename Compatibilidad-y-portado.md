# Compatibilidad y portado de versiones

## Versiones soportadas

| Minecraft | Fabric API | Fabric Loader | Java |
|---|---|---|---|
| 26.3 | 0.165.0+26.3 | 0.20.1 | 25 |
| 26.2 | 0.161.0+26.2 | 0.20.1 | 25 |

Los valores exactos están en `gradle.properties`. Conviene comprobar las últimas versiones en <https://fabricmc.net/develop>.

## Organización recomendada del repositorio

Una rama por versión de Minecraft (por ejemplo `26.2` y `26.3`), con la misma estructura y distinto `gradle.properties`. Así cada versión se compila y se publica por separado.

## Cambios de API que afectaron al mod

Desde Minecraft 26.1 el juego usa nombres oficiales de Mojang sin ofuscar, y varias clases cambiaron. Estos son los puntos conflictivos que se resolvieron:

| Antes | Ahora |
|---|---|
| `InputConstants.Type.KEYSYM` en el constructor de `KeyMapping` | Constructor `KeyMapping(String, int, Category)` |
| `options.hideGui` | No se necesita: el HUD no se dibuja con F1 |
| `gui.setOverlayMessage(...)` | El mod dibuja su propio aviso temporal |
| `GuiGraphics` | `GuiGraphicsExtractor` |
| `Level.getDayTime()` | `Level.getOverworldClockTime()` |
| `ResourceLocation` | `Identifier` |
| `Style.withFont(ResourceLocation)` | `Style.withFont(FontDescription)` |

## Cómo portar a una versión nueva

1. Cambia las versiones en `gradle.properties` según <https://fabricmc.net/develop>.
2. Ejecuta `gradlew build`.
3. Corrige los `cannot find symbol` buscando el nuevo nombre en la [guía de portado de Fabric](https://docs.fabricmc.net/develop/porting/).
4. Prueba dentro del juego: contador visible, teclas `J`, `K` y `H`, y cada tipografía.
