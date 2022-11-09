 

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [04VET](04VET-Añadir_visita) | Añadir Visita   | Alta |
### Añadir Visita
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sebbbas - 25/09/2022 |
| Nombre | Crear Perfil |
| Descripción | Se ingresaran los datos de la causa de la visita de la mascota a la veterinaria y su tratamiento. |
| Datos entrada| Fecha, Hora, Síntomas, Enfermedades, Posibles causas, Revisión, Tratamiento. |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  |
| Precondiciones  | Autenticación |
| Postcondiciones | Guardar los datos en Historial Medico. |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos de Visita |  |
| 2. Hacer click sobre botón "Aceptar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar la fecha de cita sea mayor a hoy|
| | 5. Guardar la información en el historial médico con la identificación |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla |