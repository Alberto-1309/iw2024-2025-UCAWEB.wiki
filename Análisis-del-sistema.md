# Diagrama de casos de uso
## Descripción

#### **Front Office**

1. **Ofrecer web de bienvenida**

   **Descripción**: El sistema proporciona una página web de bienvenida donde los usuarios pueden acceder a la plataforma. Esta página servirá como punto de entrada y dará una visión general de la cartera de proyectos de TI en la Universidad de Cádiz.

   **Actores Involucrados**: Usuario general, Interesados.

   **Flujo Principal**:
   - El usuario ingresa a la página de inicio.
   - La página muestra un mensaje de bienvenida y opciones para visualizar los proyectos actuales y otras funcionalidades.

---

2. **Visualizar proyectos de la cartera del año en curso**

   **Descripción**: Los usuarios pueden consultar la lista de proyectos tecnológicos en curso para el año en curso en la Universidad de Cádiz. 

   **Actores Involucrados**: Usuario general, Interesados.

   **Flujo Principal**:
   - El usuario selecciona la opción de ver proyectos del año en curso.
   - El sistema muestra la lista de proyectos disponibles, incluyendo su estado, avance, y otras características relevantes.

---

3. **Solicitar proyecto**

   **Descripción**: Permite a los usuarios interesados solicitar un proyecto tecnológico para su desarrollo en la universidad.

   **Actores Involucrados**: Usuario registrado.

   **Flujo Principal**:
   - El usuario selecciona la opción de solicitar un proyecto.
   - El sistema permite ingresar la descripción del proyecto y los objetivos esperados.
   - La solicitud es enviada para ser procesada.

---

4. **Avalar proyecto**

   **Descripción**: Los promotores o responsables pueden avalar un proyecto, confirmando su apoyo y recomendación para su continuación.

   **Actores Involucrados**: Promotor, responsable del proyecto.

   **Flujo Principal**:
   - El promotor selecciona el proyecto a avalar.
   - El sistema registra el aval y notifica a los interesados y responsables.

---

5. **Ver mis proyectos**

   **Descripción**: Los usuarios pueden ver los proyectos que han solicitado o en los que están involucrados.

   **Actores Involucrados**: Usuario registrado.

   **Flujo Principal**:
   - El usuario accede a la sección “Mis proyectos”.
   - El sistema muestra la lista de proyectos relacionados con el usuario.

---

6. **Registrar usuario (en dos fases y con fortaleza de contraseñas)**

   **Descripción**: Los nuevos usuarios pueden registrarse en la plataforma en dos fases, garantizando que las contraseñas sean seguras.

   **Actores Involucrados**: Usuario nuevo.

   **Flujo Principal**:
   - El usuario ingresa su información personal en la primera fase.
   - El sistema verifica la fortaleza de la contraseña.
   - En la segunda fase, se confirman los datos y se finaliza el registro.

---

7. **Consultar y modificar datos personales**

   **Descripción**: Los usuarios pueden consultar y modificar sus datos personales en cualquier momento.

   **Actores Involucrados**: Usuario registrado.

   **Flujo Principal**:
   - El usuario selecciona la opción para consultar sus datos personales.
   - El sistema muestra los datos registrados.
   - El usuario puede modificar los datos y guardarlos.

---

8. **Eliminar datos personales**

   **Descripción**: Los usuarios pueden eliminar sus datos personales de la plataforma si lo desean.

   **Actores Involucrados**: Usuario registrado.

   **Flujo Principal**:
   - El usuario selecciona la opción de eliminar sus datos personales.
   - El sistema solicita confirmación antes de proceder a la eliminación.
   - Los datos son eliminados de la base de datos del sistema.

---

#### **Back Office**

1. **Gestionar usuarios**

   **Descripción**: El administrador puede gestionar los usuarios del sistema, incluyendo la creación, eliminación, o modificación de cuentas.

   **Actores Involucrados**: Administrador.

   **Flujo Principal**:
   - El administrador accede a la lista de usuarios.
   - El administrador puede crear, eliminar o modificar usuarios según sea necesario.

---

2. **Gestionar convocatorias**

   **Descripción**: El administrador puede gestionar las convocatorias para nuevos proyectos, incluyendo la apertura y cierre de plazos.

   **Actores Involucrados**: Administrador.

   **Flujo Principal**:
   - El administrador accede a la sección de convocatorias.
   - Puede crear nuevas convocatorias, configurar fechas y condiciones de cierre.
   - Los usuarios interesados pueden acceder a las convocatorias activas.

---

3. **Gestionar proyectos (priorización, estado, avance y otros datos)**

   **Descripción**: Los administradores pueden gestionar los proyectos, incluyendo su priorización, seguimiento del estado y avance.

   **Actores Involucrados**: Administrador, CIO, Oficina Técnica de Proyectos.

   **Flujo Principal**:
   - El administrador revisa los proyectos actuales.
   - Se pueden modificar los estados de los proyectos, su avance y se realiza la priorización.
   - Se notifica a los interesados sobre los cambios.

---

4. **Evaluar estratégicamente los proyectos**

   **Descripción**: El CIO evalúa los proyectos en base a su alineamiento estratégico con los objetivos de la universidad.

   **Actores Involucrados**: CIO.

   **Flujo Principal**:
   - El CIO evalúa cada proyecto en relación con la estrategia de la universidad.
   - Los proyectos son priorizados en base a su alineación estratégica.

---

5. **Valorar técnicamente los proyectos**

   **Descripción**: La Oficina Técnica de Proyectos evalúa la idoneidad técnica de las propuestas presentadas.

   **Actores Involucrados**: Oficina Técnica de Proyectos.

   **Flujo Principal**:
   - Los técnicos valoran cada proyecto según criterios técnicos.
   - Se proporciona una calificación técnica para cada proyecto.

---

6. **Estimar recursos necesarios para los proyectos**

   **Descripción**: La Oficina Técnica de Proyectos estima los recursos necesarios (humanos y materiales) para llevar a cabo los proyectos.

   **Actores Involucrados**: Oficina Técnica de Proyectos.

   **Flujo Principal**:
   - La Oficina Técnica revisa los proyectos y evalúa los recursos necesarios.
   - Se realiza una estimación de los recursos y se proporciona al administrador para su revisión y ajuste.

---

### **Actores**

- **Usuarios Generales**: Interesados que desean visualizar proyectos, solicitar y avalar proyectos.
- **Promotores**: Responsables de avalar proyectos.
- **Administrador**: Gestión general del sistema, manejo de usuarios, convocatorias y proyectos.
- **CIO**: Responsable de la evaluación estratégica y priorización de proyectos.
- **Oficina Técnica de Proyectos**: Encargados de la evaluación técnica y estimación de recursos.

---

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