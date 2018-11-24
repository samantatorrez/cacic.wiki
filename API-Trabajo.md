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

## GET /trabajos/evaluador/{idEvaluador}
Devuelve los trabajos correspondientes al evaluador dado
### Resultados
* 200 - ok + Json
* 400 - Error al intentar obtener los trabajos

## GET /trabajos/evaluador/{idEvaluador}/rango
QueryParams {Long desde, Long hasta}

Devuelve los trabajos correspondientes  al evaluador dado y un rango de fechas
### Resultados
* 200 - ok + Json
* 400 - Error al intentar obtener los trabajos

## GET /trabajos/autor/{idAutor}
Devuelve los trabajos correspondientes a un autor dado
### Resultados
* 200 - ok + Json
* 400 - Error al intentar obtener los trabajos

## GET /trabajos/autor/{autorId}/revisor/{revisorId}/area/{area}
Devuelve los trabajos correspondientes a un autor, revisor y área dadas
### Resultados
* 200 - ok + Json
* 400 - Error al intentar obtener los trabajo

