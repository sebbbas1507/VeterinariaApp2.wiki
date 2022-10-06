
| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [05VET](05VET-Eventos_pendientes) | Eventos Pendientes   | Alta |
### Eventos Pendientes
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sebbbas - 25/09/2022 |
| Nombre | Eventos Pendientes |
| Descripción | Se muestra la información de las próximas citas o tratamientos de las mascotas. |
| Datos entrada|  |
| Datos salida| Eventos Pendientes |
| Actor | Administrador- Dueño Mascota |
| Requerimiento  base  |
| Precondiciones  | Autenticación |
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos]([https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png%29%7C)

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Comprobar la Autenticación |  |
| 2. Hacer click sobre botón "Eventos Pendientes"| 3. Validar que existan eventos Pendientes   |
| | 4. Buscar citas pendientes |
| | 5. Buscar si hay tratamientos |
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. No existen eventos pendientes | 3.1. No se encuentran datos   |
|  | 3.2. Mensaje en pantalla "No se Encuentran Datos"|
|  | 3.3. Volver a la pantalla de inicio|