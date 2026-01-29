# Auth Service API (.NET 8)

Servicio de autenticación construido con **ASP.NET Core .NET 8** siguiendo **Clean Architecture**, enfocado en buenas prácticas backend, seguridad y escalabilidad.

Este proyecto demuestra cómo implementar autenticación moderna usando **JWT**, **Refresh Tokens**, roles y manejo global de errores, con código listo para producción.

---

## Tecnologías utilizadas

- .NET 8
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- JWT (JSON Web Tokens)
- Refresh Tokens persistidos
- BCrypt (hashing de contraseñas)
- FluentValidation
- Swagger / OpenAPI

---

## Arquitectura

El proyecto sigue **Clean Architecture**, separando responsabilidades en capas:

- **Auth.API**
  - Controllers
  - Configuración
  - Middlewares
  - Swagger

- **Auth.Application**
  - DTOs
  - Interfaces (contratos)
  - Validaciones

- **Auth.Domain**
  - Entidades
  - Enums
  - Reglas de negocio

- **Auth.Infrastructure**
  - Entity Framework Core
  - DbContext
  - Implementaciones de servicios
  - Persistencia de datos

Esta arquitectura permite:
- bajo acoplamiento
- alta mantenibilidad
- facilidad para testing y escalabilidad

---

## Funcionalidades principales

### Autenticación
- Registro de usuarios
- Login con validación de credenciales
- Contraseñas hasheadas con BCrypt

### Tokens
- JWT con:
  - claims
  - roles
  - expiración
- Refresh tokens:
  - persistidos en base de datos
  - asociados al usuario
  - con expiración
  - revocables
  - rotativos (anti replay attack)

### Seguridad
- Endpoints protegidos con `[Authorize]`
- Autorización por roles `[Authorize(Roles = "Admin")]`
- Logout real mediante revocación de refresh tokens
- Manejo global de errores con middleware

---

## Endpoints principales

### Públicos
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/refresh`
- `POST /api/auth/logout`

### Protegidos
- `GET /api/users/me`
- `GET /api/admin/secret` (solo rol Admin)

---

## Configuración 

### appsettings.json

```json
"Jwt": {
  "Key": "ESTE_ES_UN_SECRET_KEY_SUPER_LARGO_CAMBIALO",
  "Issuer": "AuthService",
  "Audience": "AuthServiceUsers",
  "ExpiresInMinutes": 60
}
```
**Nota:** En producción, estos valores deben almacenarse en variables de entorno.

---

## Base de datos

El proyecto utiliza **Entity Framework Core** con **SQL Server** para la persistencia de datos.

### Migraciones 

Desde la **Package Manager Console** de Visual Studio:

```powershell
Add-Migration InitialCreate
Update-Database
```

Esto crea las tablas necesarias para:

**Usuarios**
**Refresh Tokens**
**Historial de migraciones de EF Core**

---

## Ejecución

1. **Clonar el repositorio**
2. **Configurar la cadena de conexión** en `appsettings.json`
3. **Ejecutar las migraciones** desde la consola
4. **Ejecutar el proyecto**
5. **Probar los endpoints** desde Swagger

---

## Objetivo del proyecto

Este proyecto fue creado para demostrar:

**Diseño backend profesional**
**Arquitectura limpia**
**Autenticación moderna y segura**
**Buenas prácticas en .NET**
**Código entendible y mantenible**

---

## Autor

**Desarrollado por Daniel Salcedo**
*Ingeniero en Ciencias Computacionales*

---

## Notas finales

Este **Auth Service** puede integrarse fácilmente con:

**Microservicios**
**APIs externas**
**API Gateways**
**Sistemas frontend** (Angular, React, mobile)
