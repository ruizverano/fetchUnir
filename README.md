# Dashboard de gestión financiera con Docker

Aplicación financiera de tres capas desarrollada con:
- React.js en la capa de presentación
- Node.js + Express en la capa de lógica
- SQLite como base de datos

## Arquitectura

- `frontend`: interfaz web para gestionar ingresos y gastos
- `backend`: API REST con lógica de negocio y persistencia
- `db`: contenedor auxiliar para mantener el fichero SQLite de forma persistente

## Requisitos

- Docker
- Docker Compose

## Ejecución rápida

```bash
docker compose up --build -d
```

Una vez levantados los servicios:

- Frontend: http://localhost:3000
- Backend: http://localhost:5000
- API health: http://localhost:5000/api/health

## Estructura principal

```text
.
├── backend/
│   ├── data/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   ├── index.html
│   └── vite.config.js
├── docker-compose.yml
├── README.md
└── .gitignore
```

## Funcionalidad

- Registro de movimientos de tipo ingreso y gasto
- Visualización del balance total
- Cálculo automático de ingresos, gastos y saldo
- Persistencia en SQLite
- Contenedorización completa y reutilizable
