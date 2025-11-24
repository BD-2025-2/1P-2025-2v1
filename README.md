# Examen de Primer Parcial - Base de Datos - Tercer Nivel B

**Sistema de Gestión de Consultas Médicas**

## 📋 Descripción del Proyecto

Este examen consiste en aplicar ingeniería inversa a partir de una interfaz web de registro de pacientes, doctores, reservas y un conjunto de dashboards gerenciales. El objetivo es que diseñes y construyas una base de datos que respalde completamente la lógica visual del sistema, aplicando modelado relacional, scripts SQL (DDL y DML) y consultas avanzadas para reportes.

---

## 🚀 Inicio Rápido

### 📥 Clonar el Proyecto

```bash
# Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>

# Navegar a la carpeta del proyecto v1
cd EXAMENES/1P/v1
```

### 🌐 Abrir el Proyecto

**Opción 1: Doble clic (Recomendado)**
- Simplemente abre el archivo `index.html` con tu navegador web favorito

**Opción 2: Desde la terminal**
```bash
# En macOS
open index.html

# En Windows
start index.html

# En Linux
xdg-open index.html
```

**Opción 3: Con Live Server (VS Code)**
```bash
# Instalar Live Server extension en VS Code
# Luego hacer clic derecho en index.html > "Open with Live Server"
```

### 🎮 Navegación del Sistema

Una vez abierto el `index.html`:
1. Verás un **menú lateral (sidebar)** con todas las opciones
2. La sección **Módulos CRUD** contiene los formularios de registro
3. La sección **Reportes** contiene los dashboards analíticos
4. Haz clic en cualquier opción para explorar el sistema

### 📂 Estructura de Archivos

```
v1/
├── index.html          # Página principal con navegación
├── assets/
│   └── styles.css      # Estilos del sistema
├── pacientes.html      # CRUD de pacientes
├── doctores.html       # CRUD de doctores
├── especialidades.html # CRUD de especialidades
├── tipo-consulta.html  # CRUD de tipos de consulta
├── reservas.html       # CRUD de reservas
└── reports/            # Carpeta de reportes
    ├── dashboard.html
    ├── saturacion.html
    ├── pacientes-vip.html
    ├── evaluacion-ajustada.html
    └── ingresos.html
```

---

## 🎯 Objetivos

- Modelar correctamente entidades y relaciones desde el sistema visual.
- Traducir la interfaz web a un diagrama ER consistente.
- Implementar el modelo relacional con `CREATE TABLE`, PK/FK y restricciones.
- Desarrollar operaciones CRUD completas con `INSERT`, `UPDATE`, `DELETE` y `SELECT`.
- Construir consultas avanzadas (con `JOIN`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, `AVG`, `CASE`) que respalden los gráficos del dashboard.
- Documentar y estructurar adecuadamente la entrega.

---

## 🛠 Instrucciones para trabajar con el examen

### 💻 1. Herramientas necesarias

Asegúrate de contar con las siguientes herramientas:

- PostgreSQL 13+
- pgAdmin, DBeaver o consola `psql`
- (Opcional) Visual Studio Code o cualquier editor SQL

### 📝 Importante

- Todo tu desarrollo debe ejecutarse sobre **PostgreSQL**, sin dependencias externas.
- Si usas herramientas gráficas como pgAdmin o DBeaver, asegúrate de entregar solo el **script SQL** final.
- Tu script debe correr de **inicio a fin sin errores**.

---

## 🖼️ Interfaz Visual del Sistema

En esta carpeta encontrarás archivos HTML que representan el sistema sobre el cual debes desarrollar la base de datos.

### 📋 Módulos de Registro (CRUD)

- `pacientes.html`
- `doctores.html`
- `especialidades.html`
- `tipo-consulta.html`
- `reservas.html`

A partir de estos formularios y listados deberás identificar:

- Entidades principales (mínimo 5).
- Atributos clave (PK, candidatos a ser únicos, obligatorios, etc.).
- Relaciones entre entidades (1:N, N:M si consideras necesario).
- Posibles restricciones de integridad (dominios, estados, referencias).

