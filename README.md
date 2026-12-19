# TimeUp

Aplicación web para organizar calendarios, eventos y tareas en grupos, desarrollada como Trabajo de Fin de Grado del ciclo superior de Desarrollo de Aplicaciones Web (DAW).

## Mi rol en el proyecto

Me encargué de desarrollar toda la documentación y el back-end:

- API en PHP con respuestas JSON.
- Arquitectura organizada en controladores y modelos.
- Autenticación con sesiones y contraseñas hasheadas verificadas con `password_verify`.
- Conexión a MySQL mediante PDO.
- Diseño del esquema de base de datos.
- Reglas de negocio para grupos, roles, invitaciones, eventos y tareas.

## Funcionalidades

- Registro e inicio de sesión.
- Grupos compartidos con roles de administrador, editor y miembro.
- Invitaciones a grupos mediante token, con fecha de expiración y límite de usos.
- Calendarios pertenecientes a grupos.
- Eventos con repetición diaria, semanal, mensual o anual.
- Excepciones para cancelar una ocurrencia concreta de un evento recurrente.
- Tareas asociadas a calendarios y asignables a varios usuarios.
- Triggers SQL para impedir que un grupo se quede sin administrador o supere el máximo de administradores.

## Tecnologías

- PHP
- MySQL
- SQL
- HTML
- CSS
- JavaScript

## Estructura del proyecto

```text
proyecto-raiz/
├── api/
│   ├── Controllers/
│   ├── Core/
│   ├── Models/
│   └── index.php
├── config/
├── docs/
├── public/
└── sql/
```

## Base de datos

El esquema incluye usuarios, grupos, membresías con roles, calendarios, eventos, excepciones de eventos recurrentes, tareas, asignaciones e invitaciones.

Los archivos SQL están en `proyecto-raiz/sql/`:

- `esquema.sql`
- `timeup_datos_prueba.sql`
- `triggers-insert.sql`
- `triggers-comments.sql`

## Puesta en marcha

1. Crear una base de datos MySQL.
2. Importar el esquema y, si se desea, los datos de prueba.
3. Copiar `proyecto-raiz/config/config.example.php` como `proyecto-raiz/config/config.php` y completar la conexión con los datos de tu entorno local. El archivo `config.php` está ignorado por Git para no publicar credenciales reales.
4. Servir `proyecto-raiz/public/` con un servidor compatible con PHP.
