# 🏥 SaludDigital — Plataforma de Citas y Seguimiento Clínico

> Propuesta tecnológica para transformar la experiencia del paciente en IPS y EPS colombianas.

---

## 📋 Descripción

**SaludDigital** es una aplicación web que centraliza el agendamiento de citas médicas, la gestión de remisiones y el seguimiento clínico para instituciones de salud en Colombia. Aborda el problema de las más de **4.4 millones de PQRD** registradas entre 2018–2022, donde la demora en citas especializadas fue la queja más frecuente.

La plataforma cuenta con **tres módulos diferenciados** según el rol del usuario:

| Rol                         | Funcionalidad principal                                                    |
| --------------------------- | -------------------------------------------------------------------------- |
| 👤**Paciente**        | Agendar, reprogramar y cancelar citas. Recibir recordatorios automáticos. |
| 🩺**Médico**         | Ver agenda diaria, historial de pacientes y generar remisiones.            |
| ⚙️**Administrador** | Monitorear métricas de calidad, tiempos de espera y PQRD.                 |

---

## 🚀 Cómo ejecutarlo

### Opción 1 — Abrir directamente

1. Clona el repositorio:

bash

```bash
git clone https://github.com/TU_USUARIO/saluddigital.git
cd saluddigital
```

2. Abre `index.html` en tu navegador.

### Opción 2 — Con Live Server (recomendado)

1. Instala la extensión **Live Server** en VS Code.
2. Haz clic derecho en `index.html` →  **"Open with Live Server"** .
3. La app se abrirá en `http://127.0.0.1:5500`.

---

## 📁 Estructura del proyecto

```
saluddigital/
├── index.html                  ← Login / entrada principal
├── dashboard-paciente.html     ← Panel del paciente
├── agendar-cita.html           ← Flujo de agendamiento
├── mis-citas.html              ← Listado de citas
├── dashboard-medico.html       ← Panel del médico
├── dashboard-admin.html        ← Panel administrativo + analítica
├── assets/
│   ├── icons/
│   └── images/
├── css/
│   ├── variables.css           ← Sistema de colores y tipografía
│   ├── components.css          ← Componentes reutilizables
│   └── styles.css              ← Estilos globales
├── docs/
│   ├── project_scope.md        ← Alcance y funcionalidades
│   ├── design_system.md        ← Paleta, tipografía y componentes
│   └── tech_stack.md           ← Tecnologías por fase
├── .gitignore
└── README.md
```

---

## 🎨 Stack tecnológico

* **Fase 1 (actual):** HTML5 semántico · CSS3 con variables · Git/GitHub
* **Fase 2:** JavaScript ES6+ · LocalStorage
* **Fase 3:** React 18 · React Router · Recharts
* **Fase 4:** Django REST · PostgreSQL · JWT · WhatsApp Business API

---

## 📄 Documentación

Toda la documentación del proyecto para contexto de IA se encuentra en la carpeta `/docs`:

* `project_scope.md` — Qué construimos y para quién.
* `design_system.md` — Cómo se ve la interfaz.
* `tech_stack.md` — Con qué tecnologías y en qué fases.

---

## 👩‍💻 Autor

Proyecto desarrollado como parte del Diplomado de Desarrollo Fullstack.

**[Heidy Ruiz Serna]** · [heruse22@gmail.com]
