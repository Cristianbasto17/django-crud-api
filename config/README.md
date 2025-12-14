# API REST Django - Productos

API CRUD para gestión de productos.

## Instalación
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Endpoints
- GET /api/productos/ - Listar todos
- POST /api/productos/ - Crear
- GET /api/productos/1/ - Ver uno
- PUT /api/productos/1/ - Actualizar
- DELETE /api/productos/1/ - Eliminar