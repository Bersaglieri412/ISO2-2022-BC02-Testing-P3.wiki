## 1.Resumen inicial
Para tener algo en lo que basarnos a la hora de hacer un resumen sobre el estado actual del proyecto, nos iremos al pom, en concreto al site generado por los plugin PMD y BugFinder, adjuntamos las capturas de los siguientes plugins:
PMD:
 
![image](https://user-images.githubusercontent.com/115668275/208984413-da58942f-3c47-4eb5-a0d6-da49123516ed.png)

Empezaremos pues por los defectos que nos ha encontrado este plugin, tenemos únicamente tres que corresponderían a un fallo de escritura de código, paréntesis innecesarios encontrados en tres sitios diferentes.
Se puede consultar este informe más en profundidad en la wiki del proyecto.
BugFinder:
  
![image](https://user-images.githubusercontent.com/115668275/208984443-a187a6e2-c73a-44f6-8ce7-9677ac5273a2.png)


Basándonos en lo que el plugin “BugFinder” nos dice tenemos otros 7 defectos, en este caso son más bien sugerencias.Se refiere a variables que tal vez deberían ser accesibles por todos, es decir, variables que tal vez debieran ser estáticas. Valoraremos si este cambio es necesario y nos ahorra problemas futuros.

## 2.Definición plan de mantenimiento
Ahora que ya tenemos un informe en el que basarnos y posibles errores que corregir, pasamos a la elaboración del plan de mantenimiento.
### 2.1-Cambios posibles
Basándonos en el informe anterior, podemos definir unos cuantos cambiso a llevar cabo, esots los divideremos en dos categorías según el plugin que los ha detectado.

Detectados por PMD:
 * En la clase ControlCuentaCorriente.java
    * Useless parentheses Line 20
    * Useless parentheses Line 22
    * Useless parentheses Line 24

Detectados por FindBugs:

* En la clase Ahorra_Ahora_que_Puedes.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Bienvenido_a_la_vida_adulta.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Confort.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Cuenta_por_defecto.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Independizate_que_va_siendo_hora.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Saltando_del_nido.java:
  * Unreadfield: should this field be static? Line 5

* En la clase Vamos_que_tu_puedes.java:
  * Unreadfield: should this field be static? Line 5

Damos por sobreentendido que cada clase está en el mismo paquete que sería:
**com.mycompany.cuentacorriente.<Clase>**

### 2.2-Análisis viabilidad

Entendemos que este tipo de cambio es un cambio menor dentro del proyecto, pues consiste en modificar únicamente unas pocas líneas de código, en algunas de hecho solo hay que borrar paréntesis. Entendemos que como mucho este cambio nos llevaría como pareja, una hora trabajando, es por ello por lo que vemos viable realizar todos los cambios que nos han sido propuestos en los informes. 
Procedemos ahora a la aprobación de los cambios.

### 2.3-Registro de aprobación de cambios

En este caso los encargados del mantenimiento aprobamos todos los cambios propuestos en el informe mencionados en el punto 2.1 de resumen inicial.

Esta aprobación, qeudará registrada en el siguiente [issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/1)

### 2.4-Correcciones

Aportamos capturas de los cambios propuestos. Como en este caso concreto los cambios a realizar son todos los mismos, pero en distintas clases, pondremos capturas de un ejemplo de cambio en una única clase:
Detectados por PMD:
* En la clase ControlCuentaCorriente.java
  * Useless parentheses Line 20
Original:
 
![image](https://user-images.githubusercontent.com/115668275/208986155-61a4eef0-ed7e-4925-b7c1-135d2bbbd110.png)

Corrección:

![image](https://user-images.githubusercontent.com/115668275/208986165-2bcf39ca-f109-452b-a938-d27dfda52039.png)

Paréntesis innecesarios eliminados en líneas 20, 22 y 24 de la clase ControlCuentaCorriente.java.


**Detectados por FindBugs:**
* En la clase Ahorra_Ahora_que_Puedes.java:
  * Unreadfield: should this field be static? Line 5

Original:

![image](https://user-images.githubusercontent.com/115668275/208986435-08c792a6-463c-43bc-bb1f-606640dcfc58.png) 

Corrección:
 
![image](https://user-images.githubusercontent.com/115668275/208986455-511bdef7-bb8c-4a0d-a74f-82ec71d5fcfe.png)

Cambiado a static todos esos mensajes en las clases:
1.	Ahorra_ahora_que_puedes.java
2.	Bienvenido_a_la_vida_adulta.java
3.	Confort.java
4.	Cuenta_por_defecto.java
5.	Independizate_que_va_siendo_hora.java
6.	Saltando_del_nido.java
7.	Vamos_que_tu_puedes.java


A los cambios dados por el plugin PMD los consideraremos cambio 1, y a los cambios que nos pide FindBugs los llamaremos cambio 2, puesto que todos se peuden realizar en una misma iteración, lo consideraremos dentro del mismo cambio de versión, que será de la 0.0.1 a la 0.0.2.

### 2.5-Prioridad asignada 
En un principio, como son pocos cambios y todos de poca relevancia a nivel de cambios en el código, todos tendrán asignada la misma prioridad, que llamaremos 1. Así pues se puede proceder a asignar Cargos

### 2.6-Asignación responsabilidades

Abrimos los issues correspondientes a Juan para cambiar el código, Rosa para subirlo con un correspondiente Commit y para hacer el pull request correspondiente.
Además dentro de los issues, abriremos los correspondientes para aprobar los cambios realizados.

* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/1) Aprobación cambios
* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/2) realización cambio 1
* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/3) realización cambio 2



 



