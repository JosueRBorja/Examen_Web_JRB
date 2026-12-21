# Fake Store · Tienda y API de productos

`python` · `fastapi` · `sqlmodel` · `html` · `ecommerce`

> Compara los datos del catálogo que presenta la tienda con los campos de producto de la API.

[Ejecutar en local](#ejecutar-en-local) · [Datos de demostración](#datos-de-demostración) · [Organización](#organización) · [Verificar el flujo](#verificar-el-flujo)

Prototipo de tienda con una interfaz HTML y una API **FastAPI + SQLModel + SQLite**. Incluye recursos para productos, categorías, usuarios y comentarios.

## Ejecutar en local

Desde la raíz, con Python 3.10 o posterior:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Abre [la documentación de la API](http://127.0.0.1:8000/docs). En otra terminal:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Visita [Examen.html](http://127.0.0.1:5500/Examen.html). La interfaz consulta `http://localhost:8000/api/products/`.

## Datos de demostración

La aplicación crea las tablas de `store.db` al iniciar. El archivo generado no se distribuye: una instalación nueva comienza sin registros.

Desde Swagger, crea primero una categoría en `POST /api/categories/`:

```json
{"name": "Accesorios", "slug": "accesorios-demo", "image": "Logo.jpg"}
```

Usa su identificador en `POST /api/products/`:

```json
{"title": "Producto Demo", "slug": "producto-demo", "price": 25, "description": "Artículo ficticio para probar el catálogo", "images": "1.jpg", "category_id": 1}
```

Sustituye `category_id` si tu categoría tiene otro identificador. Recarga la interfaz para consultar los productos.

## Organización

- `Examen.html`: catálogo y petición HTTP.
- `main.py`: aplicación, CORS y registro de rutas.
- `routers/`: productos, categorías, usuarios y comentarios.
- `schemas/`: datos de entrada.
- `models.py` y `db.py`: entidades y sesiones SQLite.
- Imágenes numeradas y `Logo.jpg`: recursos del catálogo.

## Verificar el flujo

Crea una categoría y un producto; consulta el catálogo desde la interfaz. Actualiza el producto desde Swagger y recarga la página. Reinicia el backend y comprueba que el registro sigue disponible en la misma base local.

## Limitaciones

Es un prototipo de aprendizaje. El acceso compara contraseñas sin hash y no establece un sistema completo de autorización; las respuestas de usuarios requieren revisión antes de un uso real. Utiliza exclusivamente cuentas y datos ficticios y mantenlo en localhost. No implementa pagos reales ni pedidos de comercio electrónico completos.
