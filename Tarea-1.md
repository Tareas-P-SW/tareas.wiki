# Tarea 1

## ¿Cómo especificarías mejor el requerimiento? (Validación)

En nuestro caso, realizamos validación revisando si lo solicitado en el enunciado realmente resolvía el problema de gestionar inventario de forma segura, funcional y clara para el usuario. A partir de esto, proponemos una especificación de requerimientos mejorada, incluyendo tópicos (basados en supuestos) que necesita una solución funcional:

**CRUD de Productos**    
La aplicación debe permitir:

* Crear un producto con los siguientes campos obligatorios:
    * nombre, descripción, cantidad disponible, precio unitario, categoría.

* Leer o consultar productos existentes por nombre o categoría.

* Actualizar cualquiera de los campos de un producto existente.

* Eliminar productos del inventario.
    * Se asume que el nombre del producto debe ser único.

**Gestión de Stock**

* El sistema debe permitir aumentar o reducir la cantidad disponible de un producto, simulando una venta o el ingreso de nuevas unidades.

* No se permite reducir el stock por debajo de cero.

**Filtrado y Búsqueda**

* Debe ser posible buscar productos por nombre, categoría o por rango de precios.

**Generación de Reportes**

* La aplicación debe mostrar un reporte con la siguiente información:

   * Cantidad total de productos en inventario.

   * Valor total del inventario (cantidad * precio_unitario por producto).

   * Listado de productos agotados (aquellos con cantidad = 0).

**Autenticación**

* El acceso al sistema debe estar protegido mediante un inicio de sesión con nombre de usuario y contraseña.

* Solo se permite el uso del sistema a usuarios autenticados correctamente.

**Simplicidad de uso**

* Dado que el usuario final solicita una herramienta práctica y funcional, se utiliza una interfaz por consola, con menús claros y navegación simple, sin necesidad de conocimientos técnicos avanzados.

**Persistencia de datos**

* Toda la información del inventario debe persistirse en una base de datos


## ¿Cómo asegurarías que el programa cumpla el requerimiento? (Verificación)

La verificación se centra en confirmar que el producto implementado cumple con lo especificado.

1. **Pruebas Funcionales**
   - Se realizan pruebas individuales por cada módulo, como por ejemplo en el de "agregar_producto" se verifica que la inserción haya sido correcta; en el de "buscar_producto" se verifican los resultados filtrados y así sucesivamente.

2. **Comparación de Resultados**
   - Se documenta:
     - Entrada al sistema
     - Resultado esperado
     - Resultado obtenido
     - Si coincide: éxito, en caso contrario: fallo

4. **Logs**
   - Se generan registros con timestamp en un archivo .log

5. **Manejo de Excepciones**
   - Se manejan errores con "try-except" con respecto a la base de datos, con conversiones de datos y con posibles inputs inválidos.

6. **Revisión Cruzada**
   - Cada integrante ejecuta pruebas sobre el código del otro.

7. **Base de Datos**
   - Además se revisa el contenido de la base de datos directamente para validar que las operaciones hayan sido las esperadas y sean consistentes.
