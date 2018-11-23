# CACIC 2018
### Trabajo Práctico Especial 2018 - Arquitecturas Web  

Autoras:  
Gonzalez Fernanda - fgonzalez@alumnos.exa.unicen.edu.ar  
Torrez Dara - dsamantatorrez@gmail.com

Fecha de entrega:
23/11/2018  


***

## INTRODUCCIÓN
El comité organizador del Congreso Argentino de Ciencias de la Computación necesita un sistema que le ayude a asignar evaluadores a los trabajos enviados al congreso. Para esto cuenta con un conjunto de evaluadores, calificados como “generales” cuando conocen temas generales como algoritmos, lenguajes de programación, etc., o como evaluadores “expertos” cuando conocen temas específicos como agentes, visualización, redes de comunicación, etc.  

El sistema debe designar a un evaluador para cada uno de los distintos trabajos enviados al congreso, existiendo diferentes categorías de trabajos: artículo, resumen y poster. Cada trabajo posee un conjunto de palabras claves que definen los temas tratados en el trabajo. Para asignar un evaluador, este debe haber declarado conocimiento en todos los temas del trabajo, especificados en sus palabras claves. Para el caso de los posters, basta que el evaluador tenga conocimiento en uno de los temas del poster, o sea, en una de las palabras clave.  

## REQUERIMIENTOS FUNCIONALES
* El sistema debe contar con funcionalidad para registrar un investigador, cargar un trabajo de investigación, enviar un trabajo de investigación, asignarlo para revisar a ciertos evaluadores y notificar el resultado a los autores.  

* El sistema debe permitir que un usuario cargar sus datos personales y académicos.
  * El sistema deberá proporcionar una interfaz al usuario para poder ingresar datos personales
  * Una vez cargado los datos, el sistema deberá validar que los datos sean correctos.
  * El sistema deberá persistir los datos cargados por el usuario
  * El sistema deberá notificar al usuario que se encuentra finalmente registrado en el sistema.
 
* El sistema debe soportar distintos tipos de trabajos de investigación: artículo, resumen y póster. A futuro, podría agregarse algún otro tipo de trabajo.

* Una vez que un usuario (en su rol de revisor) recibe la notificación de un artículo para revisar, puede aceptarla, rechazarla o dejarla pendiente.

* El sistema deberá enviar recordatorios a los usuarios de sus artículos pendientes de revisar.
 
* El sistema debe autenticar a todo usuario de la aplicación, cada vez que este desee utilizarlo.


## AMBIENTE DE TRABAJO
* Desarrollo en Java (backend), con el ambiente Eclipse.
* Tecnologías de integración: Hibernate, MySQL, Jersey.
* Herramientas de desarrollo: Maven, Git, JUnit.

## DESARROLLO DEL SISTEMA  
Para la realización de este proyecto, se p