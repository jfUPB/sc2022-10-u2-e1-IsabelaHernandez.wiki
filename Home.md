Welcome to the sc2022-10-u2-e1-IsabelaHernandez wiki!

## Sustentación parcial unidad 2

(Esta vez si está en el repositorio correcto :p)
¡Hola! A continuación mi sustentación/explicación paso a paso del parcial de la Unidad 2, que después de muchos errores de compilación, y un montón de commits se logró. 
Empecemos:

### Punto #1
En este caso, la función _getArray_ construirá un arreglo ingresado desde la linea de comandos (su tamaño y elementos) entonces, ¿Cómo lo resolvemos? 

1. En primer lugar, necesitamos una variable para declarar **el tamaño** , la cuál será ingresada desde la linea de comandos (_A través del scanf_). Y definimos este valor ingresado a la variable tamaño como el size.

2. Ahora, necesitamos declarar un **arreglo temporal** del tamaño ya ingresado, asignamos el espacio al mismo (_con malloc_), y almacenaremos los datos, creando entonces un ciclo for. 

3. Cada que recorremos este **ciclo**, se ingresarían los datos que conforman el arreglo, hasta que esta cantidad de datos iguale el tamaño anteriormente dado. 

Una vez teniendo los arreglos, continuamos...

### Punto #2
Para la función _arrayCommon_ requerimos encontrar los elementos en común entre dos arreglos y almacenar estos en un arreglo de salida. 
¿Por dónde empezar?

1. **Asignamos el espacio** al arreglo de salida (_con malloc_) y declaramos una variable que nos servirá para el tamaño del mismo, más adelante.

2. Si necesitamos encontrar los elementos en común, debemos **comparar**  los arreglos, esto lo logramos a través de ciclos for, dónde cada que se recorra el ciclo se compara cada elemento del primer arreglo con los elementos del segundo, _uno a uno_ (lo imagino como cuando se explica la propiedad distributiva de la multiplicación)

3. Tenemos entonces que responder la pregunta ¿Encontramos elementos a  almacenar? Dichos elementos tendrían que pasar por dos filtros para ser almacenados:
(Para esto realizamos un condicional, y utilizamos una variable que funcionaría como respuesta de sí/no)

* **Es un elemento común entre los dos arreglos:**
Si en el condicional encontramos que esta respuesta es sí, pasamos a un nuevo ciclo para verificar el siguiente filtro.

* **Este elemento no se ha encontrado ya:**
(Debido a que no podemos tener números repetidos en el arreglo de salida), recorremos este, elemento por elemento. Si encontramos que el elemento ya ha sido almacenado la respuesta se convertiría en un no, y este elemento no cumpliría las condiciones para ser almacenado, por el contrario, si el elemento no está repetido la respuesta seguiría siendo sí.

(En el código la variable _bool_ funciona como 0 = Sí, 1 = No)

4. Si la respuesta final es sí, entonces este elemento se almacena en el arreglo de salida y se incrementa la posición, la cuál al terminar de recorrer cada ciclo del código, nos permitirá definir el tamaño del arreglo de salida. 






