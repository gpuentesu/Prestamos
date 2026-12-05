![CI](https://github.com/gpuentesu/Prestamos-67/actions/workflows/ci.yml/badge.svg)

# Prestamos-67

Laboratorios 6 y 7 de Ingenieria de Software II: pruebas unitarias, TDD, dobles de prueba,
pruebas de integracion, cobertura y CI/CD con GitHub Actions sobre el dominio de prestamo de equipos.

## Stack

| Pieza | Herramienta | Uso |
|---|---|---|
| Framework de pruebas | pytest 9.2 | Ejecuta las pruebas y muestra cuales pasan y cuales fallan |
| Libreria de dobles | unittest.mock (biblioteca estandar) | Mocks con `create_autospec` y verificacion de llamadas |
| Cliente HTTP con JSON | httpx 0.28 | Cliente del adaptador `DisponibilidadEquiposHttp` y `response.json()` |
| Servidor HTTP de prueba | pytest-httpserver 1.2 | Servidor HTTP real en localhost para las pruebas de integracion |
| Cobertura | coverage.py con pytest-cov 7.1 | Reporte en terminal y en HTML |
| CI/CD | GitHub Actions | Pipeline de pruebas, construccion y releases |

## Estructura

```
domain/   reglas del negocio y contratos (sin red ni base de datos)
data/     adaptadores hacia afuera (cliente HTTP)
tests/    pruebas unitarias y de integracion
```

## Comandos (Windows, PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Todas las pruebas con cobertura (el mismo comando que ejecuta el pipeline).
# Falla si la cobertura de lineas baja del 80 %. Deja los reportes en reportes/
pytest
start reportes\\cobertura\\index.html

# Construir el paquete (.whl y .tar.gz en dist/)
pip install build
python -m build
```

## Integracion y entrega continua

- `.github/workflows/ci.yml`: en cada push a `main` y en cada pull request ejecuta las pruebas.
- La rama `main` esta protegida: los cambios entran por pull request con el check de pruebas en verde.
- Los reportes de pruebas y cobertura se publican como artefacto `reportes`.
- El job `test` corre en Python 3.12 y 3.13; el job `build` publica el paquete como artefacto `aplicacion`.
- `.github/workflows/release.yml`: al subir una etiqueta `v*` prueba, construye y publica la release.
