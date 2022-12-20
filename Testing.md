# Seleccion de casos de Prueba
Para la selección de casos de Prueba nos hemos basado en la realización compartida que hemos hecho para el trabajo de teoría, por tanto hemos realizado diferentes tablas para los métodos que aceptaban parámetros de entrada con clases de equivalencia, Valores límite y conjetura de errores que hemos considerado que podrían dar error. 
Para la cobertura con los valores de prueba se ha utilizado como criterio de cobertura each use (aunque en algunos casos hemos tenido que utilizar más ejemplos de los necesarios para poder llegar a la cobertura requerida en la especificación)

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

# Test fallados y Soluciones
Para arreglar los errores y fallos del test modificaremos ciertas instrucciones de la clase Triangulo.java


Los tests han sido principalmente tests que incluían números long, strings y esto es debido a que en el método ComprobarInt, controlabamos la excepción, pero en vez de lanzar la excepción haciamos un print con un mensaje de error, pero el programa continua con su ejecución (más adelante explicaremos la solución
En el método ComprobarInt, cambiaremos la forma en la que se captura la excepción NumberFormatException y por tanto el programa pasa de este estado:
~~~~
public int comprobarInt(String posibleInt) throws numNegativo {
		int resultado = 0;

		try {
			resultado = Integer.parseInt(posibleInt);
		} catch (NumberFormatException excepcion) {
			System.out.println("No es un numero entero");
		}

		if (resultado < 0)
			throw new numNegativo("El número no puede ser negativo");

		return resultado;
	}
~~~~

Finalmente queda así:
~~~~
	public int comprobarInt(String posibleInt) throws numNegativo {
		int resultado = 0;

		try {
			resultado = Integer.parseInt(posibleInt);
		} catch (NumberFormatException excepcion) {
			throw new NumberFormatException("No es un numero entero");
		}

		if (resultado < 0)
			throw new numNegativo("El n�mero no puede ser negativo");

		return resultado;
	}
~~~~

Otro de los errores es que en el constructor no definíamos los parámetros tipoAngulos y tipoLados, por tanto al hacer un get obteníamos errores, por tanto lo inicializaremos en el constructor, pasando de:
~~~~
private segunAngulos tipoAngulos;
	private segunLados tipoLados;

	public Triangulo(String l1, String l2, String l3, String a1, String a2, String a3)
			throws numCero, numNegativo, anguloNoValido {
		this.setL1(l1);
		this.setL2(l2);
		this.setL3(l3);
		this.setA1(a1);
		this.setA2(a2);
		this.setA3(a3);
	}
~~~~

Finalmente queda así:
~~~~
	private segunAngulos tipoAngulos;
	private segunLados tipoLados;

	public Triangulo(String l1, String l2, String l3, String a1, String a2, String a3)
			throws numCero, numNegativo, anguloNoValido {
		this.setL1(l1);
		this.setL2(l2);
		this.setL3(l3);
		this.setA1(a1);
		this.setA2(a2);
		this.setA3(a3);
		this.setTipoAngulos(clasificarPorAngulos(this.getA1(), this.getA2(), this.getA3()));
		this.setTipoLados(clasificarPorLados(this.getL1(), this.getL2(), this.getL3()));
	}
~~~~



