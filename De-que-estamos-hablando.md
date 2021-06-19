El proyecto es una suerte de modelo básico para la creación de proyectos gráficos en java para la materia Programación Avanzada. Incluye algunas de las interfaces y archivos padres necesarios para el correcto modelado de sistemas MVC.

## Pasos diseño programación avanzada

0 - Leer el enunciado y marcar en el texto los distintos elementos.
1 - Realizar el diagrama de clases.
2 - Listar las funcionalidades básicas.
3 - Realizar una lista de las ventanas.
4 - Diagramar un papel las ventanas con sus elementos.
5 - Listar de cada ventana que se necesitan para mostrar la información requerida (arrayList con datos, variables, etc...).
6 - Armar el esqueleto del proyecto con todos los paquetes.
7 - Crear los archivos mínimos requeridos por el sistema: una vista, un evento y un controlador por cada pantalla, una clase principal, las clases del modelo, un DAO por cada clase del modelo, un main.
8 - Armar gráficamente todas las ventanas del proyecto (dejar todos los nombres puestos por el diseñador al principio, luego con botón secundario/refactor/rename se van cambiando por nombres más explicativos.)
9 - Decidir si se va a seguir con la creación de los daos o con la lógica del programa, en cualquiera de los casos, una vez iniciado seguir hasta terminarlo.

## Procedimiento Factory daos

Las implantaciones del dao deben implementar la interfaz iDAO de esta forma se asegura que todos los daos van a tener las mismas funciones llamadas de la misma forma.
El archivo Factory recibe la petición de dao y retorna un nuevo objeto dao del tipo correspondiente.

## Visualización entre capas
Las vistas pueden ver a los eventos
Los eventos pueden ver vistas y controladores
Los controladores pueden ver vistas, modelos y daos.