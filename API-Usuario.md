# API Usuario

## GET /usuarios/{idUsuario}
Devuelve el usuario que corresponde al id
### Resultados
* 200 - ok + Json
* 400 - No existe usuario con ese Id

## GET /usuarios/
Devuelve todas los usuarios
### Resultados
* 200 - ok + Json

## POST /usuarios/
Body: {String nombre;String apellido;String rol;String lugarTrabajo;String nombreUsuario;String contrasenia;String temas;String fechaNac;String domicilio;int codPostal}

Crea un usuario
 
### Resultados
* 200 - ok + Json
* 400 - idUsuario no valido
* 400 - No se pudó crear el usuario

## DELETE /usuarios/{idUsuario}
Elimina el usuario correspondiente al id brindado
### Resultados
* 200 - ok
* 400 - No existe ese usuario

## PUT /usuarios/{idUsuario}
Body: {String nombre;String apellido;String rol;String lugarTrabajo;String nombreUsuario;String contrasenia;String temas;String fechaNac;String domicilio;int codPostal}

Actualiza un usuario dado su id
 
### Resultados
* 200 - ok + Json
* 400 - No se encontro el usuario pasado.
* 400 - Error al actualizar el usuario en la base