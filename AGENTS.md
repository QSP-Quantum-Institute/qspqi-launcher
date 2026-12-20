# QSPQI Launcher — agentes

Monorepo del QSP Quantum Institute. Dos Vite apps, sin paquetes compartidos, sin cross-imports.

| Path | Repo | Rol |
|------|------|-----|
| `qspqi-web-main/` | portal | Landing + iframe `/hioxx` |
| `qspqi-web-hioxx/` | calculadora | Captura + módulos de cálculo |

## Olas

0. Este launcher (AGENTS, env, compose).
1. PRODUCT + DESIGN en cada submodule.
2. HIOXX S1–S2 (pitagórico). Otros tipos = Próximamente.
3. Landing (ver `docs/superpowers/plans/2026-12-20-qspqi-wave3-landing.md`).

## Dónde leer

| Qué | Dónde |
|-----|--------|
| Diseño aprobado | `docs/superpowers/specs/2026-12-20-qspqi-waves-design.md` |
| Plan olas 0–2 | `docs/superpowers/plans/2026-12-20-qspqi-wave0-2.md` |
| Producto HIOXX | `qspqi-web-hioxx/docs/PRODUCT.md` |
| Producto landing | `qspqi-web-main/docs/PRODUCT.md` |
| Docker | `docs/MONOREPO.md` |

## Reglas

- No imports entre submodules.
- Specs de negocio en el submodule dueño.
- Paleta QSP duplicada a propósito.
- `docker-compose up` desde la raíz.
- HIOXX solo en el iframe del portal (JWT). Despliegue: merge a `main` → GitHub Pages.