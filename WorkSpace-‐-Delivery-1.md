# WorkSphere - Diseño Detallado

## Generalidades del Proyecto

### Descripción del Problema y su Solución
Se requiere desarrollar una plataforma o aplicación móvil que centralice y personalice la información sobre eventos futuros según los intereses de los usuarios. Actualmente, la información sobre eventos está fragmentada, dificultando su acceso y organización. La plataforma permitirá búsquedas personalizadas, enviará notificaciones con información actualizada, y facilitará tanto la compra como la inscripción a los eventos. Además, integrará funciones de interacción social y generará un código QR que se enviará por correo, optimizando el proceso de verificación al ingresar a los eventos. El objetivo es mejorar la experiencia del usuario en la planificación y asistencia a eventos de interés.

### Metodología y Prácticas Ágiles

#### Marco Ágil Propuesto: Scrum
Scrum es uno de los marcos ágiles más utilizados y efectivos para proyectos de desarrollo de software, especialmente cuando el alcance y los requisitos del proyecto pueden evolucionar con el tiempo. En este caso, dado que el proyecto implica múltiples funcionalidades (búsquedas personalizadas, notificaciones, interacción social, generación de códigos QR), Scrum permite manejar de manera iterativa y flexible estos desarrollos, entregando valor al usuario final en ciclos cortos y obteniendo feedback continuo.

#### Prácticas Ágiles a Utilizar y Justificación

- **Sprint Planning (Planificación de Sprint):**
  - **Cómo se utilizará:** Antes de cada sprint, el equipo realizará una sesión de planificación para definir qué historias de usuario se incluirán en el sprint. Se estimarán los esfuerzos necesarios utilizando la técnica de estimación de puntos de historia (en Fibonacci), priorizando según el valor para el usuario y la complejidad técnica.
  - **Justificación:** Permite al equipo enfocar esfuerzos en entregables específicos y alcanzables dentro de un marco temporal (normalmente de 2 semanas), asegurando un progreso constante y manejable.

- **Sprint Review (Revisión de Sprint):**
  - **Cómo se utilizará:** Al final de cada sprint, se llevará a cabo una revisión para mostrar lo que se ha completado. Los stakeholders podrán ver el progreso y dar su feedback sobre los incrementos de producto.

- **Backlog Refinement (Refinamiento del Backlog):**
  - **Cómo se utilizará:** Revisión continua del backlog de producto para asegurar que las historias de usuario estén claras, priorizadas y listas para ser trabajadas en los próximos sprints.
  - **Justificación:** Mantiene el backlog ordenado y relevante, lo que facilita una planificación más efectiva de los sprints futuros.

- **Definición de Hecho (Definition of Done):**
  - **Cómo se utilizará:** El equipo definirá claramente qué significa que una historia de usuario esté "hecha", incluyendo criterios como pruebas completas, documentación adecuada y aprobación de QA.

### Personas y Roles del Proyecto

| Persona            | Contacto               | Rol                            |
|--------------------|------------------------|---------------------------------|
| Esteban Salazar    | esalazaro@eafit.edu.co | Scrum Master / Coordinador      |
| Samuel Santamaria  | ssantamars@eafit.edu.co| Desarrollador                   |
| Alejandro Osorno   | jaosornob@eafit.edu.co | Desarrollador                   |
| Juan Pablo Betancourt | jpbetancoa@eafit.edu.co | Desarrollador                |

## Público Objetivo y Contexto

