# Little Lemon API

API REST para el menú y las reservas de un restaurante ficticio, hecha con Django REST Framework. Es el proyecto final de un curso de desarrollo backend.

## Qué incluye

- Menú: crear, consultar, modificar y eliminar platos
- Reservas: crear, consultar, modificar y eliminar
- Registro de usuarios y autenticación por token con Djoser
- SQLite por defecto y MySQL opcional

## Cómo ejecutarlo

Necesitas Python 3.8 a 3.12.

```bash
git clone https://github.com/Degomezm/Little-Lemon.git
cd Little-Lemon
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd littlelemon
python manage.py migrate
python manage.py runserver
```

Abre http://127.0.0.1:8000/restaurant/

## Pruebas

```bash
python manage.py test
```

Hay dos pruebas: el texto de un plato y el listado del menú con un usuario autenticado.

## Endpoints

| Ruta | Métodos | Requiere token |
|---|---|---|
| `/restaurant/` | GET | No |
| `/restaurant/menu/` | GET, POST | Sí |
| `/restaurant/menu/<id>` | GET, PUT, PATCH, DELETE | Sí |
| `/restaurant/booking/` | GET, POST | Sí |
| `/restaurant/booking/<id>/` | GET, PUT, PATCH, DELETE | Sí |
| `/auth/users/` | POST | No |
| `/auth-token/token/login/` | POST | No |

### Ejemplo

Registra un usuario y pide un token con `username` y `password`:

```bash
curl -X POST http://127.0.0.1:8000/auth/users/ -d "username=demo&password=TU_CLAVE"
curl -X POST http://127.0.0.1:8000/auth-token/token/login/ -d "username=demo&password=TU_CLAVE"
```

Usa el token en las demás peticiones:

```bash
curl http://127.0.0.1:8000/restaurant/menu/ -H "Authorization: Token TU_TOKEN"
```

## Configuración

Sin configuración, el proyecto usa SQLite en modo de desarrollo. Las variables disponibles están en `.env.example`.

Para usar MySQL, crea la base de datos e instala el proyecto con `pipenv install`, que incluye `mysqlclient` y carga el archivo `.env` automáticamente.

## Limitaciones

- Cualquier usuario autenticado puede modificar el menú y todas las reservas; no hay roles.
- No valida cupos, horarios ni reservas duplicadas.
- Está pensado para ejecución local, no para producción.
