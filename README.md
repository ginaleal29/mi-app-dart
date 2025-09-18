# Software de Gestión para Consultorio Dental

Quiero que un agente (Codex) me ayude a generar **desde cero** un sistema web para la administración de pacientes dentales.  
Debe ser un proyecto listo para ejecutarse en Windows (PowerShell) y fácil de escalar.

---

## Objetivo
Contar con un **expediente clínico y administrativo digital** que permita a odontólogos registrar, consultar y dar seguimiento a la información de cada paciente, junto con las gestiones de pagos, citas y reportes.

---

## Estructura y tecnología sugerida
- **Backend**: Node.js + Express + SQLite (base de datos portable y simple).
- **Frontend**: HTML/CSS/JavaScript (interfaz inicial sin frameworks).
- **Carpetas principales**:
  - `/api` → rutas y controladores (pacientes, citas, pagos, usuarios, reportes).
  - `/web` → vistas y scripts de la aplicación.
  - `/db` → migraciones y seeds.
- Scripts en `package.json`:  
  - `npm run dev` (modo desarrollo con nodemon)  
  - `npm start` (producción)  
  - `npm test` (pruebas)

---

## Módulos iniciales

### 1. Registro de pacientes
Datos básicos que se puedan ir ampliando después, tomando como guía estos rubros:

- **Identificación**: nombre, edad, fecha de nacimiento, sexo, CURP/ID, fotografía opcional.  
- **Contacto**: teléfono, correo, dirección, contacto de emergencia.  
- **Antecedentes médicos**: enfermedades sistémicas, medicación, alergias, antecedentes quirúrgicos, hábitos.  
- **Antecedentes odontológicos**: última visita, tratamientos previos, experiencias previas, hábitos de higiene.  

*(Codex puede crear el esquema de base de datos y las rutas necesarias para guardar y editar estos datos.)*

### 2. Motivo de consulta y exploración clínica
- Motivo principal, síntomas.
- Exploración clínica básica: odontograma, estado de piezas, encías y oclusión.
- Posibilidad de adjuntar radiografías, fotos o modelos digitales (archivo o URL).

### 3. Plan de tratamiento y seguimiento
- Diagnóstico y prioridad.
- Procedimientos propuestos, cronograma de citas, costos estimados.
- Evolución y notas de cada cita, medicamentos recetados.

### 4. Pagos y administración
- Cotizaciones, pagos realizados y pendientes.
- Planes de financiamiento (por ejemplo, brackets en mensualidades).
- Facturación básica (RFC, CFDI en México).

### 5. Citas y agenda
- Alta, edición y recordatorio de citas (ejemplo: correo, WhatsApp, SMS futuro).

---

## Requerimientos iniciales
- Autenticación de usuarios (roles: administrador/odontólogo, recepcionista).
- Panel de control con métricas clave: número de pacientes, citas del día, pagos pendientes.
- API REST documentada (Swagger u OpenAPI opcional).

---

## Entregables que Codex debe incluir en el primer Pull Request
1. Estructura base del proyecto con las carpetas descritas.
2. Migraciones y seeds mínimos para iniciar la base de datos.
3. Vistas web básicas para alta y consulta de pacientes.
4. Documentación en el README con pasos para instalar y correr en Windows:
   - `npm install`
   - `npm run dev`
5. Pruebas iniciales (por ejemplo, creación y lectura de pacientes).

---

## Nota para Codex
Si se necesitan supuestos (nombres de tablas, campos opcionales), el agente puede proponerlos en el Pull Request inicial.  
El objetivo es que el proyecto quede **listo para arrancar y escalar** en futuras iteraciones.

---
