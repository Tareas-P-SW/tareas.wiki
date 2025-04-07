# Tarea 1

En nuestro caso, realizamos validación revisando si lo solicitado en el enunciado realmente resolvía el problema de gestionar inventario de forma segura, funcional y clara para el usuario. A partir de esto, proponemos una especificación de requerimientos mejorada, basada en lo que realmente necesita una solución funcional:

* El sistema debe permitir acceso únicamente a usuarios autenticados.

* Solo un usuario autenticado puede registrar nuevos usuarios.

* No se debe permitir ingresar ni actualizar productos con stock negativo ni precios negativos.

* Las contraseñas deben almacenarse de forma segura (con hashing).

* Debe existir una validación de datos de entrada para evitar errores en ejecución.

* Se deben generar logs para tener trazabilidad de las acciones importantes.