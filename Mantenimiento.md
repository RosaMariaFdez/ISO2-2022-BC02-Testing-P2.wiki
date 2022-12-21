## Resumen Inicial

Utilizando como informes, los generados por PMD y FindBugs, hemos obtenido datos relevantes en cuanto a nuestro [código](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/tree/Mantenimiento/Mantenimiento_P2/src/main/java/ISO2_2022_BC02_Mantenimiento_P2/Mantenimiento_P2).
Podemos verlo más detallado en el siguiente archivo que corresponde con el [Informe de Mantenimiento](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/blob/Mantenimiento/Mantenimiento_P2/target/site/index.html)

### PMD
![image](https://user-images.githubusercontent.com/92224831/208940247-3220bc75-307a-476a-ba0f-de8b36c3e395.png)

Obtenemos defectos fácilmente solucionables como pueden ser paréntesis innecesarios o líneas vacías de código.

### FindBugs
![image](https://user-images.githubusercontent.com/92224831/208943755-38b755e6-a10f-46c0-a412-031ffbdc6af2.png)

En este caso encontramos un bucle que es inalcanzable, con una prioridad alta y malas practicas en el código con prioridad media.


## Definición plan de mantenimiento
Ahora que ya tenemos un informe en el que basarnos y posibles errores que corregir, pasamos a la elaboración del plan de mantenimiento.
### Cambios posibles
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
* The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunAngulos doesn't start with an upper case letter. Line 3-4.
* The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunLados doesn't start with an upper case letter. Line 3-4. 

### Análisis de Viabilidad
Realizaremos un análisis para los cambios que hemos detectado.

**Cambio 1**  
Useless parentheses.  
Detectado por PMD. Hemos agrupado todos los cambios en uno únicamente porque entendemos que es fácil de solucionar. El tiempo estimado que se invertirá para todos los cambios es de 30 minutos. Serán encargados Carlos y Mohamed de dicho cambio. 

**Cambio 2**  
An empty statement (semicolon) not part of a loop.  
Detectado por PMD. Consideramos que este cambio requerirá un esfuerzo de 3 horas. Serán encargados Carlos y Mohamed de dicho cambio. 

**Cambio 3**  
Useless condition: it's known that angulo <= 360 (0x168) at this point.  
Detectado por FindBugs. Este cambio supondrá un esfuerzo de 20 minutos. Serán encargados Carlos y Mohamed de dicho cambio.

**Cambio 4**  
The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunAngulos doesn't start with an upper case letter && The class name ISO2_2022_BC02_Mantenimiento_P2.Mantenimiento_P2.segunLados.  
Detectado por FindBugs. Los hemos juntado debido a su similitud. Este cambio supondrá un esfuerzo de 40 minutos. Serán encargados Carlos y Mohamed de dicho cambio.

## Registro de Aprobación de Cambios
Se han abierto issues donde los intergrantes de la práctica, tanto los implementadores como los encargados de testing y mantenimiento, decidirán democraticamente la aprobación de los cambios explicados anteriormente. Para ello expresaran con un comentario su Conformidad o disconformidad.
[Cambio 1](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/1)
[Cambio 2](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/2)
[Cambio 3](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/3)
[Cambio 4](https://github.com/RosaMariaFdez/ISO2-2022-BC02-Testing-P2/issues/4)

Finalmente con los resultados recogidos, se han aprobado los cambios 1, 2 y 3



