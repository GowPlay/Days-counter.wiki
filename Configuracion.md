# Configuración

## Teclas

Se pueden cambiar en **Opciones > Controles > Days Counter**.

| Tecla por defecto | Acción |
|---|---|
| `J` | Cambia la posición: izquierda, centro, derecha |
| `K` | Cambia la tipografía |
| `H` | Muestra u oculta el contador |

Al usar una tecla aparece un aviso breve debajo del contador y el cambio se guarda automáticamente.

## Archivo `config/dayscounter.json`

Se crea la primera vez que se abre el juego. Edítalo con el juego cerrado.

```json
{
  "enabled": true,
  "position": "CENTER",
  "font": "DEFAULT",
  "format": "Día %d",
  "startAtOne": true,
  "shadow": true,
  "bold": false,
  "color": "FFFFFF",
  "scale": 1.0,
  "marginX": 6,
  "marginY": 6
}
```

| Opción | Valores | Descripción |
|---|---|---|
| `enabled` | `true` / `false` | Muestra u oculta el contador |
| `position` | `LEFT`, `CENTER`, `RIGHT` | Posición horizontal en la parte superior |
| `font` | Ver [Tipografías](Tipografias) | Tipografía del texto |
| `format` | Texto con `%d` | `%d` se reemplaza por el número de día |
| `startAtOne` | `true` / `false` | `true`: el primer día es "Día 1". `false`: es "Día 0" |
| `shadow` | `true` / `false` | Sombra del texto |
| `bold` | `true` / `false` | Negrita |
| `color` | Hexadecimal RGB | Por ejemplo `FFFFFF` (blanco) o `FFAA00` (naranja) |
| `scale` | Número mayor que 0 | Tamaño del texto |
| `marginX` | Píxeles | Distancia al borde lateral (solo izquierda y derecha) |
| `marginY` | Píxeles | Distancia al borde superior |

Si el archivo tiene un error o valores inválidos, el mod usa los valores por defecto para esa opción.
