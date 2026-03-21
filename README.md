# 🏠 Home-About Project

Un proyecto web simple construido con **Django** que presenta dos páginas principales: una página de inicio (Home) y una página de información (About).

## 📋 Descripción

Este proyecto es una aplicación web básica de Django que demuestra la creación de páginas estáticas utilizando el framework de Django. Incluye:

- **Página de Inicio (Home)**: Una página de bienvenida con contenido introductorio.
- **Página de Información (About)**: Una página que proporciona detalles sobre el proyecto o la organización.

El proyecto utiliza el sistema de plantillas de Django para renderizar el contenido HTML de manera dinámica.

## 🚀 Instalación y Configuración

### Prerrequisitos

- Python 3.8 o superior
- pip (gestor de paquetes de Python)

### Pasos de Instalación

1. **Clona o descarga el proyecto**:
   ```bash
   git clone <url-del-repositorio>
   cd home-about
   ```

2. **Instala las dependencias**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configura la base de datos**:
   ```bash
   python manage.py migrate
   ```

4. **Ejecuta el servidor de desarrollo**:
   ```bash
   python manage.py runserver
   ```

5. **Accede a la aplicación**:
   - Página de Inicio: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
   - Página About: [http://127.0.0.1:8000/about/](http://127.0.0.1:8000/about/)

## 📁 Estructura del Proyecto

```
home-about/
├── db.sqlite3                    # Base de datos SQLite
├── manage.py                     # Script de gestión de Django
├── requirements.txt              # Dependencias del proyecto
├── base_project/                 # Configuración principal de Django
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── pages/                        # Aplicación Django para las páginas
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   ├── views.py
│   └── migrations/
│       └── __init__.py
└── templates/                    # Plantillas HTML
    ├── home.html
    └── about.html
```

## 🛠️ Tecnologías Utilizadas

- **Django**: Framework web de Python para el desarrollo rápido y limpio.
- **Python**: Lenguaje de programación principal.
- **HTML/CSS**: Para el marcado y estilo de las páginas (a través de plantillas).
- **SQLite**: Base de datos ligera para desarrollo.

## 📖 Uso

### Navegación

- La página principal (`/`) muestra el contenido de `home.html`.
- La página de información (`/about/`) muestra el contenido de `about.html`.

### Personalización

Para modificar el contenido de las páginas, edita los archivos en la carpeta `templates/`:

- `templates/home.html`: Contenido de la página de inicio.
- `templates/about.html`: Contenido de la página de información.

## 🔧 Comandos Útiles

- **Ejecutar servidor**: `python manage.py runserver`
- **Crear migraciones**: `python manage.py makemigrations`
- **Aplicar migraciones**: `python manage.py migrate`
- **Crear superusuario**: `python manage.py createsuperuser`
- **Ejecutar tests**: `python manage.py test`



¡Gracias por revisar este proyecto!