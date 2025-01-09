# Diagrama de casos de uso
## Descripción

![Iw](https://github.com/user-attachments/assets/40cd0ef1-771c-41f9-86b1-17751baca1e4)


# Modelo de Clases
## Descripción
Este modelo conceptual de datos representa las entidades clave del proyecto, así como las relaciones entre ellas para el funcionamiento del sistema. A continuación, haremos un desglose detallado de las entidades y sus atributos:

### **1. Proyecto**
   - **Atributos:**
     - `Long id`: Identificador único del proyecto.
     - `String nombre`: Nombre del proyecto.
     - `String objetivo`: Descripción del objetivo del proyecto.
     - `LocalDate fechaApertura`: Fecha de inicio del proyecto.
     - `LocalDate fechaCierre`: Fecha de finalización del proyecto.
     - `Double presupuestoTotal`: Presupuesto total asignado al proyecto.
     - `Integer recursosHumanos`: Número total de recursos humanos asignados al proyecto.
     - `Double presupuestoRestante`: Presupuesto restante del proyecto.
     - `Integer recursosHumanosRestantes`: Número de recursos humanos restantes disponibles.

   - **Relaciones:**
     - `Convocatoria`: Un proyecto puede estar vinculado a varias convocatoria (relación de uno a varios).
     - `Recursos`: Un proyecto está asociado con un conjunto de recursos (relación de uno a uno).
     - `Ponderaciones`: Un proyecto tiene una relación con un conjunto de ponderaciones (relación de uno a uno).
     - `User`: Un proyecto está asociado con uno o más usuarios, quienes pueden estar gestionando o participando en el proyecto (relación de uno a muchos).

---

### **2. Convocatoria**
   - **Atributos:**
     - `Long id`: Identificador único de la convocatoria.
     - `String nombre`: Nombre de la convocatoria.
     - `String objetivo`: Descripción del objetivo de la convocatoria.
     - `LocalDate fechaApertura`: Fecha de inicio de la convocatoria.
     - `LocalDate fechaCierre`: Fecha de cierre de la convocatoria.

   - **Relaciones:**
     - `Proyecto`: Una convocatoria está asociada a varios proyecto (relación de uno a varios).
     - `User`: Un usuario puede estar vinculado a una convocatoria (relación de uno a muchos).

---

### **3. User**
   - **Atributos:**
     - `Long id`: Identificador único del usuario.
     - `String email`: Correo electrónico del usuario.
     - `Set<Role> roles`: Conjunto de roles asignados al usuario.

   - **Relaciones:**
     - `Proyecto`: Un usuario puede estar vinculado a uno o más proyectos (relación de uno a muchos).
     - `Convocatoria`: Un usuario puede estar vinculado a una o más convocatorias (relación de uno a muchos).
     - `Ponderaciones`: Un usuario puede estar vinculado a uno o más conjuntos de ponderaciones (relación de uno a muchos).
     - `Recursos`: Un usuario puede estar vinculado a uno o más conjuntos de recursos (relación de uno a muchos).
     - `Role`: Un usuario puede tener uno o más roles, que determinan sus permisos y funcionalidades en el sistema (relación de uno a muchos).

---

### **4. Ponderaciones**
   - **Atributos:**
     - `Long id`: Identificador único de las ponderaciones.
     - `Double ponTecnica`: Ponderación asociada a la capacidad técnica.
     - `Double ponDisponibilidad`: Ponderación asociada a la disponibilidad.
     - `Double ponOportunidad`: Ponderación asociada a la oportunidad.

   - **Relaciones:**
     - `Proyecto`: Las ponderaciones están asociadas a un proyecto (relación de uno a uno).
     - `User`: Un usuario puede tener asociadas varias ponderaciones (relación de uno a muchos).

---

### **5. Recursos**
   - **Atributos:**
     - `Long id`: Identificador único de los recursos.
     - `Double presupuestoTotal`: Presupuesto total asignado a los recursos.
     - `Integer recursosHumanos`: Número total de recursos humanos disponibles.
     - `Double presupuestoRestante`: Presupuesto restante de los recursos.
     - `Integer recursosHumanosRestantes`: Número de recursos humanos restantes disponibles.

   - **Relaciones:**
     - `Proyecto`: Los recursos están asociados a un proyecto (relación de uno a uno).
     - `User`: Un usuario puede estar vinculado a uno o más conjuntos de recursos (relación de uno a muchos).

---

### **6. Role**
   - **Atributos:**
     - `USER`: Rol de usuario estándar.
     - `ADMIN`: Rol de administrador con acceso completo.
     - `OTP`: Rol de un tipo específico de usuario (por determinar).
     - `CIO`: Rol de Chief Information Officer (responsable de tecnología).
     - `PROMOTOR`: Rol de promotor que gestiona ciertos aspectos de los proyectos.

   - **Relaciones:**
     - `User`: Un rol puede ser asignado a uno o más usuarios (relación de uno a muchos).

## Modelo Conceptual de datos
![](https://github.com/Alberto-1309/iw2024-2025-UCAWEB/blob/main/src/main/img/UML_Final2.png)

# Modelo de interfaz de usuario
Así sería nuestra primera vista de bienvenida y el inicio de sesión.

[Enlace Figma](https://www.figma.com/proto/YBty5EPg38ViuUh6LIH26J/UCAWEB?node-id=2-334&p=f&t=i4aB0JYX1Ni6Z2we-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=13%3A65)

![image](https://github.com/user-attachments/assets/b2f2e6e2-3649-4a39-b0f8-ea66be96e511)
![image](https://github.com/user-attachments/assets/2dfa2da8-649a-4b2b-9f0f-0ec3247a0b0d)