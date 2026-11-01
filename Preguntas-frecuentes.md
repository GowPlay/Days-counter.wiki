# Preguntas frecuentes

**¿Funciona en servidores?**
Sí. Es un mod solo de cliente.

**El contador no aparece.**
Comprueba que no esté oculto con `H` y que `enabled` sea `true` en `config/dayscounter.json`. Con F1 el HUD completo se oculta.

**El juego no abre con el mod.**
Revisa que la versión del mod coincida con tu versión de Minecraft, que tengas Fabric API y que uses Java 25. Mira `logs/latest.log`.

**¿Cuenta días de otras dimensiones?**
Muestra los días del reloj del Overworld, que es el que usa Minecraft.

**¿Cómo cambio el texto?**
Edita `format` en `config/dayscounter.json`, por ejemplo `"Day %d"`.

**Una tipografía se ve mal.**
Ajusta `size` y `shift` en el `.json` de esa fuente (`assets/dayscounter/font/`). Mira [Tipografías](Tipografias).

**Gradle da `cannot find symbol`.**
Probablemente cambió un nombre de la API en esa versión. Mira [Compatibilidad y portado](Compatibilidad-y-portado).
