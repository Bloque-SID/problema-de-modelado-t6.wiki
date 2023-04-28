# Promps usados para el trabajo

Utilizamos ChatGpt para la elaboración de los inserts. Los siguientes son ejemplos de la forma en que ingresamos los prompts:

### Entrada
![image](https://user-images.githubusercontent.com/93087966/235150473-4f7440e5-bd47-4a16-af41-bf33dac00d9a.png)

### Salida
![image](https://user-images.githubusercontent.com/93087966/235150385-a6c75137-1882-402e-8a80-85fc6af491a4.png)

### Entrada
![image](https://user-images.githubusercontent.com/93087966/235150590-fc13d545-0104-4f7b-87a0-90be4b9ddb16.png)

## Salida
![image](https://user-images.githubusercontent.com/93087966/235150681-31e209be-2a05-436a-9160-ce992a83c5f3.png)


# Dificultades
Una de las mayores dificultades al momento de trabajar con el programa de inteligencia artificial ChatGpt fue el límite máximo de caracteres que este permite por cada salida de datos. Como uno de los objetivos era tener 50 inserts por cada una de las tablas, esta labor debía hacerse con una estrategia específica. Otra de las dificultades radicó en que los datos debían ser consistentes, no solo dentro del contexto de la empresa ReparaTodo, sino entre sí (Por ejemplo, los Id de las claves foráneas debían coincidir entre tablas).

# Soluciones y Estrategias
Ante el reto de hacer 50 inserts por cada tabla, decidimos usar 2 métodos distintos para esta labor. El primer método consistía en generar hasta 20 inserts aproximadamente por consulta. Sin embargo, este método tomaba tiempo. El segundo método consistió en usar una aplicación mediadora: conseguimos los resultados de una forma distinta, pidiéndole tablas de datos, en lugar de la estructura "INSERT INTO *table* ...", de la siguiente forma:
  

### Entrada y salida
![image](https://user-images.githubusercontent.com/93087966/235197765-9e82bc2c-e984-4df5-9bac-a02554fd9f0e.png)
![image](https://user-images.githubusercontent.com/93087966/235197881-a5a43686-f8a5-4267-85b5-e0f0c22144a5.png)


De modo que las salidas proporcionadas por el programa las usamos para generar la inserción de los datos por medio de otro sitio web, el cual retorna instrucciones de inserts a partir de datos proporcionados en forma de tabla.

Link de sitio web auxiliar: https://tableconvert.com/sql-generator