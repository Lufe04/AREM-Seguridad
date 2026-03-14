# Registro de Trabajo en Clase - Taller 5: Seguridad con STRIDE

## Fecha de la sesión
14 de marzo de 2026

## Integrantes presentes
- Luisa Carpintero
- Nicholas Triana
- Daniel Martin

## Actividades realizadas en clase

Durante la sesión se trabajó sobre el caso base de referencia **EdukIT**, una plataforma de educación virtual en América Latina.

### Flujo crítico seleccionado: Autenticación y Control de Acceso a Cursos

Se eligió este flujo porque concentra los puntos de mayor riesgo del sistema:
- Es la puerta de entrada a todos los demás servicios de la plataforma
- Gestiona identidades de múltiples tipos de usuarios (Estudiante, Docente, Administrador)
- Sus fallas impactan directamente la confidencialidad de datos académicos y personales

### Decisiones tomadas durante la sesión

1. **Delimitación del flujo**: Se definió el alcance desde el ingreso de credenciales en el portal web hasta el acceso efectivo al material del curso.
2. **Identificación de componentes**: Se mapearon 4 activos principales del flujo:
   - Portal Web (Frontend de login)
   - API de Autenticación (Backend endpoint `/api/auth/login`)
   - Servicio de Tokens JWT (gestión de sesiones)
   - Módulo de Control de Acceso a Cursos (verificación de permisos)
3. **Aplicación sistemática de STRIDE**: Para cada componente se evaluaron los 6 tipos de amenaza y se priorizaron las más relevantes según el contexto de EdukIT.
4. **Priorización por nivel de riesgo**: Se identificó la manipulación del JWT como la amenaza de nivel Crítico, dado que un atacante podría obtener control total de la plataforma sin necesidad de una contraseña válida.

### Herramientas utilizadas
- Tabla STRIDE en hoja de cálculo (siguiendo el ejemplo del curso)
- Análisis manual con referencia al modelo de amenazas de Microsoft (STRIDE)
- Marco de evaluación de riesgo: Probabilidad × Impacto

### Parte del trabajo alcanzada en clase
- Selección y justificación del flujo crítico
- Identificación de los 4 componentes del flujo
- Desarrollo de 8 amenazas STRIDE con descripción, escenario, impacto, probabilidad y mitigación
- Definición de controles existentes vs. controles recomendados

## Hallazgos más relevantes de la sesión

| Amenaza | Tipo | Nivel de Riesgo | Justificación |
|---------|------|-----------------|---------------|
| Manipulación del payload JWT | Tampering | **Crítico** | Permite elevar privilegios sin credenciales de admin |
| Exposición de datos personales en API | Information Disclosure | Alto | Incumplimiento Ley 1581 y posible multa regulatoria |
| Flooding al endpoint de login | Denial of Service | Alto | Plataforma inaccesible en horas pico de clase |
| Phishing sobre el portal de login | Spoofing | Alto | Alta probabilidad por bajo nivel de conciencia de seguridad en usuarios |

## Tareas definidas para complementar el taller

| Tarea asignada | Responsable | Fecha estimada |
|----------------|-------------|----------------|
| Completar tabla STRIDE para flujo de pagos (entrega) | Equipo | 16/03/2026 |
| Redacción del informe técnico final | Equipo | 17/03/2026 |
| Investigación de buenas prácticas y referencias | Equipo | 17/03/2026 |

---

_Este documento resume el trabajo colaborativo realizado durante la sesión del Taller 5 del curso AREM (Arquitectura Empresarial) - Universidad de La Sabana._
