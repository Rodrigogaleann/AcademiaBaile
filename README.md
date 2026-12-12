<img width="1376" height="768" alt="Gemini_Generated_Image_9hfc4s9hfc4s9hfc" src="https://github.com/user-attachments/assets/85a1a4a1-3b60-4e29-bfe6-5e430d9ba599" />


# 💃 Academia de Baile — Plataforma Web & Panel Administrativo

Aplicación web full-stack diseñada para una academia de baile, combinando una **landing page dinámica** orientada a la conversión de nuevos alumnos con un **panel de administración completo** para la gestión operativa diaria del estudio.

---

## ✨ Funcionalidades Principales

### 🌐 Sitio Público (Landing & Catálogo)
* **Diseño responsive y moderno:** interfaz adaptada a escritorio y dispositivos móviles con animaciones suaves y navegación fluida.
* **Catálogo dinámico de estilos y horarios:** información actualizada directamente desde la base de datos.
* **Tarifario e inscripción directa:** consulta de aranceles y flujo de contacto rápido integrado con **WhatsApp**.

### 🛠️ Panel Administrativo
* **Gestión de alumnos:** alta, edición, consulta y seguimiento de inscriptos.
* **Control de pagos:** filtros por estado de pago para llevar el control mensual de cuotas al día.
* **Documentación médica:** carga y descarga de certificados de apto médico por alumno.
* **Administración de contenidos:** actualización en tiempo real de estilos de baile, horarios y tarifario sin tocar código.

---

## 🔐 Arquitectura y Seguridad

Dado que la aplicación consume servicios directamente desde el frontend, la seguridad de los datos se implementó a nivel de motor de base de datos:

* **Autenticación de usuarios (Supabase Auth):** acceso restringido al panel administrativo mediante credenciales verificadas.
* **Row Level Security (RLS):** políticas de seguridad a nivel de fila en PostgreSQL. El público solo tiene permisos de lectura (`SELECT`) sobre los datos públicos (estilos, horarios, tarifas), mientras que las operaciones de escritura (`INSERT`, `UPDATE`, `DELETE`) y el acceso a datos sensibles de alumnos están bloqueados para cualquier usuario no autenticado, evitando manipulaciones desde las DevTools del navegador.

---

## 🧰 Stack Tecnológico

* **Frontend:** HTML5, CSS3, JavaScript (Vanilla JS)
* **Backend & Base de Datos:** Supabase (PostgreSQL, Auth, Storage)
* **Seguridad:** Row Level Security (RLS)
* **Entorno de desarrollo:** Visual Studio Code + Claude Code

---

## 🚀 Cómo ejecutar el proyecto en local

1. Cloná el repositorio:
   ```bash
   git clone [https://github.com/RodrigoGaleann/AcademiaBaile.git](https://github.com/RodrigoGaleann/AcademiaBaile.git)

2. Configurá tus credenciales de Supabase (SUPABASE_URL y SUPABASE_ANON_KEY) en el archivo de configuración correspondiente.

3. Abrí el proyecto con Live Server en VS Code o levantalo en un servidor estático local.

👨‍💻 Autor
Desarrollado por Rodrigo Galeano — Técnico Universitario en Programación (UTN).

📫 Conectemos en LinkedIn www.linkedin.com/in/rodrigo-nicolas-galeano
