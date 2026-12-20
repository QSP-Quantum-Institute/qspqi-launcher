# Monorepo QSPQI Launcher

## Estructura

```
qspqi-launcher/
├── qspqi-web-main/     # Submodule — portal principal
├── qspqi-web-hioxx/    # Submodule — calculadora HIOXX
├── docker-compose.yml  # Dev orchestration
├── .env.template       # Environment variables template
├── .gitmodules         # Submodule configuration
└── AGENTS.md           # Agent entry point
```

## Git Submodules

Cada submodule es un repositorio independiente en GitHub (QSP-Quantum-Institute org):

- `qspqi-web-main` → branch `dev`
- `qspqi-web-hioxx` → branch `dev`

### Comandos útiles

```bash
git submodule update --init --recursive  # Clonar submodules
git submodule update --remote             # Actualizar a latest
```

## Docker Compose

Servicios de desarrollo:

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| qspqi-web-main | 5173 | Portal principal |
| qspqi-web-hioxx | 5174 | Calculadora HIOXX |

Variables en `.env.template` (copiar a `.env` y ajustar si hace falta):

| Variable | Default |
|----------|---------|
| `QSPQI_WEB_MAIN_PORT` | `5173` |
| `QSPQI_WEB_HIOXX_PORT` | `5174` |
| `QSPQI_WEB_MAIN_VITE_HIOXX_URL` | `http://localhost:5174` |
| `QSPQI_HIOXX_JWT_SECRET` | `dev-only-not-for-production` |
| `QSPQI_ALLOWED_PARENT_ORIGIN` | `http://localhost:5173` |

## Integración main ↔ hioxx

```
qspqi-web-main (/hioxx route)
  └── iframe → VITE_HIOXX_URL (qspqi-web-hioxx)
```

HIOXX corre como SPA independiente. Las rutas internas de hioxx (`/`, `/resumen`, `/calculo`, `/calculo/:type`) funcionan dentro del iframe.

El portal firma un JWT HS256 (5 min) y lo envía por `postMessage`. HIOXX verifica iss/aud/exp/origen del padre y `window.parent !== window`. Visita directa a HIOXX: pantalla en blanco.

## Producción (GitHub Pages)

Cada app despliega sola al hacer merge a `main`:

- Portal: https://qsp-quantum-institute.github.io/qspqi-web-main/
- HIOXX: https://qsp-quantum-institute.github.io/qspqi-web-hioxx/

Secretos/variables (Actions, nunca en git): `HIOXX_JWT_SECRET` (el mismo en ambos repos), `VITE_HIOXX_URL` (portal), `VITE_ALLOWED_PARENT_ORIGIN` (HIOXX). Detalle en el README de cada app. Pages → Source = GitHub Actions.