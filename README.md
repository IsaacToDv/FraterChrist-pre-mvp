<div align="center">
  <img src="docs/assets/logo_frater_christ.svg" alt="Logo de FraterChrist" width="180" />

  # FraterChrist (Pre-MVP Demo)

  **Demostración técnica de arquitectura web full-stack construida desde primeros principios.**

  ![Etapa](https://img.shields.io/badge/Etapa-Pre--MVP%20Demo-0F172A?style=flat-square)
  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
  ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
  ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat-square&logo=postgresql&logoColor=white)
  ![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)
  ![React](https://img.shields.io/badge/React-TypeScript-2563EB?style=flat-square&logo=react&logoColor=white)
  ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
  ![Licencia](https://img.shields.io/badge/Licencia-GPL--3.0-blue?style=flat-square)
</div>

> Este repositorio contiene una **demostración pública parcial (Pre-MVP)** de mi proyecto personal de red social cristiana. El alcance completo, las funcionalidades definitivas y la visión de producto se mantienen en privado. Elegí un stack sin cajas negras para demostrar aprendizaje empírico y respaldar mi perfil como aprendiz **SENA ADSO**.

## Alcance de esta demo pública

Esta versión demuestra únicamente el núcleo técnico base:

- **Feed de demostración:** listado y publicación básica de contenido.
- **Autenticación y perfiles:** registro, inicio de sesión con JWT y perfil básico.
- **Módulo de estudio (demo):** vista simplificada para practicar estado, validación y consultas relacionales.

## Stack técnico del Pre-MVP

Para dominar los fundamentos antes de usar abstracciones avanzadas, esta demo implementa cada capa de forma explícita:

| Capa | Implementación en esta demo |
| :--- | :--- |
| **Interfaz base** | HTML5 semántico, CSS3 (tokens nativos Swiss/Bento) y JS moderno |
| **Frontend interactivo** | Migración progresiva de Vanilla JS → **React + TypeScript** |
| **Backend / API** | Node.js + Express por capas (`routes → controllers → services → repositories`) |
| **Base de datos** | PostgreSQL 16 puro (`schema.sql`, `JOIN`s, índices) con driver nativo `pg` |
| **Autenticación** | Hash manual (`argon2`/`bcrypt`) + JWT firmados + middleware RBAC |
| **Entorno local** | Docker Compose (`db`, `api`, `frontend`) |

## Arquitectura del Pre-MVP

```mermaid
flowchart LR
    Client["Frontend (HTML5/CSS3 -> React + TS)"] -->|JSON + JWT| API["Express REST API"]
    API --> Auth["Auth Middleware"]
    Auth --> Ctrl["Controllers"]
    Ctrl --> Svc["Services (Lógica de negocio)"]
    Svc --> Repo["Repositories (SQL parametrizado)"]
    Repo -->|pg Pool| DB[("PostgreSQL 16")]
```

## Estructura del repositorio

```text
FraterChrist-pre-mvp/
├── .github/
│   └── pull_request_template.md
├── database/
│   ├── schema.sql
│   ├── seed.sql
│   └── queries/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── repositories/
│   │   └── app.js
│   ├── tests/
│   └── package.json
├── frontend/
│   ├── index.html
│   ├── css/
│   │   ├── tokens.css
│   │   ├── layout.css
│   │   └── components.css
│   └── js/
├── docs/
│   ├── architecture.md
│   ├── api-contracts.md
│   └── assets/
│       └── banner.svg
├── .env.example
├── .gitignore
├── docker-compose.yml
├── CHANGELOG.md
└── README.md
```

## Inicio rápido (local con Docker)

```bash
git clone https://github.com/IsaacToDv/FraterChrist-pre-mvp.git
cd FraterChrist-pre-mvp
cp .env.example .env
docker compose up --build
```

## Hoja de ruta de la demo

- `v0.1-premvp`: HTML5 semántico, tokens CSS Swiss/Bento y estructura base.
- `v0.2-premvp`: App Shell responsivo y esquema relacional PostgreSQL.
- `v0.3-premvp`: Interactividad DOM y renderizado seguro contra XSS.
- `v0.4-premvp`: API REST en Express por capas + driver `pg` nativo.
- `v0.5-premvp`: Registro/login con hash, JWT y rutas protegidas.
- `v0.6-premvp`: Migración del frontend a React + TypeScript.
- `v0.7-premvp`: Feed demo con `JOIN`s en SQL y paginación.
- `v0.8-premvp`: Vista demo de estudio/lectura con persistencia en PostgreSQL.
- `v0.9-premvp`: Dockerización completa, pruebas de integración y cierre de la demo.

## Transparencia de IA y autoría

La **idea original**, la visión, el diseño de producto y la autoría de **FraterChrist** pertenecen exclusivamente a **Isaac Daniel Torrenegra Cantillo**.

El uso de inteligencia artificial en este repositorio se limita estrictamente a:

- **Aprendizaje:** explicaciones, desglose de conceptos, tutoría técnica y revisión de código.
- **Tareas repetitivas:** esqueletos iniciales (*scaffolding*), *boilerplate* y formato de documentación.

Todas las decisiones técnicas, la lógica de negocio, el modelado de datos y la comprensión de cada línea subida permanecen bajo control y verificación directa del autor.

## Licencia

Distribuido bajo la [Licencia GPL-3.0](LICENSE).
