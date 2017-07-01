# Casos de uso

<img src="https://github.com/GianFF/AdHoc/blob/casos_de_uso/app/assets/images/arquitectura/entrega_01.png" height="70%" width="120%"/>
 
### Registración
 
El abogado ingresa su email y contraseña en los casilleros correspondientes.
 
### Creación de cuenta 
 
El abogado ingresa en la aplicación, aprieta el link Crear cuenta y completa el formulario con su nombre, apellido, sexo, email, matrícula, colegio de abogados al que pertenece, cuit y una contraseña. La cuenta no podrá ser usada hasta no ser confirmada por el administrador (este feature fue deshabilitado durante la etapa de desarrollo para comodidad del developer).
Todos los datos son requeridos ya que de ellos dependen ciertos encabezados que se generan automáticamente en los escritos.
 
### Modificación de perfil
 
Para editar su perfil un abogado debe clickear el botón perfil del header y editar los campos mostrados en el modal. Una vez realizados los cambios debe ingresar su contraseña actual y apretar el botón guardar.
 
### Actualización de un cliente
 
En la solapa de creación de clientes el abogado debe rellenar el formulario y apretar el botón guardar. Tanto el nombre como el apellido son requeridos, de no cargarse se mostrará un error.
Una vez guardado se previsualiza el cliente en la misma solapa, para poder editarlo el abogado debe apretar el botón "Editar". 
Desde la misma solapa de previsualización del cliente se puede eliminar el mismo, para ello el abogado debe clickear el botón eliminar.
 
