 

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [06VET](06VET-Agendar_visita) | Agendar Visita   | Alta |
### Agendar Visita
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sebbbas - 25/09/2022 |
| Nombre | Agendar Visita |
| Descripción | Agendar una vistita en una fecha próxima disponible en el calendario con los datos fecha de la cita, hora de la cita, identificación. |
| Datos entrada| identificación, fecha visita, Hora visita. |
| Datos salida| Mensaje de confirmación |
| Actor | Administrador- Dueño mascota  |
| Requerimiento  base  |
| Precondiciones  | Autenticacion|
| Postcondiciones | Guardar visita en sistema |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos de cita |  |
| 2. Hacer clic sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de cita sea mayor a la actual|
| | 5. Validar la fecha y hora de cita este disponible |
| | 6. Validar el tipo de fecha según la e |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos" |
|  | 3.3. Volver a la pantalla Eventos Pendientes |