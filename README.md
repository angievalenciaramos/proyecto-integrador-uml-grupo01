# proyecto-integrador-uml-grupo01
Sistema Integral de Gestión de Atención Universitaria - Proyecto Integrador AYDS-I 2026
# Sistema Integral de Gestión de Atención Universitaria (SIGAU)

## 1. Descripción del Proyecto
Proyecto integrador de Análisis y Diseño de Sistemas (AYDS-I). Esta solución centraliza las solicitudes de atención estudiantil de una institución de educación superior, eliminando el registro manual disperso, asignando responsables claros, evitando conflictos de horarios en citas y conservando la trazabilidad histórica para la toma de decisiones.

## 2. Objetivo y Alcance
* **Objetivo General:** Analizar, modelar y diseñar una arquitectura de software y persistencia de datos que centralice y optimice la gestión de solicitudes y citas de atención estudiantil.
* **Alcance Principal:** Registro de estudiantes y solicitudes, categorización y asignación a personal responsable, programación/cancelación de citas sin traslapes, control de estados e historial, notificaciones automáticas, gestión de roles/permisos y generación de reportes operativos.
* *(Ver detalle completo de objetivos específicos y elementos fuera de alcance en `01-analisis/`).*

## 3. Equipo de Trabajo y Roles Laborales
| Integrante | Rol Laboral | Responsabilidades Principales |
| :--- | :--- | :--- |
| EDWIN López | Analista de Sistemas y Requisitos | Alcance, requisitos (RF/RNF), reglas de negocio y trazabilidad. |
| Edwin Lopez| Arquitecto de Software y Modelador UML | Diagramas de clases, paquetes, componentes y despliegue. |
| KARLA Lobato| Analista de Procesos e Interacciones | Casos de uso, actividad, secuencia, comunicación y estados. |
| KARLA Lobato| Diseñador de Datos y Persistencia | Modelo lógico, diccionario de datos, normalización y script SQL. |
| Angie Valencia | Scrum Master y Coordinador | Product Backlog, Sprint Backlogs, seguimiento y retrospectiva. |
| Angie Valencia | Responsable de Calidad, Integración y Documentación | Gestión de GitHub, control de calidad, trazabilidad y norma APA 7.|

## 4. Herramientas Utilizadas
* **Modelado UML:** StarUML versión 5.x
* **Control de Versiones y Documentación:** Git y GitHub
* **Base de Datos:** [Ej. PostgreSQL / MySQL - confirmar con el Diseñador de Datos]
* **Documentación y Gestión:** [Ej. Microsoft Word / Google Docs (APA 7ma Ed.), Excel / Trello]

## 5. Índice de Artefactos y Entregables
* 📄 **Documento de Análisis y Requisitos:** [Ver documento](./01-analisis/documento-analisis-requisitos.pdf)
* 🧩 **Modelado UML (StarUML y Exportaciones):** [Explorar carpeta UML](./02-modelo-uml/)
  * [Diagrama de Casos de Uso](./02-modelo-uml/diagramas-exportados/01-casos-de-uso.png)
  * [Diagrama de Clases Integrado](./02-modelo-uml/diagramas-exportados/06-clases.png)
  * [Diagrama de Despliegue](./02-modelo-uml/diagramas-exportados/09-despliegue.png)
* 🗄️ **Persistencia y Base de Datos:** [Modelo, Diccionario y SQL](./03-persistencia/)
* 🔄 **Gestión Ágil (Scrum):** [Backlogs y Retrospectiva](./04-scrum/)
* ✅ **Informe de Validación y Calidad:** [Ver informe](./05-validacion/informe-validacion-calidad.pdf)
* 📊 **Presentación de Defensa:** [Ver presentación](./07-presentacion/defensa-final-atencion-universitaria.pdf)

## 6. Instrucciones para Abrir el Modelo UML (`.mdj`)
1. Descargue e instale **StarUML versión 5** desde su sitio oficial.
2. Descargue el archivo [`modelo-integral-atencion.mdj`](./02-modelo-uml/modelo-integral-atencion.mdj) desde este repositorio (o clone el repositorio con `git clone`).
3. Abra StarUML 5, seleccione **File > Open...** y busque el archivo `.mdj` descargado.
4. En el panel derecho (*Model Explorer*), despliegue las vistas para navegar por cada diagrama.

## 7. Descripción Breve del Modelo de Datos
El modelo relacional está normalizado hasta Tercera Forma Normal (3FN) y mantiene correspondencia directa con el Diagrama de Clases. Incluye entidades principales como `Estudiante`, `Usuario`, `Rol`, `Solicitud`, `Categoria`, `Cita`, `Historial_Estado`, `Atencion_Resultado` y `Notificacion`, garantizando integridad referencial mediante llaves primarias (`PK`), foráneas (`FK`) y restricciones de unicidad para evitar cruces de horarios.

## 8. Video Explicativo (2 Minutos)
* 🔗 **Enlace alternativo:** [Enlace directo al video](#)

## 9. Resumen de Scrum y Conclusiones
* **Resumen Scrum:** El proyecto se ejecutó en 5 sprints iterativos (1. Requisitos, 2. Comportamiento, 3. Estructura/Arquitectura, 4. Persistencia, 5. Validación), logrando completar el 100 % de los elementos priorizados en el Product Backlog.
* **Conclusiones:** La centralización del flujo mediante un modelo orientado a objetos desacoplado y respaldado por una base de datos relacional íntegra resuelve la pérdida de información y los conflictos de agenda, brindando trazabilidad completa a la institución.