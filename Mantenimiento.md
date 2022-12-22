## 1.Resumen inicial
Para tener algo en lo que basarnos a la hora de hacer un resumen sobre el estado actual del proyecto, nos iremos al pom, en concreto al site generado por los plugin PMD y BugFinder, adjuntamos las capturas de los siguientes plugins:

**PMD:**
 
![image](https://user-images.githubusercontent.com/115668275/208984413-da58942f-3c47-4eb5-a0d6-da49123516ed.png)

Empezaremos pues por los defectos que nos ha encontrado este plugin, tenemos únicamente tres que corresponderían a un fallo de escritura de código, paréntesis innecesarios encontrados en tres sitios diferentes.
Se puede consultar este informe más en profundidad en la wiki del proyecto.

**FindBug:**
  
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

Entendemos que este tipo de cambio es un cambio menor dentro del proyecto, pues consiste en modificar únicamente unas pocas líneas de código, en algunas de hecho solo hay que borrar paréntesis. Pensamos que como mucho este cambio nos llevaría como pareja, una hora trabajando, es por ello por lo que vemos viable realizar todos los cambios que nos han sido propuestos en los informes. 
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


A los cambios dados por el plugin PMD los consideraremos cambio 1, y a los cambios que nos pide FindBugs los llamaremos cambio 2, puesto que todos se peuden realizar en una misma iteración, lo consideraremos dentro del mismo cambio de versión, que será de la 0.0.2 del testing a la versión 0.0.3.

### 2.5-Prioridad asignada 
En un principio, como son pocos cambios y todos de poca relevancia a nivel de cambios en el código, todos tendrán asignada la misma prioridad, que llamaremos 1. Así pues se puede proceder a asignar Cargos

### 2.6-Asignación responsabilidades

Abrimos los issues correspondientes a Juan para cambiar el código, Rosa para subirlo con un correspondiente Commit y para hacer el pull request correspondiente.
Además dentro de los issues, abriremos los correspondientes para aprobar los cambios realizados.

* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/1) Aprobación cambios
* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/2) realización cambio 1
* [Issue](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/issues/3) realización cambio 2


El día 20 de Diciembre se comienza con el Mantenimiento, y se espera no tardar más de un día laboral, con lo que este mantenimiento debería **finalizar el día 21 de Diciembre**

### 2.7-Explicación cambios realizados
De los cambios realizados poco más hay que explicar al margen de lo que ya nos dice el propio informe. En el caso de los cambios propuestos por PMD nos encontramos con un mantenimiento correctivo corrigiendo el uso de paréntesis en varias decisiones que potencialmente podría haber causado fallos en un futuro.
En el caso de cambios propuestos por BugFinder nos encontramos ante el mismo tipo de mantenimiento, correctivo, pues dos variables que, a pesar de no ser cruciales para el código, estaban declaradas como Final. Esto podría haber causado algún problema en el futuro si cualquier función cambiara por cualquier motivo; las cambiamos pues a static. Este mantenimiento podríamos considerarlo también preventivo pues trata de corregir un posible fallo a futuro, pero como al final lo que hacemos es corregir un defecto producido por el programador mientras hacía el código, lo consideraremos correctivo a pesar de que por ahora no produzca ni vaya a producir fallo.

## 3-Informe de la ejecución
A continuación, adjuntamos un resumen de la ejecución del plan de mantenimiento realizado en el punto anterior
### 3.1-Resumen de la ejecución del plan de mantenimiento
El plan de mantenimiento se ha ejecutado según lo previsto, cada persona encargada se ha hecho cargo de su trabajo en el tiempo estimado o menos. En el caso de los cambios en el código no fue necesaria ni una hora, pero a la hora de tratar con errores en Maven, llegamos a esa hora y un poco más. Por esto la ejecución de este plan no ha durado más de un día laboral, con lo que se sigue con el plan de acabar el día 21 de Diciembre.

Hemos realizado un grupo para agrupar los cambios en una sola rama, en este caso los cambios 1 y 2 iban de la mano porque los desarrollaba un único desarrollador ya que no resultaba en un trabajo muy costoso.

### 3.2-Análisis según PMD y BugFinder
El informe que nos ha generado el código con las nuevas correcciones se encuentra subido en github, sustituyendo al anterior, algunas cosas a destacar es que ya no tendríamos ningún error a resolver:

Duplicados: 

![image](https://user-images.githubusercontent.com/115668275/208988009-c2b68617-6013-4b76-b4d1-622c9dbd8faf.png)

PMD:
  
![image](https://user-images.githubusercontent.com/115668275/208988066-c0551b7b-8519-4fc4-a505-afe5d28b8f27.png)

FindBugs:
 
![image](https://user-images.githubusercontent.com/115668275/208988081-6ffc1cef-fc5f-49b8-8d84-69e8482910a4.png)


Este vacío en esas páginas nos indica que todo el mantenimiento correctivo ha sido llevado a cabo correctamente.

### 3.3-Comparativa con la versión original o primer release
Como ya tenemos adjutnadas capturas de los dos estados del proyecto, ahora adjuntaremos el site para que se pueda ver una comparativa en profundidad:

* Site inicial (Actualmente en rama main):

  * [Site original](https://htmlpreview.github.io/?https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/blob/Mantenimiento/CuentaCorriente%20V%200.0.2/target/site/surefire-report.html)

* Site posterior al mantenimiento (Actualmente en rama mantenimiento):

  * [Site post-mantenimiento](https://htmlpreview.github.io/?https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/blob/Mantenimiento/CuentaCorriente%20V%200.0.2/target/site/summary.html)

Comprobamos eso sí que tanto las pruebas con jacoco y suefire no han fallado al volverlas a realizar en el mantenimiento, y en este caso podemos ver que siguen igual cerca de un 100% de cobertura y de éxito:

Jacoco:

![image](https://user-images.githubusercontent.com/115668275/208997284-478e448e-88cd-417c-8167-c4fa6ebb9d90.png)

Sufire:

![image](https://user-images.githubusercontent.com/115668275/208997172-af27e0aa-38ae-4577-af87-3f80fe9c5a13.png)

### 3.4-Estudio resolución de cambios

Finalmente, tras comprobar que todo sigue igual, el testing sigue correcto y se ha lelgado al nievel esperado con la mantenibilidad, decidimos hacer un pull request hacia la rama main con la nueva versión y sacaremos otra release asegurándonos de haber cambiado el número del patch a 0.0.3

Esta release será la [siguiente](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/releases/tag/Release-V0.0.3)

### 3.4-Informe de calidad
En cuanto a estándares de calidad de lo que más podremos hablar será de mantenibilidad del código y de reducción de bugs. 
Empezando por el segundo aspecto, hemos visto que en teoría ya no quedaría ningún bug según los plugins que hemos elegido de Maven, con lo que habríamos pasado de tener 10 bugs a 0.

En términos de mantenibilidad no habríamos cambiado nada del código que afectara para ello, con lo que el código es igual de mantenible que lo era después de su implementación. En este caso se trata de un código fácilmente mantenible, pues tiene muchas clases con pocas líneas de código y se reutiliza así mismo. Algún problema detectado y que sería un posible cambio añadido a futuro, sería uno de los bugs que hemos tenido que corregir, en este acso la variable que cambiamos a static. Hemos tenido que cambiar esta misma variable en diez clases, tal vez sería lógico hacer o bien otra clase que comparta esa variable con todas o tenerla como recurso compartido para no tener que realizar tantos cambios sobre un mismo asunto, pero ese sería tema de otra mantenibilidad. 


