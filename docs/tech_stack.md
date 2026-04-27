
# Stack Tecnológico: SaludDigital

## Filosofía Técnica

El proyecto se construye en fases progresivas, comenzando con tecnologías fundamentales (HTML/CSS) y escalando hacia un stack profesional fullstack. Cada fase agrega una capa de complejidad controlada.

---

## Fase 1 — Fundamentos (Actual)

| Tecnología      | Versión      | Rol en el proyecto                                                  |
| ---------------- | ------------- | ------------------------------------------------------------------- |
| **HTML5**  | Semántico    | Estructura de vistas: login, dashboard, agendamiento, analítica.   |
| **CSS3**   | Variables CSS | Sistema de diseño, layouts con Flexbox y Grid, diseño responsivo. |
| **Git**    | 2.x           | Control de versiones con commits descriptivos por convención.      |
| **GitHub** | —            | Repositorio remoto, portada con README.md.                          |

### Convención de commits (Fase 1)

```
feat: add appointment booking form (step 1 - specialty selection)
style: apply design system variables to patient dashboard
docs: update project scope with admin module features
fix: correct mobile layout overflow on citas screen
refactor: extract card component styles to reusable class
```

### Estructura de archivos (Fase 1)

```
saluddigital/
├── index.html              ← Vista principal / Login
├── dashboard-paciente.html ← Panel del paciente
├── agendar-cita.html       ← Flujo de agendamiento (3 pasos)
├── mis-citas.html          ← Listado de citas
├── dashboard-medico.html   ← Panel del médico
├── dashboard-admin.html    ← Panel administrativo
├── assets/
│   ├── icons/              ← Íconos SVG (Fase 2+)
│   └── images/             ← Imágenes del proyecto
├── css/
│   ├── variables.css       ← Variables de color y tipografía
│   ├── components.css      ← Estilos reutilizables (botones, cards, badges)
│   └── styles.css          ← Estilos globales y vistas específicas
├── docs/
│   ├── project_scope.md
│   ├── design_system.md
│   └── tech_stack.md
├── .gitignore
└── README.md
```

---

## Fase 2 — Interactividad (Próxima)

| Tecnología                | Rol en el proyecto                                               |
| -------------------------- | ---------------------------------------------------------------- |
| **JavaScript ES6+**  | Lógica de navegación entre vistas, validación de formularios. |
| **LocalStorage API** | Persistencia de citas y datos del usuario sin backend.           |
| **Fetch API**        | Preparación para consumo de servicios externos.                 |

---

## Fase 3 — Frontend Profesional (Futuro)

| Tecnología            | Rol en el proyecto                                                |
| ---------------------- | ----------------------------------------------------------------- |
| **React 18**     | Componentes reutilizables por módulo (Paciente, Médico, Admin). |
| **React Router** | Navegación entre vistas con rutas protegidas por rol.            |
| **Lucide React** | Librería de iconos vectoriales consistente.                      |
| **Recharts**     | Gráficas para el panel de analítica del administrador.          |

---

## Fase 4 — Backend y Despliegue (Futuro)

| Tecnología                     | Rol en el proyecto                                              |
| ------------------------------- | --------------------------------------------------------------- |
| **Python + Django**       | API REST para gestión de citas, usuarios y remisiones.         |
| **PostgreSQL**            | Base de datos relacional para pacientes, citas y médicos.      |
| **JWT**                   | Autenticación segura por rol (Paciente / Médico / Admin).     |
| **WhatsApp Business API** | Recordatorios automáticos de citas.                            |
| **AWS / Railway**         | Despliegue en la nube con paneles de analítica en tiempo real. |

---

## Herramientas de Desarrollo

| Herramienta               | Uso                                                               |
| ------------------------- | ----------------------------------------------------------------- |
| **VS Code**         | Editor principal con extensiones: Live Server, Prettier, GitLens. |
| **GitHub Copilot**  | Asistencia de IA para generación y completado de código.        |
| **Chrome DevTools** | Depuración, inspección responsiva (modo móvil 380px).          |
| **Figma**           | Referencia visual del prototipo de wireframes.                    |

---

## Decisiones Técnicas Clave

1. **Mobile First:** Todo el CSS se escribe primero para pantallas de 380px y se adapta hacia arriba con media queries.
2. **Variables CSS nativas:** Se prefiere `--color-teal` sobre preprocesadores (SASS) para mantener simplicidad en Fase 1.
3. **Sin frameworks CSS en Fase 1:** Se evita Bootstrap o Tailwind para consolidar el conocimiento de CSS puro.
4. **Separación de responsabilidades:** Cada archivo CSS tiene una función clara (`variables`, `components`, `styles`).
