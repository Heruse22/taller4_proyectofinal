# Sistema de Diseño: SaludDigital

## Filosofía Visual

La interfaz sigue un enfoque  **"Confianza + Claridad"** : colores médicos institucionales combinados con una tipografía limpia y componentes accesibles. El diseño prioriza la legibilidad y la reducción de fricción en tareas críticas como el agendamiento de citas.

---

## Paleta de Colores

### Colores Principales por Rol

| Variable           | Hex         | Uso                                                                                   |
| ------------------ | ----------- | ------------------------------------------------------------------------------------- |
| `--color-teal`   | `#0F9B8E` | Color principal del módulo**Paciente**— botones, encabezados, badges activos. |
| `--color-navy`   | `#1B2B5E` | Color principal del módulo**Médico**— encabezados, textos de peso.           |
| `--color-orange` | `#DD6B20` | Color principal del módulo**Administrador**— alertas, KPIs de atención.      |

### Colores de Estado

| Variable            | Hex         | Uso                                     |
| ------------------- | ----------- | --------------------------------------- |
| `--color-success` | `#38A169` | Citas confirmadas, métricas positivas. |
| `--color-warning` | `#DD6B20` | Citas pendientes, alertas moderadas.    |
| `--color-danger`  | `#E53E3E` | Cancelaciones, errores, PQRD críticas. |
| `--color-info`    | `#D69E2E` | Alertas informativas del sistema.       |

### Colores de Interfaz

| Variable               | Hex         | Uso                                                 |
| ---------------------- | ----------- | --------------------------------------------------- |
| `--color-bg`         | `#F4F7FB` | Fondo general de la aplicación.                    |
| `--color-white`      | `#FFFFFF` | Fondo de tarjetas y paneles.                        |
| `--color-gray-1`     | `#F0F3F8` | Fondos de inputs y elementos secundarios.           |
| `--color-gray-2`     | `#D0D8E8` | Bordes y divisores.                                 |
| `--color-gray-3`     | `#8A97B0` | Textos de placeholder y etiquetas.                  |
| `--color-gray-4`     | `#4A5568` | Texto de cuerpo secundario.                         |
| `--color-teal-light` | `#E6F7F5` | Fondos de tarjetas informativas (módulo paciente). |

---

## Tipografía

* **Fuente Principal:** `'Segoe UI'`, con fallback a `system-ui, sans-serif`.
* **Encabezados (H1–H2):** `font-weight: 800`, color `--color-navy`.
* **Subtítulos (H3–H4):** `font-weight: 700`, color `--color-navy`.
* **Texto de cuerpo:** `font-weight: 400`, `font-size: 14px`, color `--color-gray-4`.
* **Etiquetas (labels):** `font-size: 11px`, `font-weight: 700`, `text-transform: uppercase`, `letter-spacing: 0.8px`, color `--color-gray-3`.
* **Badges y chips:** `font-size: 11px`, `font-weight: 700`.

---

## Componentes UI

### Botones

```css
/* Botón primario */
.btn-primary {
  background-color: var(--color-teal);
  color: #ffffff;
  border: none;
  border-radius: 10px;
  padding: 11px 22px;
  font-weight: 700;
  font-size: 14px;
  cursor: pointer;
  width: 100%;
  letter-spacing: 0.3px;
}

/* Botón outline */
.btn-outline {
  background-color: transparent;
  color: var(--color-teal);
  border: 1.5px solid var(--color-teal);
  border-radius: 10px;
  padding: 11px 22px;
  font-weight: 700;
}

/* Botón de peligro */
.btn-danger {
  background-color: var(--color-danger);
  color: #ffffff;
}
```

### Tarjetas (Cards)

```css
.card {
  background: var(--color-white);
  border-radius: 14px;
  padding: 16px;
  box-shadow: 0 2px 8px rgba(27, 43, 94, 0.07);
  margin-bottom: 12px;
}
```

### Badges de estado

```css
.badge {
  font-size: 11px;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 20px;
  letter-spacing: 0.3px;
  /* El color se aplica con clase modificadora: .badge--success, .badge--warning, etc. */
}
```

### Inputs

```css
.input {
  background: var(--color-gray-1);
  border: 1.5px solid var(--color-gray-2);
  border-radius: 10px;
  padding: 10px 14px;
  font-size: 13px;
  width: 100%;
  color: var(--color-gray-4);
  margin-bottom: 10px;
}

.input:focus {
  border-color: var(--color-teal);
  outline: none;
}
```

---

## Espaciado y Layout

* Sistema de grilla de  **8px** : los márgenes y paddings deben ser múltiplos de 8 (8, 16, 24, 32px).
* **Ancho máximo de pantalla móvil simulada:** 380px (Mobile First).
* **Border-radius estándar:** 14px para tarjetas, 10px para botones e inputs, 20px para badges.

---

## Iconografía

* Se usan **emojis nativos** en la Fase 1 para evitar dependencias externas.
* En fases futuras se integrará la librería **Lucide React** para iconos vectoriales consistentes.

---

## Accesibilidad

* Contraste mínimo texto/fondo: **4.5:1** (estándar WCAG AA).
* Todos los inputs deben tener etiqueta `<label>` asociada.
* Los botones deben tener texto descriptivo (no solo iconos).
* El tamaño mínimo de área táctil en móvil:  **44x44px** .
