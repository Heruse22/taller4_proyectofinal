# Alcance del Proyecto: "SaludDigital — Plataforma de Citas Clínicas"

## Descripción General

SaludDigital es una aplicación web diseñada para optimizar el proceso de agendamiento de citas médicas y el seguimiento clínico en instituciones de salud colombianas (IPS y EPS). Busca reducir los tiempos de espera, minimizar las inasistencias y mejorar la comunicación entre pacientes, médicos y administradores.

## Problema que Resuelve

Según datos de la Superintendencia Nacional de Salud, entre 2018 y 2022 se registraron más de 4.4 millones de PQRD en el sistema de salud colombiano, siendo la **demora en asignación de citas especializadas** la queja más frecuente. El 21.2% de esas quejas quedó sin respuesta.

## Usuarios Objetivo

| Rol                     | Descripción                                                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Paciente**      | Persona afiliada a una EPS que necesita agendar, reprogramar o cancelar citas médicas desde cualquier dispositivo. |
| **Médico**       | Profesional de salud que requiere consultar su agenda diaria y acceder al historial básico de sus pacientes.       |
| **Administrador** | Personal de la IPS/EPS que monitorea indicadores de calidad, tiempos de espera y PQRD.                              |

## Funcionalidades Principales (Core Features)

### Módulo Paciente

1. **Inicio de sesión** con número de documento y contraseña.
2. **Agendamiento de citas en línea** (3 pasos: especialidad → fecha/hora → confirmación).
3. **Recordatorios automáticos** vía WhatsApp, SMS y correo electrónico.
4. **Gestión de citas** : ver, reprogramar o cancelar citas agendadas.
5. **Historial clínico básico** : listado de citas pasadas.

### Módulo Médico

1. **Dashboard** con resumen diario (citas, pendientes, urgencias).
2. **Agenda del día** con estado por paciente (Esperando / En consulta / Completada).
3. **Detalle del paciente** : antecedentes, citas previas y opción de generar remisión.

### Módulo Administrador

1. **Panel de métricas clave** : tasa de asistencia, inasistencias, tiempo de espera promedio.
2. **Analítica por especialidad** : barras de asistencia e identificación de demanda insatisfecha.
3. **Alertas de PQRD** : casos sin respuesta y especialidades con mayor carga de quejas.

## Reglas de Negocio

* La primera versión no requiere backend real; los datos se simularán localmente.
* La interfaz debe ser  **Mobile First** , pensada principalmente para uso desde celular.
* Cada rol tiene su propio flujo visual diferenciado por color (Paciente: teal, Médico: azul marino, Administrador: naranja).
* Los recordatorios automáticos son un elemento central de la propuesta de valor.

## Fases del Proyecto

| Fase                      | Contenido                                                         | Estado       |
| ------------------------- | ----------------------------------------------------------------- | ------------ |
| **Fase 1 (actual)** | HTML semántico, CSS con sistema de diseño, estructura de vistas | 🔄 En curso  |
| **Fase 2**          | Lógica en JavaScript, LocalStorage para persistencia de datos    | ⏳ Pendiente |
| **Fase 3**          | React + componentes reutilizables, consumo de API REST            | ⏳ Pendiente |
| **Fase 4**          | Autenticación real, base de datos, despliegue en nube            | ⏳ Pendiente |
