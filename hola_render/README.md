# Hola Render

Proyecto de ejemplo con Flask, estructurado con carpetas `views` y
`controllers`, listo para desplegarse en [Render](https://render.com).

## Estructura

```
hola_render/
├── views/
│   └── index.html
├── controllers/
│   └── index.py
├── app.py
├── .gitignore
├── requirements.txt
├── runtime.txt
├── README.md
└── LICENSE
```

## Ejecutar en local

```bash
python -m venv venv
source venv/bin/activate   # En Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Luego abre `http://127.0.0.1:5000` en tu navegador.

## Desplegar en Render

1. Sube el proyecto a un repositorio de GitHub.
2. En Render, crea un nuevo **Web Service** y conéctalo a tu repo.
3. Configura:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`
4. Render tomará automáticamente la versión de Python indicada en
   `runtime.txt`.

## Licencia

Este proyecto está bajo la licencia MIT. Ver el archivo `LICENSE`.
