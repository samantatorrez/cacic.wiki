# API Revision

## GET /revisiones/{idRevision}
Devuelve la revisión que corresponde al id
### Resultados
* 200 - ok + Json
* 400 - No existe revision con ese Id
* 400 - No existe la revision que se desea obtener

## GET /revisiones/
Devuelve todas las revisiones
### Resultados
* 200 - ok + Json
* 400 - No existen las revisiones que se desean obtener

## POST /revisiones/{idRevisor}/{idTrabajo}
Dado un revisor(idRevisor) y un trabajo(idTrabajo), este request asocia un trabajo con su revisor. El estado inicial es "pendiente" y la hora de creación se carga con el horario del servidor. Devuelve la revisión creada.
### Resultados
* 200 - ok + Json
* 400 - idRevisor ausente
* 400 - idTrabajo ausente
* 400 - No existe revisor
* 400 - No existe trabajo
* 400 - Revisión inválida
* 400 - No se pudo realizar el alta de la revisión

## DELETE /revisiones/{idRevision}
Elimina la revisión correspondiente al id brindado
### Resultados
* 200 - ok
* 400 - No existe revision con ese Id
* 400 - No se pudo realizar la baja de la revision