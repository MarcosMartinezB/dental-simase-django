# 🦷 Clínica Dental SIMASE — Full-Stack Management System (Django + MySQL)

<p align="center">
  <a href="#español">🇪🇸 Español</a> •
  <a href="#english">🇬🇧 English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-5.0.14-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/ReportLab-PDF_Reports-D32F2F?style=for-the-badge" alt="ReportLab" />
</p>

---

<a id="español"></a>
## 🇪🇸 Español

### Resumen del Proyecto
Sistema integral de gestión para una clínica odontológica desarrollado con **Python**, **Django 5.0.14** y **MySQL**. Centraliza la operación administrativa y clínica mediante una arquitectura modular de 6 aplicaciones Django, control de acceso basado en roles (RBAC), auditoría de acciones, generación de reportes en PDF (`ReportLab`) y configuración segura mediante variables de entorno (`python-dotenv`).

### Módulos y Funcionalidades Principales

| Módulo (App Django) | Responsabilidad |
|---|---|
| **`usuarios`** | Autenticación, gestión de usuarios, control de acceso basado en roles y menús contextuales. |
| **`fichas`** | Admisión de pacientes y administración de fichas clínicas. |
| **`citas`** | Agenda odontológica, programación de atenciones y catálogo de tipos de atención (*fixtures*). |
| **`inventario`** | Control de insumos clínicos y administración de stock. |
| **`pagos`** | Registro y seguimiento de pagos de atenciones. |
| **`administracion`** | Panel exclusivo de administración, auditoría de registros y exportación de reportes en **PDF** (`ReportLab`). |

### Diagrama de Clases
![Diagrama de Clases - Clínica Dental SIMASE](./diagrama_clases_dental_simase.png)

### Stack Tecnológico
- **Backend:** Python 3.x, Django `5.0.14` (arquitectura MVT).
- **Base de Datos:** MySQL (`mysqlclient==2.3.0`, `utf8mb4`, `STRICT_TRANS_TABLES`).
- **Reportes y Multimedia:** `reportlab==5.0.1`, `pillow==12.3.0`.
- **Seguridad y Configuración:** contraseñas hasheadas de Django, RBAC y `python-dotenv==1.2.3`.

### Instalación y Ejecución Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/MarcosMartinezB/Dental-Simase-Ing-Software.git
   cd Dental-Simase-Ing-Software
   ```
2. **Crear y activar entorno virtual:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # Linux / macOS:
   source venv/bin/activate
   ```
3. **Instalar dependencias:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configurar variables de entorno:**
   Copia `.env.example` a `.env` y completa tus credenciales de MySQL y `SECRET_KEY`:
   ```bash
   cp .env.example .env
   ```
5. **Aplicar migraciones y levantar el servidor:**
   ```bash
   python manage.py migrate
   python manage.py loaddata citas/fixtures/tipos_atencion.json
   python manage.py runserver
   ```

---

<a id="english"></a>
## 🇬🇧 English

### Project Overview
Comprehensive dental clinic management web application built with **Python**, **Django 5.0.14**, and **MySQL**. It centralizes clinical and administrative workflows across 6 modular Django apps, featuring role-based access control (RBAC), system-wide activity auditing, **PDF report generation** (`ReportLab`), and environment-based configuration (`python-dotenv`).

### Core Modules

| Module (Django App) | Responsibility |
|---|---|
| **`usuarios`** | Authentication, user administration, role-based access control, and dynamic context menus. |
| **`fichas`** | Patient onboarding and clinical record management. |
| **`citas`** | Dental appointment scheduling and attention-type catalog (*fixtures*). |
| **`inventario`** | Clinical supply tracking and stock control. |
| **`pagos`** | Payment recording and billing tracking. |
| **`administracion`** | Admin dashboard, activity audit logs, and **PDF** reporting via `ReportLab`. |

### Tech Stack
- **Backend:** Python 3.x, Django `5.0.14` (MVT architecture).
- **Database:** MySQL (`mysqlclient==2.3.0`, `utf8mb4`, `STRICT_TRANS_TABLES`).
- **Reporting & Media:** `reportlab==5.0.1`, `pillow==12.3.0`.
- **Security & Config:** Django password hashing, RBAC, and `python-dotenv==1.2.3`.

### Local Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MarcosMartinezB/Dental-Simase-Ing-Software.git
   cd Dental-Simase-Ing-Software
   ```
2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # Linux / macOS:
   source venv/bin/activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Configure environment variables:**
   Copy `.env.example` to `.env` and fill in your `SECRET_KEY` and MySQL credentials.
5. **Run migrations and start the server:**
   ```bash
   python manage.py migrate
   python manage.py loaddata citas/fixtures/tipos_atencion.json
   python manage.py runserver
   ```

---

### Autor / Author
**Marcos Sebastián Martínez Bravo** — Analista Programador | Data Analytics & Backend Development  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcos-martinez-098955271/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MarcosMartinezB)
