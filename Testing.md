Hemos realizado el testing sobre el ejercicio implmentado por nuestros compañeros. Procedemos con el análsis del procedimiento y resultados:

## Clases de prueba
   ### Clase de Cliente
  #### Método interés
Parámetros | Particiones | Valores | V.    Ligera | V.   Pesada | Conj. Errores
-- | -- | -- | -- | -- | --
edad | (-∞,0),[0,18),[18,25],(25,∞) | -2,5,21,27 | -1,0, 17,18,25,26 | 24 | ±300   000 000
estudiando | True, False | Ambos | Ambos | Ambos | -
vivePadres | True, False | Ambos | Ambos | Ambos | -

  ### Resto de clases

Se ha procedido a hacer pruebas estandarizadas para cada método get y set de las clases restantes, no se implmentan las clases de prueba en la wiki por su sencillez, pues únicamente se ha probadoa  meter números desde los negativos hasta lo máximo positivo.

## Test fallados
En esta implmentación hemos tenido fallos por implementar mal las pruebas, por ejemplo en [ControlCuentaCorriente_MCDC](https://github.com/Bersaglieri412/ISO2-2022-BC02-Testing-P3/blob/testing/CuentaCorriente%20V%200.0.2/src/test/java/com/mycompany/cuentacorriente/ControlCuentaCorriente_MCDCTest.java):

`  
try {

            assert(c.establecerCuenta(new Cliente(15, true, true)) instanceof Vamos_que_tu_puedes);

            assert(c.establecerCuenta(new Cliente(22, true, false)) instanceof confort);

            [...]

            assert(!(c.establecerCuenta(new Cliente(26, false, true)) instanceof confort));

        }catch(EdadFueraRangoException ex){

            fail();

        } 
`

Se quedó finalmente como:

`  
try {

            assert(c.establecerCuenta(new Cliente(15, true, true)) instanceof Confort);

            assert(c.establecerCuenta(new Cliente(22, true, false)) instanceof Vamos_que_tu_puedes);

            [...]

            assert(!(c.establecerCuenta(new Cliente(26, false, true)) instanceof Bienvenido_a_la_vida_adulta));

        }catch(EdadFueraRangoException ex){

            fail();

        } 
`
De esta manera quedaron bien implmentadas las pruebas.

Con las pruebas implemetnadas probamos con una cobertura de código del 95%, adjuntamos las capturas de surefire y de jacoco:

**Surefire:**
 
![image](https://user-images.githubusercontent.com/115668275/209016247-ca644a31-66de-4ee8-bdbd-5f5e537a8aa6.png)


**Jacoco:**

![image](https://user-images.githubusercontent.com/115668275/209016289-37349ead-da1d-46da-934d-30e63f6016c6.png)

Puesto que al ejecutar las pruebas por primera vez bien implmentadas ya nos ha dado un éxito del 100%, no es necesario implemetnar ningún cambio en el código original, aumetnaremos el número de versión con un patch a la 0.0.2 pues se han añadido las clases de prueba al código de manera que se puedan usar a posteriori en el mantenimiento.

Con esto damos por finalizado el testing.