# Sistema de Gestión Hospitalaria - Versión Consola

## Descripción

Sistema de gestión hospitalaria desarrollado en Python, utilizando arquitectura MVC y conexión a MySQL. Permite administrar diferentes áreas de un hospital desde una interfaz de consola.

## Tecnologías utilizadas

- Python 3
- MySQL
- MySQL Connector
- Python-dotenv
- Arquitectura MVC

## Módulos del sistema

- Pacientes
- Médicos
- Consultorios
- Medicamentos
- Citas
- Órdenes
- Detalles de órdenes

## Requisitos

- Python instalado.
- Servidor MySQL funcionando.
- Base de datos `hospital` creada y configurada con las tablas necesarias.

## Instalación

1. Descargar o clonar el repositorio.
2. Instalar las dependencias:

   ```bash
   pip install mysql-connector-python python-dotenv
   ```

3. Crear un archivo `.env` a partir de `.env.example`.
4. Configurar los datos de conexión a MySQL en el archivo `.env`.

## Ejecución

Desde la carpeta principal del proyecto, ejecutar:

```bash
python main.py
```

## Configuración de la base de datos

El proyecto utiliza variables de entorno para configurar la conexión:

- `DB_HOST`
- `DB_PORT`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`

No se deben publicar contraseñas ni datos privados en GitHub.

## Autor

Jose Lagares