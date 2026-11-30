# Estructura del proyecto

Este documento describe la estructura del repositorio y explica brevemente el propósito de cada carpeta y archivo principal. El repositorio es un monorepo con un backend en Python (FastAPI) y un frontend en React + TypeScript, además de configuraciones para Docker y CI.

---

## Árbol de archivos (resumido)

```
p02_ci_tests_build/
  .github/
    workflows/
      ci.yml
  .gitignore
  README.md
  docker-compose.yaml
  backend/
    Dockerfile
    README.md
    requirements.txt
    main.py
    app/
      __init__.py
      core/
        __init__.py
        config.py
        logger.py
        middleware.py
        security.py
      routers/
        __init__.py
        auth_router.py
        calculadora_router.py
        health_router.py
      schemas/
        __init__.py
        auth.py
        calculadora.py
      services/
        __init__.py
        calculadora_service.py
    tests/
      __init__.py
      conftest.py
      test_auth.py
      test_calculadora.py
      test_cors.py
      test_health.py
  frontend/
    Dockerfile
    README.md
    nginx.conf.template
    package.json
    tsconfig.json
    public/
      index.html
    src/
      App.tsx
      index.tsx
      services/
        api.ts
      components/
        Display.tsx
        Historial.tsx
        NumberPad.tsx
        OperationPad.tsx
        StatusBar.tsx
      hooks/
        index.ts
        useAuth.ts
        useCalculadora.ts
      types/
        index.ts
```

---

## Explicación por carpetas y archivos principales

### Raíz

- `docker-compose.yaml`: orquesta los servicios (backend y frontend) para desarrollo y CI. El flujo de CI usa `docker compose build` y `docker compose run --rm backend pytest`.
- `.github/workflows/ci.yml`: configuración de GitHub Actions. Se ejecuta en cada pull request hacia `main`; construye los contenedores y ejecuta las pruebas del backend.
- `README.md`: documentación general del proyecto.

### Backend (`backend/`)

API REST escrita con FastAPI.

- `main.py`: punto de entrada de la aplicación. Configura `root_path` en `/api` (por eso las rutas y la documentación se sirven bajo `/api`), `docs_url` y `redoc_url`, el `CORSMiddleware`, un `LoggingMiddleware` y el ciclo de vida de la aplicación.
- `requirements.txt`: dependencias del backend (FastAPI, uvicorn, pydantic, python-jose, python-multipart) y de pruebas (pytest, httpx).
- `app/core/`: código compartido y configuración.
  - `config.py`: variables de configuración (por ejemplo `CORS_ORIGINS`).
  - `logger.py`: configuración del logger.
  - `middleware.py`: middlewares personalizados.
  - `security.py`: utilidades de seguridad y autenticación (JWT).
- `app/routers/`: endpoints de FastAPI (`health_router.py`, `auth_router.py`, `calculadora_router.py`).
- `app/schemas/`: modelos Pydantic para validar peticiones y respuestas.
- `app/services/`: lógica de negocio separada (`calculadora_service.py`).
- `tests/`: pruebas automatizadas con `pytest` y `httpx`.

### Frontend (`frontend/`)

Aplicación React + TypeScript.

- `package.json`: dependencias y scripts (`start`, `build`, `test`).
- `src/components/`: componentes visuales (Display, NumberPad, OperationPad, StatusBar, Historial).
- `src/hooks/`: hooks personalizados (`useAuth`, `useCalculadora`) que concentran el estado y la lógica.
- `src/services/api.ts`: cliente centralizado para las llamadas al API.
- `src/types/`: definiciones de tipos de TypeScript.
- `nginx.conf.template`: plantilla de configuración de nginx (sirve los archivos estáticos y funciona como proxy reverso hacia el backend).
- `Dockerfile`: imagen del frontend (build multi-stage con Node y nginx).

---

## Cómo ejecutar (resumen rápido)

Con Docker Compose (recomendado para reproducibilidad), desde la raíz del repositorio:

```bash
docker compose build
docker compose up -d
# Para ejecutar las pruebas del backend (igual que en CI)
docker compose run --rm backend pytest
```
