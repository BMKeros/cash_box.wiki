### Welcome to the cash_box wiki!


**Como cambiar lo que aparece en el broadcrumbs cuando se ve o edita un modelo?**

Se debe agregar el atributo _rec_name al modelo este llevara por valor el nombre de otro atributo del modelo que es lo que se va a mostrar.  


**Como crear los archivos de control de restricciones y seguridad de grupos en odoo 10**

PASO 1:
Se creara 2 archivos en la carpeta MY_MODULE/security/ si no existe la carpeta créala. 1

NOTA: si usaste el scaffold de odoo 10 para crear tu modulo esta carpeta estará creada con un archivo dentro.

El primer archivo se llama ir.model.access.csv, este es un archivo csv que lleva esta estructura

id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink

* id => hace referencia al id de la restricción que se esta creando
* name => hace referencia al nombre de la restricción.
* model_id:id => hace referencia al _name del modelo, ojo este debe comenzar el nombre con la palabra 'model_'
* group_id:id => hace refecencia al id que se le dara a la restriccion-grupo, este id es el que sera usado para aplicar las restricciones a la vista, mas adelante se observara.
* perm_read => hace referencia a la permisologia de leer, su valor puede ser 0 o 1
* perm_write => hace referencia a la permisologia de escribir, su valor puede ser 0 o 1
* perm_create => hace referencia a la permisologia de crear, su valor puede ser 0 o 1
* perm_unlink => hace referencia a la permisologia de eliminar, su valor puede ser 0 o 1

