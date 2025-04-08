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

### Organización
* **Criterio de organización y división de trabajo**:
    * Para la sección de definir y llegar a consensos para la realización de los requerimientos y respuestas a las preguntas, se hará de manera conjunta en una reunión presencial para un mejor funcionamiento y dinámica.
    * Rolando a partir de esto se encargará de la programación de la lógica de requerimientos y de la estructura general de la solución
    * Andrés se encargará de la sección de pruebas (en su definición) y decisiones sobre la estructura y motor de base de datos.

* **Repositorio y herramientas**
    * Se creó una organización ubicada en el siguiente [enlace](https://github.com/Tareas-P-SW), y el repositorio en el que se ubica el proyecto está en el siguiente [enlace](https://github.com/Tareas-P-SW/tareas).    
![Screenshot 2025-04-07 153219](https://github.com/user-attachments/assets/fa1609b3-bbb2-452f-ad8c-099998a92244)    
    * Además se creó un workspace en Slack para mejorar la comunicación, junto con integrarlo al repositorio ubicado en Github, como se puede ver en la siguiente imagen.    
![Screenshot 2025-04-07 153545](https://github.com/user-attachments/assets/ca94d17f-6c43-43de-8518-5aeb17ef8f5c)     

* **Flujo de administración del código fuente**
    * Para la administración del código fuente, seleccionamos el paradigma Git Flow, ya que ofrece una estructura clara y organizada para manejar el desarrollo colaborativo, permitiendo separar las versiones estables del código (rama main) de las versiones en desarrollo (rama develop). Este enfoque facilita la incorporación de nuevas funcionalidades a través de ramas feature/*, la preparación de entregas mediante release/* y la corrección de errores urgentes con hotfix/*. 
    * Como parte de la administración, se definieron estas reglas: se activó la protección de ramas en main y develop, de modo que no se pueda hacer push directo a estas ramas. Además, se exigió al menos un revisor/aprobador por cada pull request a main, con el fin de asegurar calidad y revisión cruzada del código. Esto permite validar que los cambios propuestos cumplen con los estándares del proyecto y se alinean con los requerimientos antes de ser integrados al repositorio principal.   
![Screenshot 2025-04-07 183336](https://github.com/user-attachments/assets/c61f6256-3d68-4851-9213-86140af13332)

### Problemas encontrados
   * La mayor parte de los problemas fueron principalmente de feedback de la app hacia el usuario, que con algunos arreglos menores pudieron ser solventados de manera efectiva. Algunos detalles de casos absurdos fueron indicados en la seccion de indefiniciones dado a su bajo impacto.

### Pruebas
   * Se realizaron 2 grupos de pruebas individuales que posteriormente fueron cruzadas para un segundo ciclo de pruebas, las cuales buscaron mitigar efectivamente los problemas observados durante el ciclo 1. Los datos de estas pruebas y su realizacion pueden ser observados aqui: https://usmcl-my.sharepoint.com/:f:/g/personal/andres_saldiass_usm_cl/EmSFqomlmi1Ehr6B6cQ5Gm8Boh[PS](https://usmcl-my.sharepoint.com/:f:/g/personal/andres_saldiass_usm_cl/EmSFqomlmi1Ehr6B6cQ5Gm8BohPS1UIFk2pJ5MK_4CIIQg?e=bD5iWu)1UIFk2pJ5MK_4CIIQg?e=bD5iWu
