 

| Código| Nombre corto | Prioridad | 
|-------------------------|---------------|-------------------------|
| [01VET](01VET-crear_perfl) | Crear Perfil   | Alta |
### Crear Perfil
## Identificación

| Campo| Información|
| -----| ---- |
| Autor | Sebbbas - 25/09/2022 |
| Nombre | Crear Perfil |
| Descripción | Crear perfil con los datos nombre, identificación, Tipo de mascota, Raza, Sexo, Edad, Nombre de dueño y contraseña. |
| Datos entrada| nombre, identificación, Tipo de mascota, Raza, Sexo, Edad, Nombre de dueño y contraseña. |
| Datos salida| N/A |
| Actor | Administrador |
| Requerimiento  base  |
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![Captura de pantalla (858)](https://user-images.githubusercontent.com/112134566/194196399-8c36e13f-f7c5-41ac-abf2-9dd2dbc06581.png)


## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Registrar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|