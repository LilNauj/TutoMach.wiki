# Requerimientos del Sistema TutoMatch

## Requerimientos Funcionales (RF)

| ID     | Nombre                          | Descripción                                                                 |
|--------|---------------------------------|-----------------------------------------------------------------------------|
| RF-01  | Registro de Usuarios            | Permite el registro de estudiantes y tutores con datos básicos (nombre, correo, contraseña, áreas de especialización para tutores). |
| RF-02  | Perfiles de Usuarios            | Los estudiantes pueden completar su perfil académico. Los tutores definen su expertise, horarios y tarifas. |
| RF-03  | Match Inteligente con IA        | Asigna automáticamente tutores basados en el rendimiento académico del estudiante (ej: baja nota en física → tutor especializado). |
| RF-04  | Agendamiento de Tutorías        | Permite reservar sesiones en horarios disponibles con confirmación por correo. |
| RF-05  | Panel de Progreso               | Muestra gráficos interactivos del avance académico y permite registrar observaciones post-sesión. |
| RF-06  | Modo "Urgente"                  | Prioriza tutores disponibles en tiempo real para ayuda inmediata (ej: antes de exámenes). |
| RF-07  | Calificaciones y Reseñas        | Los estudiantes pueden calificar tutores y dejar reseñas. Se muestra el promedio en el perfil del tutor. |
| RF-08  | Notificaciones                  | Envía alertas por correo o en-app para confirmaciones, recordatorios y mensajes. |

## Requerimientos No Funcionales (RNF)

| ID     | Categoría       | Descripción                                                                 |
|--------|-----------------|-----------------------------------------------------------------------------|
| RNF-01 | Usabilidad      | Interfaz intuitiva en Windows Forms. Tiempo de carga máximo de 2 segundos. |
| RNF-02 | Seguridad       | Datos cifrados (contraseñas con hash). Cumplimiento de normativas de protección de datos. |
| RNF-03 | Rendimiento     | Soporta 100 usuarios concurrentes. Tiempo de respuesta del "match" <3 segundos. |
| RNF-04 | Escalabilidad   | Arquitectura modular para futuras integraciones (móvil/web). Base de datos escalable. |
| RNF-05 | Disponibilidad  | 99% uptime (excluyendo mantenimiento). Backups automáticos diarios.        |
| RNF-06 | Compatibilidad  | Funciona en Windows 10/11 con .NET Framework 4.8+.                        |
| RNF-07 | Accesibilidad   | Cumple con WCAG 2.1 AA (contraste adecuado, tamaño de texto ajustable).  |

## Prioridades
- *Críticos*: RF-01, RF-02, RF-03 (core del producto).
- *Diferenciales*: RF-03 (Match IA) y RF-06 (Modo Urgente).
- *Seguridad*: RNF-02 es no negociable.