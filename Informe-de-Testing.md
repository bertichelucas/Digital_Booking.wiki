Se diseñaron y ejecutaron casos de prueba para cada una de las funcionalidades de la aplicación, así como tests de regresión al final de cada sprint.
También se realizaron tests automatizados utilizando Postman y Selenium. 

## Qué fue testeado

| FUNCIONALIDAD |  TEST MANUALES  | TEST AUTOMÁTICOS | TEST DE INTEGRACIÓN |  PASS |  FAIL | TOTAL |
| :---          |      :----:     |      :---:       |        :---:        | :---: | :---: | :---: |
| Login de usuario |       7      |         3        |           2         |   11  |   1   |   12  |
| Registro de usuario |    5      |         1        |           5         |   11  |   0   |   11  |
| Logo a Home |            3      |         0        |           1         |    4  |   0   |    4  |
| Seleccionar producto |   8      |         0        |           4         |   12  |   0   |   12  |
| Seleccionar fecha |      3      |         0        |           1         |    4  |   0   |    4  |
| Búsqueda de producto |   2      |         2        |           2         |    6  |   0   |    6  |
| Producto: ver más |      2      |         0        |           1         |    3  |   0   |    3  |
| Reserva |                2      |         6        |           3         |   11  |   0   |   11  |
| Administrar producto |   0      |         0        |           1         |    1  |   0   |    1  |
| CRUD en APIS |           0      |        38        |           3         |   41  |   0   |   41  |
| Despliegue de la infraestructura | 3  |   0        |           0         |    3  |   0   |    3  |

## Qué no fue testeado
Dentro de las funcionalidades que no fueron probadas bajo ningún tipo de prueba se encuentran las siguientes:
- Funcionamiento correcto de los mapas
- Validación de promedio de puntaje de cada sitio

## Criterios de aprobación
Se definió los siguientes criterios de aceptación para finalizar las pruebas:
* No se debe tener defectos en estado abierto de severidad crítica y/o bloqueante. 
* No se debe tener defectos en estado abierto de prioridad crítica.

## Conclusiones
Se realizó un amplio esfuerzo de testing para garantizar la calidad de la aplicación, habiendo pasado 44 de los 47 casos de prueba y quedando pendiente solamente 1 de los 3 defectos encontrados, siendo el mismo de prioridad y severidad baja. Esto sugiere que la aplicación tiene un buen nivel de calidad en términos generales.
En resumen, consideramos que el nivel de calidad general alcanzado es muy bueno, ya que se cubrieron todas las funcionalidades de la página en los tests y quedó un solo defecto encontrado pendiente, reflejo del trabajo exhaustivo realizado para garantizar la calidad de la aplicación.