![Imagen1](https://github.com/user-attachments/assets/cca0b4d4-2750-4a73-aa1a-f3939df032da)

### Descripción del Proceso de Interacción

- **User Journey**

![Imagen2](https://github.com/user-attachments/assets/67acfef7-6cfe-4e4a-a437-08f875691cd1)

- **User Persona**

![Imagen3](https://github.com/user-attachments/assets/75523f89-d8b1-48b0-b8e1-eb2caa4d56b2)

- **Casos de Uso**

![Imagen4](https://github.com/user-attachments/assets/f789d9aa-4d1d-4889-bd10-24eb74b60a95)

- **Secuencias**

![Imagen5](https://github.com/user-attachments/assets/c804f94f-b314-4f6a-a5c7-97507f612680)

- **Clases**

![Imagen6](https://github.com/user-attachments/assets/e2c11e25-74fc-42db-933d-e4c5250924a4)

- **Esquema Preconceptual**

![Imagen7](https://github.com/user-attachments/assets/46e05394-c72f-4b75-84bc-69f485f95665)

### Glosario de Términos

- **Centralización de Información:** Proceso de consolidar información dispersa sobre eventos en un solo lugar para facilitar el acceso y la organización.
- **Personalización de Contenidos:** Adaptación de la información presentada al usuario según sus preferencias y comportamientos previos para mejorar la relevancia de los eventos sugeridos.
- **Notificaciones Personalizadas:** Alertas enviadas al usuario sobre actualizaciones, recordatorios o nuevos eventos que coincidan con sus intereses.
- **Interacción Social:** Funcionalidades que permiten a los usuarios compartir eventos, conectarse con otros asistentes y participar en discusiones relacionadas.
- **Código QR:** Código de barras bidimensional que almacena información y se utiliza para la verificación rápida de la entrada a eventos mediante escaneo.
- **Experiencia de Usuario (UX):** Calidad de la interacción del usuario con la plataforma, incluyendo facilidad de uso, accesibilidad y satisfacción general.

## Determinación de Necesidades

### Recolección de Información

### Sesión # 001 - Fecha: 09/08/2024

| **Elemento**                         | **Descripción**                                                                                                                                          |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descripción de la técnica usada**  | Scrum Meeting: Se utilizó una reunión de planificación de sprint (Sprint Planning) para definir las tareas y objetivos del sprint.                        |
| **Evidencias de realización de la sesión** | Minutas de la reunión, capturas de pantalla del backlog de Github con las historias priorizadas, lista de asistentes.                                   |
| **Participantes de la sesión**       | Todos                                                                                                                                                    |
| **Temas tratados**                   | Definición del alcance del sprint, priorización de historias de usuario, estimación de puntos de historia, asignación de tareas.                          |
| **Conflictos presentados**           | Diferencias en la estimación de puntos de historia entre los desarrolladores. Se resolvió mediante una discusión facilitada por el Scrum Master.           |
| **Conclusiones de la sesión**        | Sprint planificado con 5 historias de usuario acordadas. Se acordó realizar una reunión adicional para refinar el backlog a mitad de sprint.              |
| **Información recopilada**           | Historias de usuario priorizadas, lista de tareas asignadas, acuerdo sobre la definición de hecho (DoD) para las historias de este sprint.               |


### Exploración de Antecedentes y Aplicaciones Similares

#### Eventbrite

![image](https://github.com/user-attachments/assets/f81d2ca6-0fd2-47d1-a300-34ff67d66b2f)

- [Eventbrite](https://www.eventbrite.co)
- **Descripción:** Eventbrite es una plataforma integral para la gestión de eventos que permite a los usuarios explorar, crear y promocionar eventos locales. Ofrece soluciones desde el registro de eventos hasta la aceptación de pagos.
- **Diferencias con WorkSphere:** WorkSphere se especializa en eventos relacionados con el desarrollo profesional y el networking, todos los cuales son de acceso gratuito para los usuarios.

#### Whova

![image](https://github.com/user-attachments/assets/bee3cee6-43b8-4f53-8fc0-10658b7f8a16)

- [Whova](https://whova.com/)
- **Descripción:** Whova es una aplicación de eventos que facilita la gestión de conferencias, exposiciones y reuniones. Ofrece herramientas para la interacción en tiempo real como chats y encuestas y permite a los organizadores personalizar la experiencia del evento.
- **Diferencias con WorkSphere:** WorkSphere ofrece un análisis más detallado y personalizado, permitiendo a los organizadores gestionar eventos de manera más precisa.

#### Eventscase

![image](https://github.com/user-attachments/assets/577ef100-e03d-4075-854c-e37cdc8754e1)

- [Eventscase](https://eventscase.com/es/)
- **Descripción:** Eventscase es una plataforma completa para la gestión de eventos presenciales, virtuales e híbridos. Ofrece una amplia gama de herramientas para la planificación, promoción y ejecución de eventos.
- **Diferencias con WorkSphere:** WorkSphere se enfoca en una interacción más personal y presencial, priorizando el contacto directo y la experiencia en vivo.

## Visión de Producto, User Story Mapping y Backlog

### Visión de Producto y User Story Mapping
- **Visioning**

![image](https://github.com/user-attachments/assets/6be363c5-7eb5-4888-af7d-6117fe45a1ff)

- **Story Mapping**

![image](https://github.com/user-attachments/assets/ebe2cca9-5df9-4954-9207-cd22acf4bbc4)


### Backlog de Producto

### GitHub
- [WorkSphere - GitHub Repository](https://github.com/osozzz/WorkSphere)

![image](https://github.com/user-attachments/assets/31468014-eb7a-4902-9a69-89311a5ac5c3)


### Azure

![image](https://github.com/user-attachments/assets/f18537c3-c8d8-4bea-8f58-9cee715cef0c)


## Sprint Backlog

### GitHub
- [WorkSphere - GitHub Repository](https://github.com/osozzz/WorkSphere)

![image](https://github.com/user-attachments/assets/2b18537d-5566-4eb9-9f83-5999fab278f5)


### Azure

![image](https://github.com/user-attachments/assets/c53a8f06-b3fc-490c-99c7-994b7567d358)

## Prototipos Iniciales

![image](https://github.com/user-attachments/assets/a15ad362-afde-43ee-beac-d53b643378f0)

![image](https://github.com/user-attachments/assets/7d91e547-36ab-4840-88e6-2fd95fa9a417)

---

**Desarrollo de WorkSphere**  
**Equipo de trabajo:** Esteban Salazar, Juan Pablo Betancourt, Samuel Santamaria, Alejandro Osorno  

**Universidad EAFIT – Ingeniería de Sistemas**
