# Ejercicio 3 – Diseño de Prompt y Explicación

## Prompt propuesto

Eres un arquitecto de software especializado en bases de datos.  
Crea un **esquema de base de datos relacional para una app de gestión de tareas**.  
Incluye las tablas necesarias (usuarios, proyectos, tareas, subtareas, etiquetas y comentarios).  
Indica **claves primarias, foráneas e índices** básicos.  
Propón además **validaciones** (por ejemplo, campos obligatorios, longitudes y tipos de datos) y **reglas de negocio**, como:

- Solo los miembros de un proyecto pueden editar sus tareas.  
- Una tarea no puede completarse si tiene subtareas pendientes.  
- Al marcar una tarea como “hecha”, debe registrarse la fecha y el usuario que la cerró.

Entrega el resultado en tres secciones:
1. Esquema SQL de las tablas.  
2. Lista de validaciones y restricciones.  
3. Reglas de negocio resumidas.

---

## Explicación breve

Diseñé el prompt pensando en que la IA actúe como un **especialista técnico**, pero con instrucciones claras y aplicables.  
Primero, definí el **rol y objetivo**: crear una base de datos funcional para una app de gestión de tareas.  
Luego, especifiqué las **entidades principales** y relaciones necesarias para orientar la respuesta.  
Agregué ejemplos concretos de **reglas de negocio** para que el modelo no solo propusiera la estructura, sino también la lógica de funcionamiento.  
Finalmente, pedí una **salida organizada** en tres secciones (SQL, validaciones y reglas), lo que permite usar el resultado directamente en el desarrollo:

- El **esquema SQL** serviría para crear las tablas en PostgreSQL.  
- Las **validaciones** se aplicarían en la API o el frontend.  
- Las **reglas de negocio** guiarían la lógica en el backend y las pruebas unitarias.

Con este diseño, el prompt permite obtener una respuesta clara, útil y coherente con un proyecto real de gestión de tareas.

---