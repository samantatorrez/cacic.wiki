# API Trabajo

## GET /trabajos/{idTrabajo}
Devuelve el trabajo que corresponde al id
### Resultados
* 200 - ok + Json
* 400 - No existe el trabajo que se desea obtener

## GET /trabajos/
Devuelve todas los trabajos
### Resultados
* 200 - ok + Json
* 400 - Se produjo un error al obtener los trabajos

## POST /trabajos/
Body: {String categoria;String palabrasClaves;Integer idAutor}
Crea un trabajo con un autor.
### Resultados
* 200 - ok + Json
* 400 - Autor invalido
* 400 - Se produjo un error al intentar dar de alta

## DELETE /revisiones/{idRevision}
Elimina el trabajo correspondiente al id brindado
### Resultados
* 200 - ok
* 400 - No existe el trabajo que se desea eliminar
* 400 - Error al eliminar el trabajo de la base

