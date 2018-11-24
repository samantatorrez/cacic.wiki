En esta sección comentaremos el microservicio implementado en Java SpringBoot, que era parte de los requerimientos del trabajo práctico y se nos pedía diseñar la funcionalidad de obtener todos los trabajos enviados por un determinado autor.

[Repositorio del microservicio](https://github.com/samantatorrez/cacic-boot)

Tuvimos problemas con las queries, asi que solo pudimos hacerlo correr y que muestre strings. Creamos un test que comprueba que llama a la url.

Manualmente se puede probar levantando la app y con esta url y queries:

[http://localhost:8080/trabajo/autor/1](http://localhost:8080/trabajo/autor/1)

INSERT INTO `usuario` (`id_usuario`, `apellido`, `cod_postal`, `contrasenia`, `domicilio`, `fecha_nac`, `lugar_trabajo`, `nombre`, `nombre_usuario`, `rol`, `temas`) VALUES (NULL, 'a', '33', 'a', NULL, NULL, 'aa', 'a', 'a', 'autor', 'ciencia'), (NULL, 'r', '4', 'r', 'r', NULL, 'r', 'r', 'r', 'revisor', 'ciencia'); 

INSERT INTO `trabajo` (`id_trabajo`, `categoria`, `palabras_claves`, `fk_autor`) VALUES (NULL, 'resumen', 'ciencia', '1'); 

INSERT INTO `trabajo` (`id_trabajo`, `categoria`, `palabras_claves`, `fk_autor`) VALUES (NULL, 'resumen', 'ciencia', '1'); 

INSERT INTO `revision` (`id_revision`, `estado`, `fecha_creacion`, `fk_evaluador`, `fk_trabajo`) VALUES (NULL, 'pendiente', '2018-11-23', '2', '1'), (NULL, 'pendiente', '2018-11-23', '2', '2');



