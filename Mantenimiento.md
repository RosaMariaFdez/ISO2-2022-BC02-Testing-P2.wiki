# Resumen Inicial

Utilizando como informes, los generados por PMD y FindBugs, hemos obtenido datos relevantes en cuanto a nuestro [código](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/tree/Mantenimiento/Mantenimiento_P2/src/main/java/ISO2_2022_BC02_Mantenimiento_P2/Mantenimiento_P2).
Podemos verlo más detallado en el siguiente archivo que corresponde con el [Informe de Mantenimiento](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/blob/Mantenimiento/Mantenimiento_P2/target/site/index.html)

## PMD
![image](https://user-images.githubusercontent.com/92224831/208940247-3220bc75-307a-476a-ba0f-de8b36c3e395.png)

Obtenemos defectos fácilmente solucionables como pueden ser paréntesis innecesarios o líneas vacías de código.

## FindBugs
![image](https://user-images.githubusercontent.com/92224831/208943755-38b755e6-a10f-46c0-a412-031ffbdc6af2.png)

En este caso encontramos un bucle que es inalcanzable, con una prioridad alta y malas practicas en el código con prioridad media.


# Definición plan de mantenimiento
Ahora que ya tenemos un informe en el que basarnos y posibles errores que corregir, pasamos a la elaboración del plan de mantenimiento.
## Cambios posibles
Basándonos en el informe anterior, podemos definir unos cuantos cambios a llevar cabo, estos los dividiremos en dos categorías según el plugin que los ha detectado.

**Detectados por PMD:**  
En la clase Triangulo.java
* An empty statement (semicolon) not part of a loop. 68
* Useless parentheses. 127
* Useless parentheses. 127
* Useless parentheses. 127
* Useless parentheses. 127
* Useless parentheses. 128
* Useless parentheses. 128


**Detectados por FindBugs:**  
En la clase Triangulo.java:
* Useless condition: it's known that angulo <= 360 (0x168) at this point. Line 100

En la clase segunAngulos.java:  

* The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunAngulos doesn't start with an upper case letter. Line 3-4.

En la clase segunLados.java:  

* The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunLados doesn't start with an upper case letter. Line 3-4. 

## Análisis de Viabilidad
Realizaremos un análisis para los cambios que hemos detectado.

### Cambio 1  
Useless parentheses.  
Detectado por PMD. Hemos agrupado todos los cambios en uno únicamente porque entendemos que es fácil de solucionar. El tiempo estimado que se invertirá para todos los cambios es de 30 minutos. Serán encargados Carlos y Mohamed de dicho cambio. 

### Cambio 2  
An empty statement (semicolon) not part of a loop.  
Detectado por PMD. Consideramos que este cambio requerirá un esfuerzo de 3 horas. Serán encargados Carlos y Mohamed de dicho cambio. 

### Cambio 3
Useless condition: it's known that angulo <= 360 (0x168) at this point.  
Detectado por FindBugs. Este cambio supondrá un esfuerzo de 20 minutos. Serán encargados Carlos y Mohamed de dicho cambio.

### Cambio 4  
The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunAngulos doesn't start with an upper case letter && The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunLados.  
Detectado por FindBugs. Los hemos juntado debido a su similitud. Este cambio supondrá un esfuerzo de 40 minutos. Serán encargados Carlos y Mohamed de dicho cambio.

## Registro de Aprobación de Cambios
Se han abierto issues donde los intergrantes de la práctica, tanto los implementadores como los encargados de testing y mantenimiento, decidirán democraticamente la aprobación de los cambios explicados anteriormente. Para ello expresaran con un comentario su Conformidad o disconformidad.  

* [Cambio 1](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/1)  
* [Cambio 2](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/2)  
* [Cambio 3](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/3)  
* [Cambio 4](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/4)  

Finalmente con los resultados recogidos, se han aprobado los cambios 1, 3 y 4

## Prioridad asignada y responsabilidades

Aclaración: Será más prioritario el cambio con mayor valor.

| Cambio | Prioridad | Realización | Aprobación | 
| :---: |  :---: | :---: |  :---: |
| Cambio 1| 1 | Mohamed | Carlos |
| Cambio 2| XXX | XXX | XXX |
| Cambio 3| 2 | Mohamed | Carlos |
| Cambio 4| 1 | Mohamed | Carlos |


## Correcciones y explicación de los cambios

Nos hemos encontrado con un mantenimiento que será de tipo correctivo y preventivo.

En cuanto a correctivo será el cambio 3, ya que era una condición que nunca sería alcanzable, es decir un defecto, que en un futuro podría convertirse en un fallo.
### Cambio 3
Tenemos la siguiente condición que nunca podrá ser alcanzada  
![image](https://user-images.githubusercontent.com/92224831/208954523-aa1a181c-b7d6-4a16-b9c9-c1d7c88c5f37.png)  

Por tanto, sustituiremos los operadores lógicos para que pueda alcanzarse, quedando de la siguiente manera  
![image](https://user-images.githubusercontent.com/92224831/208954950-c25af30d-65f3-4a4f-b3d8-9acb96a15241.png)


En cuanto a preventivo tendríamos los cambios 1, 2 y 4. Eran cambios que no afectan especialmente al programa, pero debíamos arreglar para aumentar la legibilidad del programa. 
### Cambio 1
Debemos modificar la siguiente sentencia (Líneas 127 y 128)  
![image](https://user-images.githubusercontent.com/92224831/208953261-4f111ca1-5884-4eb8-a4f6-27a62b632abd.png)

Tras la modificación obtenemos el siguiente resultado  
![image](https://user-images.githubusercontent.com/92224831/208953928-04708253-aac1-4dd3-b378-450f7d89cfe0.png)

### Cambio 4

Debemos modificar los nombres de las siguientes clases  
![image](https://user-images.githubusercontent.com/92224831/208955977-ef567a7a-38ea-428f-831d-7cc450a59bf2.png)

![image](https://user-images.githubusercontent.com/92224831/208956017-a3b0b9cb-5048-4168-92e0-9ab762d0dfee.png)

Finalmente, sus nombres son los siguientes  

![image](https://user-images.githubusercontent.com/92224831/208956477-631d8eef-2dae-4f99-991f-afa6c8be1d17.png)

![image](https://user-images.githubusercontent.com/92224831/208956533-d7bb6dbd-143a-42d9-b0d4-bb2adeaae684.png)










