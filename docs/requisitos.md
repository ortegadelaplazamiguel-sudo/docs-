docs/requisitos.md
# Requisitos · PrestaVal
 
## 1. Roles


| Rol | ¿Quién es en la vida real? | ¿Qué necesita conseguir? |
| :--- | :--- | :--- |
| **Alumno/a** | Estudiante del IES con carné de biblioteca. | Reservar un portátil o un libro para un día concreto. |
| **Bibliotecario/a** | Profesor/a de guardia en la biblioteca. | Ver las reservas del día y marcar las devoluciones. |
| **Profesor/a** | Docente de una materia. | Ver libros disponibles para utilizar en sus clases. |
| **Director/a** | Director/a del centro. | Consultar incidencias con libros para identificar al alumno. |

## 2. Requisitos funcionales

| ID | Descripción | Rol | Prioridad |
| :--- | :--- | :--- | :---: |
| **RF-01** | Consultar el catálogo de portátiles y libros con su disponibilidad. | Alumno/a | M |
| **RF-02** | Reservar un artículo para una fecha y una franja horaria. | Alumno/a | M |
| **RF-03** | Marcar un préstamo como devuelto. | Bibliotecario/a | M |
| **RF-04** | Revisar la fecha de devolución de un libro. | Bibliotecario/a | M |
| **RF-05** | Actualizar y consultar datos del carné del alumno. | Alumno/a | M |
| **RF-06** | Poner incidencias a alumnos. | Bibliotecario/a | M |
| **RF-07** | Consultar horario de apertura de la biblioteca. | Alumno/a | M |
| **RF-08** | Consultar qué profe es el encargado de la biblioteca cada día. | Profesor/a | M |





## 3. Requisitos no funcionales

| ID | Categoría | Descripción del requisito | Método de verificación |
| :--- | :--- | :--- | :--- |
| **RNF-01** | **Usabilidad** | Una reserva se completa en 3 clics o menos. | Prueba con un compañero, contando clics. |
| **RNF-02** | **Responsive** | Se ve y se usa bien en un móvil de 360 px de ancho. | Modo dispositivo de las DevTools. |
| **RNF-03** | **Rendimiento** | La web se ve fluida y sin tiempos de carga largos. | Usando la web. |
| **RNF-04** | **Funcionalidad** | Los datos se registran correctamente y no se pierden. | Comprobando que los datos se han guardado. |
| **RNF-05** | **Accesibilidad** | Fácil de acceder en cualquier dispositivo. | Entrando en la web desde distintos dispositivos. |
| **RNF-06** | **Rapidez** | Recuerda tus datos e inicia sesión automáticamente. | Midiendo el tiempo que se tarda en entrar. |

git push

