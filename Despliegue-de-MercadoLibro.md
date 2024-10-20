## Prerrequisitos
Antes de comenzar con el despliegue, asegúrate de tener lo siguiente:

* Repositorio del proyecto clonado en tu máquina local o servidor.
* Acceso a Render.
* Acceso a Clever Cloud para gestionar la base de datos MySQL.
* Credenciales de MySQL (usuario, contraseña, host, puerto).
* Ambientes configurados (variables de entorno, conexiones a base de datos, etc.)

## Paso 1: Preparación del Proyecto
1. Clonar el repositorio
* git clone https://github.com/CodeSquadMobile/Backend-Mercado-Libro-Mobile.git
* cd Backend-Mercado-Libro-Mobile

2. Instalar dependencias

Asegúrate de tener un entorno virtual de Python y luego instala las dependencias:
* python -m venv venv
* .\venv\Scripts\activate
* pip install gunicorn
* pip freeze > requirements.txt
* pip install -r requirements.txt

## Paso2: Configuración de la Base de Datos en Clever Cloud
1. Acceder a Clever Cloud
2. Create -> an add on -> mySQL
3. Conservar las credenciales que proporciona
4. Crear tablas y poblar la base de datos 
Migraciones 
Ejecuta las migraciones para crear la estructura de base de datos necesaria:
python manage.py makemigrations
python manage.py migrate
5. Poblar la base de datos con scripts SQL en MySQL Workbench.

## Paso 3: Configuración de Variables de Entorno
1. Configurar el archivo settings.py con las credenciales obtenidas en CleverCloud:

DEBUG=False

SECRET_KEY=tu_secret_key

DATABASES = {

    'default': {

        'ENGINE': 'django.db.backends.mysql',

        'NAME': '', 

        'USER': '',       

        'PASSWORD': '',

        'HOST': '', 

        'PORT': '',    
                 
    }

}

## Paso 4: Cloudinary para imagenes
1. Crear una cuenta en cloudinary.
2. Obtener las credenciales
3. pip install cloudinary y pip install django-cloudinary-storage. pip freeze > requirements.txt.
4. Configurar las credenciales en settings.py

## Paso 5: Despliegue en Render
1. Crear la aplicación en Render
* Dirígete a la consola de Render y crea un nuevo servicio web.
* Elige tu repositorio y asegúrate de configurar las variables de entorno necesarias en la sección "Environment".
2. Configurar el servicio de despliegue automático 
* En la configuración de Render, habilita el "Deploy on Push" para que se despliegue automáticamente cuando hagas un push a la rama principal.

## Paso 6: Pruebas
1. Verificación del Backend 

Después de completar el despliegue, verifica que el backend esté funcionando correctamente visitando la URL proporcionada por Render.

2. Comprobación de la conexión a la base de datos 

Verifica que los datos desde la base de datos se estén cargando correctamente en la aplicación.