### 📊 Módulos de Reportes (Dashboard)

En la carpeta `reports/` encontrarás:

- `dashboard.html` – Eficiencia porcentual de doctores en el mes.
- `saturacion.html` – Saturación de especialidades por franja horaria.
- `pacientes-vip.html` – Pacientes con mayor número de reservas en los últimos 120 días.
- `evaluacion-ajustada.html` – Evaluación promedio ajustada por dificultad de especialidad.
- `ingresos.html` – Ingresos estimados por doctor en el último trimestre.

> A partir de estos gráficos deberás deducir las consultas SQL necesarias para generarlos, incluyendo los `JOIN`, filtros, agrupamientos y condiciones en `HAVING` que correspondan.

---

## ⚙️ Requisitos Técnicos

### 1. Modelo Relacional

- Diseñar un modelo relacional con **mínimo 5 entidades** (por ejemplo: Paciente, Doctor, Especialidad, TipoConsulta, Reserva).
- Incluir:
  - Atributos con tipos de datos adecuados.
  - Llaves primarias y foráneas.
  - Restricciones (`NOT NULL`, `UNIQUE`, `CHECK`, etc.).
  - Relaciones 1:N (y N:M si las justificas).

### 2. Script DDL y DML

- Crear las tablas con `CREATE TABLE`.
- Implementar restricciones y relaciones.
- Incluir **operaciones CRUD** de ejemplo:
  - `INSERT` para poblar las tablas con datos coherentes.
  - `UPDATE` y `DELETE` (o desactivación lógica) para al menos 2 entidades.
  - `SELECT` que demuestren consultas básicas sobre las tablas.

### 3. Consultas para Reportes (Dashboard)

Debes crear consultas (o vistas, si lo consideras conveniente) que representen los siguientes reportes:

| Gráfico                                   | Requerimientos técnicos sugeridos                          |
|-------------------------------------------|------------------------------------------------------------|
| Eficiencia de doctores                    | `JOIN`, `COUNT()`, `CASE`, `GROUP BY`, `HAVING`, `ORDER`   |
| Saturación por especialidad y franja      | `JOIN`, `SUM()`, `CASE`, `GROUP BY`                        |
| Pacientes VIP (últimos 120 días)          | `JOIN`, `COUNT()`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| Evaluación promedio ajustada              | `JOIN` múltiples, `AVG()`, `CASE`, `GROUP BY`              |
| Ingresos estimados por doctor             | `JOIN`, `SUM()`, `CASE`, filtros por fecha (`WHERE`)       |

Se evaluará especialmente el uso correcto de:

- `JOIN` múltiples.
- `GROUP BY` y `HAVING`.
- Funciones de agregación (`COUNT`, `SUM`, `AVG`).
- Expresiones condicionales con `CASE`.

---

## 📦 Entregables

1. **Script SQL único** con:
   - Creación de tablas, relaciones y restricciones.
   - Inserción de datos de prueba.
   - Consultas (o vistas) que soporten cada uno de los 5 reportes.

2. **Archivo PDF o Markdown** con:
   - Diagrama ER (digital o escaneado, pero legible).
   - Breve explicación de las entidades y relaciones.
   - Consultas utilizadas para generar cada gráfico del dashboard.

---

## 📊 Rúbrica de Evaluación

| Criterio                                         | Ponderación |
|--------------------------------------------------|-------------|
| Modelo relacional y restricciones                | 30%         |
| Coherencia entre modelo y pantallas (HTML)       | 20%         |
| Calidad y corrección de los scripts DDL/DML      | 15%         |
| Consultas avanzadas para reportes (JOIN, HAVING) | 25%         |
| Claridad de documentación (ER + explicación)     | 10%         |

---

## 📝 Reglas

- Trabajo individual.
- No se permite reutilizar proyectos de exámenes anteriores.
- Puedes consultar documentación oficial, pero **debes entender y poder explicar tu solución**.
- Se valorará la claridad, la lógica y la consistencia entre:
  - Pantallas HTML,
  - Diagrama ER,
  - Modelo relacional,
  - Consultas SQL.

