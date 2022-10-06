

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [03VET](03VET-Abrir-historial) | Abrir historial medico   | Alta |
### Historial Medico
## Identificacion
| Campo| Información|
| -----| ---- |
| Autor | Sebbbas - 25/09/2022 |
| Nombre | Historial medico |
| Descripción | En la ventana principal de la cuenta se seleccionara la opción "desplegar historial medico" para mostrar la historia clínica de la mascota. |
| Datos entrada| N/A |
| Datos salida| Historial clínico de la mascota |
| Actor | Administrador - Dueño de Mascota |
| Requerimiento  base  |
| Precondiciones  | Autenticación |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer clic sobre botón "Desplegar Historial Medico"| 3. Validar que este autenticado  |
| | 4. Validar que exista Historial Medico|
| | 5. Buscar y Mostrar el Historial Medico de la mascota |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 4. No existe historial medico | 4.1. No se encuentra  |
|  | 4.2. Mensaje en pantalla "No existe historial medico"|
|  | 4.3. Mostrar la vetana de Agregar visita|