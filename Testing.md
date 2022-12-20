# Seleccion de casos de Prueba
Para la selección de casos de Prueba nos hemos basado en la realización compartida que hemos hecho para el trabajo de teoría, por tanto hemos realizado una tabla con clases de equivalencia, Valores límite y conjetura de errores que hemos considerado que podrían dar error. 

## Método Set
| Parámetros de entrada | Clases de Equivalencia | Valores | Valores Límite | Conjetura de errores |
| :---: | :---: | :---: | :---: | :---: |
| L1 | (-∞, 0)[0,+∞)("a",..,"Z") | -5, 10, "b" | -1, 0, 1 | "~", 999999999999999999|
| L2 | (-∞, 0)[0,+∞)("a",..,"Z") | -5, 10, "b" | -1, 0, 1 | "~", 999999999999999999|
| L3 | (-∞, 0)[0,+∞)("a",..,"Z") | -5, 10, "b" | -1, 0, 1 | "~", 999999999999999999|
| A1 | (-∞, 0)[0,90)[90, 180)[180, 270)[270, 360)[360,+∞)("a",…,"Z") | -5, 10, 100, 200, 300, 400, “L” | -1, 0, 1, 89, 90, 91, 179, 180, 181, 269, 270, 271, 359, 360, 361 | "~", 999999999999999999|
| A2| (-∞, 0)[0,90)[90, 180)[180, 270)[270, 360)[360,+∞)("a",…,"Z") | -5, 10, 100, 200, 300, 400, “L” | -1, 0, 1, 89, 90, 91, 179, 180, 181, 269, 270, 271, 359, 360, 361 | "~", 999999999999999999|
| A3 | (-∞, 0)[0,90)[90, 180)[180, 270)[270, 360)[360,+∞)("a",…,"Z") | -5, 10, 100, 200, 300, 400, “L” | -1, 0, 1, 89, 90, 91, 179, 180, 181, 269, 270, 271, 359, 360, 361 | "~", 999999999999999999|

## Métodos de Comprobación
| Parámetros de entrada | Clases de Equivalencia | Valores | Valores Límite | Conjetura de errores |
| :---: | :---: | :---: | :---: | :---: |
| ComprobarLado() | (-∞, 0)[0,+∞)("a",..,"Z") | -5, 10, "b" | -1, 0, 1 | "~", 999999999999999999|
| ComprobarAngulo() | (-∞, 0)[0, 180)[180, 360)[360, +∞)("a",..,"Z") | -5, 10, 200, 400, "b" | -1, 0, 1, 179, 180, 181, 359, 360, 361 | "~", 999999999999999999 |
| ComprobarInt() | (-∞, 0)[0,+∞)("a",..,"Z") | -5, 10, "b" | -1, 0, 1 | "~", 999999999999999999|

## ClasificarPorAngulos
| Parámetros de entrada | Clases de Equivalencia | Valores | Valores Límite |
| :---: | :---: | :---: | :---: |
| A1 | [0,90)[90,+∞) | 30, 45, 120, 200, 270 | 90 |
| A2 | [0,90)[90,+∞) | 30, 45, 120, 200, 270 | 90 |
| A3 | [0,90)[90,+∞) | 30, 45, 120, 200, 270 | 90 |

## ClasificacionPorLados
| Parámetros de entrada | Clases de Equivalencia | Valores |
| :---: | :---: | :---: |
| L1 | [0,+∞) | 11, 12, 13 |
| L2 | [0,+∞) | 11, 12, 13 |
| L3 | [0,+∞) | 11, 12, 13 |

# Test fallados

# Soluciones
