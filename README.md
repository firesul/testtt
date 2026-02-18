# Discord Moderation Bot

Un bot de moderación avanzada para Discord, diseñado para mantener servidores seguros y bien organizados mediante automatización y registros detallados.

---

## 1. Título

**Advanced Discord Moderator**

---

## 2. Descripción

Este bot proporciona un conjunto robusto de herramientas de moderación, incluyendo sistemas de advertencias, baneos temporales y permanentes, y un registro de historial completo. Su objetivo es automatizar tareas repetitivas de gestión de comunidad y asegurar un ambiente justo y libre de spam o toxicidad.

**Funcionalidades principales:**

- **Sistema de advertencias (Warnings):** Cada advertencia se almacena con un ID único, el moderador responsable, la razón y el peso en puntos.
- **Baneos (Bans):** Soporte para baneos temporales (*temp-bans*) y permanentes, con verificación automática de expiración.
- **Historial (Logs):** Un registro inmutable de todas las acciones tomadas contra un usuario.
- **Sistema de puntos:** Escalado automático de castigos según la acumulación de infracciones.
- **Auto-moderación configurable:** Filtros de palabras, límites de menciones, detección de invitaciones y protección contra flood.

---

## 3. Motivación

La gestión de grandes comunidades en Discord requiere herramientas que vayan más allá de las funciones básicas de moderación manual. La motivación principal de este proyecto es:

- **Automatizar** la detección de comportamientos indeseados.
- **Mantener un historial persistente** de las acciones de los usuarios para tomar decisiones informadas.
- **Ofrecer transparencia** a través de logs detallados y accesibles.
- **Proveer un sistema justo** mediante puntos y advertencias graduadas.

---

## 4. Diagrama Entidad-Relación (E-R)

Representación del modelo relacional de la base de datos con sus entidades, atributos y relaciones.

### Leyenda de cardinalidades

| Símbolo | Significado | Ejemplo |
|---------|-------------|---------|
| `\|\|` | **Exactamente uno** (1) | Un usuario pertenece a exactamente un servidor |
| `o{` | **Cero o muchos** (0..N) | Un usuario puede tener cero o muchas advertencias |
| `\|{` | **Uno o muchos** (1..N) | Un servidor tiene uno o muchos usuarios |

> **¿Cómo leer las relaciones?**
>
> `users ||--o{ warnings` se lee: *"Un usuario puede tener **cero o muchas** advertencias, pero cada advertencia pertenece a **exactamente un** usuario"*.
>
> `guilds ||--o{ users` se lee: *"Un servidor puede tener **cero o muchos** usuarios registrados, pero cada usuario registrado pertenece a **exactamente un** servidor"*.

```mermaid
erDiagram
    guilds ||--o{ users : "contiene"
    users ||--o{ warnings : "recibe"
    users ||--o{ bans : "recibe"
    users ||--o{ logs : "genera"

    guilds {
        BIGINT id PK "Discord Snowflake del servidor"
        VARCHAR(100) name "Nombre del servidor"
        JSONB settings "Configuración de auto-moderación"
    }

    users {
        BIGINT id PK "Discord Snowflake del usuario"
        BIGINT guild_id FK "Servidor al que pertenece"
        VARCHAR(32) username "Nombre de usuario"
        INT points "Puntos de infracción acumulados"
        TIMESTAMP joined_at "Fecha de ingreso"
    }

    warnings {
        SERIAL id PK "ID autoincremental"
        BIGINT user_id FK "Usuario que recibe la advertencia"
        BIGINT moderator_id "Moderador que la emitió"
        TEXT reason "Razón de la advertencia"
        INT points "Puntos que suma esta infracción"
        TIMESTAMP created_at "Fecha de creación"
    }

    bans {
        SERIAL id PK "ID autoincremental"
        BIGINT user_id FK "Usuario baneado"
        BIGINT moderator_id "Moderador que lo baneó"
        TEXT reason "Razón del baneo"
        TIMESTAMP expires_at "Fecha de expiración (NULL si permanente)"
        BOOLEAN active "Si el baneo sigue activo"
    }

    logs {
        SERIAL id PK "ID autoincremental"
        BIGINT user_id FK "Usuario asociado"
        VARCHAR(50) action_type "Tipo de acción (warn, ban, kick, etc.)"
        JSONB details "Detalles adicionales en formato JSON"
        TIMESTAMP timestamp "Fecha y hora del evento"
    }
```

### Resumen de relaciones

| Relación | Cardinalidad | Descripción |
|----------|-------------|-------------|
| `guilds` → `users` | 1 a muchos (0..N) | Un servidor puede tener muchos usuarios registrados |
| `users` → `warnings` | 1 a muchos (0..N) | Un usuario puede recibir muchas advertencias |
| `users` → `bans` | 1 a muchos (0..N) | Un usuario puede tener muchos baneos |
| `users` → `logs` | 1 a muchos (0..N) | Un usuario puede generar muchos registros de actividad |

---

## 5. Diagrama E-R en UML (Diagrama de Clases)

Representación orientada a objetos del sistema de moderación, mostrando las clases con sus atributos, métodos y relaciones.

### Leyenda de relaciones UML

| Símbolo | Significado |
|---------|-------------|
| `"1" --> "*"` | **Asociación:** un objeto se relaciona con muchos otros (1 a muchos) |
| `..>` | **Dependencia:** una clase usa o depende de otra |

> **¿Cómo leer las relaciones?**
>
> `User "1" --> "*" Warning` se lee: *"Un usuario **tiene** muchas advertencias"*. El `1` indica que cada advertencia pertenece a un solo usuario, y el `*` (asterisco) indica que un usuario puede tener cualquier cantidad de advertencias (0, 1, 2, ..., N).
>
> `ModerationSystem ..> User` se lee: *"El sistema de moderación **depende de / gestiona** usuarios"*.

```mermaid
classDiagram
    class User {
        +String id
        +String username
        +Integer points
        +Date joinedAt
        +addPoints(amount)
        +removePoints(amount)
        +getHistory() List~Log~
    }

    class Warning {
        +Integer id
        +String userId
        +String moderatorId
        +String reason
        +Integer points
        +Date createdAt
        +isValid() Boolean
    }

    class Ban {
        +Integer id
        +String userId
        +String moderatorId
        +String reason
        +Date expiresAt
        +Boolean active
        +revoke()
    }

    class Log {
        +Integer id
        +String userId
        +String actionType
        +String details
        +Date timestamp
        +format() String
    }

    class ModerationSystem {
        +warn(User target, String reason)
        +ban(User target, String reason, Date duration)
        +kick(User target, String reason)
        +getLogs(User target) List~Log~
    }

    User "1" --> "*" Warning : tiene
    User "1" --> "*" Ban : tiene
    User "1" --> "*" Log : genera
    ModerationSystem ..> User : gestiona
    ModerationSystem ..> Warning : crea
    ModerationSystem ..> Ban : crea
```

### Diferencias entre el diagrama E-R y el diagrama UML

| Aspecto | Diagrama E-R (Sección 4) | Diagrama UML (Sección 5) |
|---------|--------------------------|--------------------------|
| **Enfoque** | Estructura de la base de datos | Diseño orientado a objetos |
| **Muestra** | Tablas, columnas, tipos de datos, claves | Clases, atributos, métodos |
| **Cardinalidad** | `\|\|--o{` (notación Crow's foot) | `"1" --> "*"` (notación UML) |
| **Uso** | Implementar la base de datos (SQL) | Diseñar la lógica del código |
