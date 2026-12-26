<div align="center">
  <img src="docs/assets/logo_frater_christ.svg" alt="Logo de FraterChrist" width="180" />

  # FraterChrist (Pre-MVP Demo)

  **Demo pública full-stack construida desde primeros principios.**

  ![Etapa](https://img.shields.io/badge/Etapa-Pre--MVP_Demo-334155?style=flat-square&labelColor=0F172A)
  ![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-334155?style=flat-square&labelColor=0F172A)

  <br />

  ![HTML5](https://img.shields.io/badge/HTML5-0F172A?style=flat-square&logo=html5&logoColor=38BDF8)
  ![CSS3](https://img.shields.io/badge/CSS3-0F172A?style=flat-square&logo=css&logoColor=38BDF8)
  ![JavaScript](https://img.shields.io/badge/JavaScript-0F172A?style=flat-square&logo=javascript&logoColor=38BDF8)
  ![React](https://img.shields.io/badge/React-0F172A?style=flat-square&logo=react&logoColor=38BDF8)
  ![Node.js](https://img.shields.io/badge/Node.js-0F172A?style=flat-square&logo=nodedotjs&logoColor=38BDF8)
  ![Express](https://img.shields.io/badge/Express-0F172A?style=flat-square&logo=express&logoColor=38BDF8)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-0F172A?style=flat-square&logo=postgresql&logoColor=38BDF8)
  ![Docker](https://img.shields.io/badge/Docker-0F172A?style=flat-square&logo=docker&logoColor=38BDF8)
</div>

Este repositorio es una **demostración parcial pública** de mi proyecto personal. El producto completo y su hoja de ruta estratégica se mantienen en privado. Aquí construyo cada capa sin cajas negras (sin ORMs ni BaaS) para demostrar dominio real de fundamentos y respaldar mi perfil como aprendiz **SENA ADSO**.

## Alcance de la demo

- **Feed básico:** listado y publicación de contenido.
- **Registro de usuarios y perfiles:** autenticación con JWT y perfil de usuario.

## Stack y arquitectura

| Capa | Tecnología | Rol |
| :--- | :--- | :--- |
| **Interfaz** | HTML5, CSS3, JS moderno → React | Estructura semántica, tokens nativos y UI modular |
| **API** | Node.js + Express | Arquitectura por capas (`routes → controllers → services → repositories`) |
| **Base de datos** | PostgreSQL 16 (`pg` nativo) | Esquema relacional, índices y SQL parametrizado (`$1, $2`) |
| **Seguridad** | `argon2`/`bcrypt` + JWT + RBAC | Hash de contraseñas y control de acceso por rol |
| **Entorno local** | Docker Compose | Ejecución reproducible (`db`, `api`, `frontend`) |

```mermaid
flowchart LR
    UI["Frontend (HTML5/CSS3 -> React)"] -->|JSON + JWT| API["Express API"]
    API --> MW["Auth / RBAC"] --> C["Controllers"] --> S["Services"] --> R["Repositories (SQL)"] --> DB[("PostgreSQL 16")]
```

## Releases semanales (rebanadas verticales)

Cada cierre semanal entrega un incremento vertical probado en Docker, fusionado por Pull Request a `main` y etiquetado como Release:

| Release | Fecha | Rebanada vertical | Estado |
| :--- | :--- | :--- | :--- |
| `v0.1-premvp` | 27 dic 2026 | Cimientos del repo, tokens CSS y barra de navegación demo | En curso |
| `v0.2-premvp` | 2 ene 2027 | Feed en BD (`schema.sql`, `seed.sql`, tabla `posts`, diagrama ER) | Pendiente |
| `v0.3-premvp` | 9 ene 2027 | Feed + API (`GET/POST /api/posts`, `pg` parametrizado `$1, $2`) | Pendiente |
| `v0.4-premvp` | 16 ene 2027 | Auth real (`users`/`profiles`, `bcrypt`/`argon2`, JWT y middleware) | Pendiente |
| `v0.5-premvp` | 23 ene 2027 | Perfiles conectados a PostgreSQL y publicaciones propias | Pendiente |
| `v0.6-premvp` | 30 ene 2027 | Migración de shell, Auth, Feed y Perfil a React | Pendiente |
| `v0.7-premvp` | 6 feb 2027 | Pulido de demo pública (estados `loading`/`empty`/`error` y paginación) | Pendiente |
| `v0.8-premvp` | 13–20 feb 2027 | Docker Compose completo, pruebas de integración, GIF y vitrina SENA | Pendiente |

## Definición de terminado (DoD)

- **Reproducibilidad:** clonar, copiar `.env.example` a `.env` y levantar todo sin rutas locales.
- **Seguridad básica:** cero credenciales en Git, cero SQL concatenado y cero HTML sin sanitizar en el DOM.
- **Alcance protegido:** solo se publica la demo parcial y se mantiene el aviso de autoría y transparencia de IA.

## Inicio rápido

```bash
git clone https://github.com/IsaacToDv/FraterChrist-pre-mvp.git
cd FraterChrist-pre-mvp
cp .env.example .env
docker compose up --build
```

## Transparencia de IA y autoría

La idea original, el diseño y la autoría de **FraterChrist** pertenecen exclusivamente a **Isaac Daniel Torrenegra Cantillo**. El uso de IA en este repositorio se limita a:

- **Aprendizaje:** explicaciones, tutoría técnica y revisión de código.
- **Tareas repetitivas:** esqueletos iniciales (*boilerplate*) y formato de documentación.

Cada decisión técnica y línea integrada es verificada por el autor.

## Licencia

Distribuido bajo [GPL-3.0](LICENSE).
