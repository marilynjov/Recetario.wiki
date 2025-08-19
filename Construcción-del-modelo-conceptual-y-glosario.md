### UML
<img width="630" height="500" alt="Recetario UML drawio (1)" src="https://github.com/user-attachments/assets/5d346ec0-5688-4163-a76b-82a3d3957655" />



### Glosario
Término | Definición
-- | --
Administrador | Usuario responsable de gestionar la aplicación. Puede agregar, editar o eliminar recetas e ingredientes.
Receta | Conjunto de instrucciones y datos asociados a un plato (nombre, tiempo de preparación, número de personas, calorías por porción e instrucciones).
Ingrediente | Elemento básico usado para preparar una receta. Tiene nombre, unidad de medida, valor por unidad y proveedor.
IngredienteReceta | Asociación entre un ingrediente y una receta, donde se define la cantidad necesaria de un ingrediente para esa receta.
Preparación | Proceso de planificar la elaboración de una receta para un número específico de personas (PP). Utiliza los datos de la receta base (PB y TR) para calcular TP, cantidad de ingredientes y costo total.
PB (Personas Base) | Número de personas definido en la receta original. Sirve como referencia para cálculos de escalabilidad de la receta.
PP (Personas Preparación) | Número de personas para las cuales se desea preparar la receta.
TR (Tiempo Receta) | Tiempo de preparación de la receta base, definido en minutos.
TP (Tiempo Preparación) | Tiempo estimado de preparación calculado a partir de la receta base y el número de personas a preparar (PP).
