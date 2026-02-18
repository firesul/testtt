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

<!-- Diagrama visual generado en dbdiagram.io -->
![Diagrama Entidad-Relación](images/Diagrama%20en%20blanco.png)

> **Nota:** Si la imagen no carga, puedes ver el diagrama interactivo en [dbdiagram.io](https://dbdiagram.io/d).

### Leyenda de cardinalidades

| Relación | Cardinalidad | Significado |
|----------|:------------:|-------------|
| `SERVIDOR` → `USUARIO` | **1:N** | Un servidor tiene N usuarios |
| `SERVIDOR` → `MODERADOR` | **1:N** | Un servidor tiene N moderadores |
| `SERVIDOR` → `CONFIG_AUTO_MODERACION` | **1:N** | Un servidor tiene N configuraciones |
| `USUARIO` → `MODERADOR` | **1:N** | Un usuario puede ser moderador en N servidores |
| `MODERADOR` → `ADVERTENCIA` | **1:N** | Un moderador emite N advertencias |
| `MODERADOR` → `HISTORIAL` | **1:N** | Un moderador realiza N acciones |
| `USUARIO` → `ADVERTENCIA` | **1:N** | Un usuario recibe N advertencias |
| `USUARIO` → `BANEO` | **1:N** | Un usuario recibe N baneos |
| `USUARIO` → `HISTORIAL` | **1:N** | Un usuario genera N registros |

> **¿Cómo leer las relaciones?**
>
> `USUARIO ||--o{ ADVERTENCIA` → Relación **1:N** — *"Un usuario puede tener **N** advertencias, pero cada advertencia pertenece a **1** solo usuario"*.
>
> `MODERADOR ||--o{ BANEO` → Relación **1:N** — *"Un moderador puede ejecutar **N** baneos, pero cada baneo fue ejecutado por **1** solo moderador"*.

```mermaid
erDiagram
    SERVIDOR ||--o{ USUARIO : "tiene"
    SERVIDOR ||--o{ MODERADOR : "tiene"
    SERVIDOR ||--o{ CONFIG_AUTO_MODERACION : "tiene"
    USUARIO ||--o{ MODERADOR : "es"
    USUARIO ||--o{ ADVERTENCIA : "recibe"
    USUARIO ||--o{ BANEO : "recibe"
    USUARIO ||--o{ HISTORIAL : "genera"
    MODERADOR ||--o{ ADVERTENCIA : "emite"
    MODERADOR ||--o{ HISTORIAL : "realiza"
    MODERADOR ||--o{ BANEO : "ejecuta"

    SERVIDOR {
        INTEGER server_id PK
        VARCHAR(100) server_name "NOT NULL"
        DATE created_date "NOT NULL"
        INTEGER owner_id "NOT NULL"
    }

    USUARIO {
        INTEGER user_id PK
        VARCHAR(50) username "NOT NULL"
        VARCHAR(10) discriminator "NOT NULL"
        DATE join_date "NOT NULL"
        INTEGER total_points
    }

    MODERADOR {
        INTEGER moderator_id PK
        INTEGER user_id FK
        INTEGER server_id FK
        VARCHAR(50) role "NOT NULL"
        VARCHAR(255) permissions "NOT NULL"
    }

    ADVERTENCIA {
        INTEGER warning_id PK
        INTEGER user_id FK
        INTEGER server_id FK
        INTEGER moderator_id FK
        VARCHAR(255) reason "NOT NULL"
        INTEGER points "NOT NULL"
        TIMESTAMP created_at "NOT NULL"
    }

    HISTORIAL {
        INTEGER log_id PK
        INTEGER user_id FK
        INTEGER server_id FK
        INTEGER moderator_id FK
        VARCHAR(50) action_type "NOT NULL"
        VARCHAR(255) description "NOT NULL"
        TIMESTAMP timestamp "NOT NULL"
    }

    BANEO {
        INTEGER ban_id PK
        INTEGER user_id FK
        INTEGER server_id FK
        INTEGER moderator_id FK
        VARCHAR(20) ban_type "NOT NULL"
        VARCHAR(255) reason "NOT NULL"
        DATE start_date "NOT NULL"
        DATE expiration_date "NOT NULL"
        BOOLEAN is_active "NOT NULL"
    }

    CONFIG_AUTO_MODERACION {
        INTEGER config_id PK
        INTEGER server_id FK
        VARCHAR(255) banned_words
        INTEGER max_mentions
        BOOLEAN block_invites
        BOOLEAN flood_protection_enabled
        INTEGER flood_time_window
        INTEGER flood_message_limit
    }
```

### Resumen de relaciones

| Relación | Cardinalidad | Descripción |
|----------|:------------:|-------------|
| `SERVIDOR` → `USUARIO` | **1:N** | Un servidor contiene N usuarios |
| `SERVIDOR` → `MODERADOR` | **1:N** | Un servidor tiene N moderadores |
| `SERVIDOR` → `CONFIG_AUTO_MODERACION` | **1:N** | Un servidor tiene N reglas de configuración |
| `USUARIO` → `MODERADOR` | **1:N** | Un usuario puede ser moderador en N servidores |
| `MODERADOR` → `ADVERTENCIA` | **1:N** | Un moderador emite N advertencias |
| `MODERADOR` → `BANEO` | **1:N** | Un moderador ejecuta N baneos |
| `MODERADOR` → `HISTORIAL` | **1:N** | Un moderador realiza N acciones |
| `USUARIO` → `ADVERTENCIA` | **1:N** | Un usuario recibe N advertencias |
| `USUARIO` → `BANEO` | **1:N** | Un usuario recibe N baneos |
| `USUARIO` → `HISTORIAL` | **1:N** | Un usuario genera N entradas en el historial |

---

## 5. Diagrama E-R en UML (Diagrama de Clases)

Representación orientada a objetos del sistema de moderación, mostrando las clases con sus atributos, métodos y relaciones.

### Leyenda de relaciones UML

| Notación | Significado |
|----------|-------------|
| `"1" --> "N"` | **Asociación 1:N** — un objeto se relaciona con muchos otros |
| `..>` | **Dependencia** — una clase usa o depende de otra |

> **¿Cómo leer las relaciones?**
>
> `Usuario "1" --> "N" Advertencia` → Relación **1:N** — *"Un usuario **recibe** N advertencias"*.
>
> `Moderador "1" --> "N" Baneo` → Relación **1:N** — *"Un moderador **ejecuta** N baneos"*.

```mermaid
classDiagram
    class Servidor {
        +Integer serverId
        +String serverName
        +Date createdDate
        +Integer ownerId
        +getUsuarios() List~Usuario~
        +getConfig() List~ConfigAutoModeracion~
    }

    class Usuario {
        +Integer userId
        +String username
        +String discriminator
        +Date joinDate
        +Integer totalPoints
        +addPoints(amount)
        +removePoints(amount)
        +getHistorial() List~Historial~
    }

    class Moderador {
        +Integer moderatorId
        +Integer userId
        +Integer serverId
        +String role
        +String permissions
        +emitirAdvertencia(Usuario target, String reason)
        +ejecutarBaneo(Usuario target, String reason, String type)
    }

    class Advertencia {
        +Integer warningId
        +Integer userId
        +Integer serverId
        +Integer moderatorId
        +String reason
        +Integer points
        +Date createdAt
        +isValid() Boolean
    }

    class Historial {
        +Integer logId
        +Integer userId
        +Integer serverId
        +Integer moderatorId
        +String actionType
        +String description
        +Date timestamp
        +format() String
    }

    class Baneo {
        +Integer banId
        +Integer userId
        +Integer serverId
        +Integer moderatorId
        +String banType
        +String reason
        +Date startDate
        +Date expirationDate
        +Boolean isActive
        +isExpired() Boolean
        +revoke()
    }

    class ConfigAutoModeracion {
        +Integer configId
        +Integer serverId
        +String bannedWords
        +Integer maxMentions
        +Boolean blockInvites
        +Boolean floodProtectionEnabled
        +Integer floodTimeWindow
        +Integer floodMessageLimit
        +toggle()
        +updateRules()
    }

    Servidor "1" --> "N" Usuario : tiene
    Servidor "1" --> "N" Moderador : tiene
    Servidor "1" --> "N" ConfigAutoModeracion : tiene
    Usuario "1" --> "N" Moderador : es
    Usuario "1" --> "N" Advertencia : recibe
    Usuario "1" --> "N" Baneo : recibe
    Usuario "1" --> "N" Historial : genera
    Moderador "1" --> "N" Advertencia : emite
    Moderador "1" --> "N" Baneo : ejecuta
    Moderador "1" --> "N" Historial : realiza
```

### Diferencias entre el diagrama E-R y el diagrama UML

| Aspecto | Diagrama E-R (Sección 4) | Diagrama UML (Sección 5) |
|---------|--------------------------|--------------------------|
| **Enfoque** | Estructura de la base de datos | Diseño orientado a objetos |
| **Muestra** | Tablas, columnas, tipos de datos, claves | Clases, atributos, métodos |
| **Cardinalidad** | `\|\|--o{` (notación Crow's foot) | `"1" --> "N"` (notación clásica 1:N) |
| **Uso** | Implementar la base de datos (SQL) | Diseñar la lógica del código |


