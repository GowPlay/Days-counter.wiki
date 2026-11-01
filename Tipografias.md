# Tipografías

## Incluidas

| Valor en el JSON | Nombre | Origen |
|---|---|---|
| `DEFAULT` | Normal de Minecraft | Vanilla |
| `UNIFORM` | Uniforme | Vanilla (`minecraft:uniform`) |
| `ENCHANTING` | Mesa de encantamientos | Vanilla (`minecraft:alt`) |
| `ILLAGER` | Illager (rúnica) | Vanilla (`minecraft:illageralt`) |
| `PIXEL` | Pixel retro | Press Start 2P |
| `CREEPY` | Terror | Creepster |
| `COMIC` | Cómic | Bangers |
| `CUSTOM` | Personalizada | Tu resource pack |

Las fuentes Press Start 2P, Creepster y Bangers están bajo la licencia **SIL Open Font License 1.1** (Google Fonts).

## Agregar una tipografía propia al mod

1. Copia el archivo `.ttf` a `src/main/resources/assets/dayscounter/font/`, por ejemplo `miFuente.ttf`.
2. Crea `miFuente.json` en la misma carpeta:

```json
{
  "providers": [
    { "type": "ttf", "file": "dayscounter:miFuente.ttf", "size": 10.0, "oversample": 8.0, "shift": [0.0, 0.0] },
    { "type": "reference", "id": "minecraft:include/default" }
  ]
}
```

3. Agrega una entrada en el enum `CounterFont`:

```java
MI_FUENTE("Mi fuente", "dayscounter", "miFuente"),
```

4. Compila de nuevo.

Notas:
- Los nombres de archivo en minúsculas evitan problemas entre sistemas.
- Si el texto se ve muy grande, pequeño o desplazado, ajusta `size` y `shift`.
- El segundo proveedor (`reference`) usa la fuente normal de Minecraft para los caracteres que tu fuente no tenga.
- Comprueba la licencia de cualquier fuente antes de incluirla.

## Usar una fuente personalizada sin tocar el código

Elige `font: "CUSTOM"` y, en un resource pack, sobrescribe `assets/dayscounter/font/custom.json` con tus propios proveedores (por ejemplo, un `ttf` con tu fuente).
