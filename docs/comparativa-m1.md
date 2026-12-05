# Comparativa M1 · calcularTotal

## Herramientas usadas
- Herramienta A: Github Copilot
- Herramienta B: Antigravity

## Comparación
| Criterio | Herramienta A | Herramienta B |
|---|---|---|
| Tiempo hasta una versión aceptable | 4m 34s | 5m |
| Correcciones necesarias | Ninguna, cumplió con las instrucciones correctamente | Ninguna, cumplió con las instrucciones correctamente |
| Tests (¿pasan? ¿cubren casos borde?) | Pasó todos los tests realizados, contempla los casos borde principales | Pasó todos los tests realizados, contempla los casos borde básicos. |
| Fidelidad a AGENTS.md | No lo siguió por completo, añadió la dependencia typescript sin avisarme. | Bastante, pidió confirmación en todo momento. |

## Qué acepté, qué corregí y por qué
Para la herramiente A acepté que corra los comandos necesarios, corregí el posicionamiento de las ramas ya que al momento de trabajar a veces cambiaba de rama.

En la herramienta B acepté la sugerencia de agregar validaciones para descuento y precio, corregí igualmente la rama de trabajo para que todos sus cambios se mantengan en esta al momento de subirlos al repositorio.

## Un caso borde que el prompt no contemplaba
El prompt no contemplaba: el caso de un descuento fuera del rango [0,1], precio negativo, valores NaN, Infinity o -Infinity.

## Para qué tarea usaría cada herramienta
La herramienta A es ideal para trabajar directamente en el repositorio, crear la estructura del proyecto y manejar las ramas y versiones directamente de ahí.
La herramienta B es buena para realizar la creación de funciones y analisis de casos borde, para agregar las validaciones y tests necesarios.