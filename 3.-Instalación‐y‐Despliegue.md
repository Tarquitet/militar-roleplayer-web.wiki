¡Copiado, **Tarquitet**! Vamos a hacerlo bien. Te las iré pasando una por una para que no haya confusiones.

Aquí tienes la tercera página (después de la Home y el Manual del Staff): **Instalación y Despliegue**. Crea una página en tu Wiki llamada `Instalación-y-Despliegue` y pega este código:

---

### Página 3: `Instalación-y-Despliegue`

# ⚙️ Guía de Instalación y Despliegue

Este documento detalla los pasos técnicos necesarios para poner en marcha el Radar de Facciones en un entorno de servidor web compatible con PHP/MySQL.

## 🗄️ 1. Configuración de Base de Datos
El sistema utiliza el motor de base de datos MySQL (MariaDB) y se conecta mediante la extensión PDO para garantizar la seguridad de las transacciones.

1.  **Importación**: Cargue el esquema de datos (archivo `.sql`) en su gestor (como phpMyAdmin).
2.  **Enlace**: Edite el archivo `config/conexion.php` con las credenciales proporcionadas por su hosting.

```php
// config/conexion.php
$host = 'tu_host_aqui'; // Ej: sql304.infinityfree.com
$dbname = 'nombre_bd';
$username = 'usuario_bd';
$password = 'tu_clave';

```

## 📂 2. Gestión de Directorios (Permisos)

Para el correcto funcionamiento del sistema de carga de imágenes (estandartes y fotos de vehículos), es vital configurar los permisos de escritura en el servidor.

Asegúrese de que las siguientes rutas tengan permisos **775** o **777** vía FTP/FileZilla:

* `/uploads/banderas/`: Almacén de estandartes de facción.
* `/uploads/vehiculos/`: Almacén de fotografías del catálogo militar.

## 🌐 3. Requisitos de Entorno

Para asegurar la estabilidad de los módulos de mando, el servidor debe cumplir con:

* **Lenguaje**: PHP 8.2 o superior.
* **Base de Datos**: MySQL 5.7+ / MariaDB 10.3+.
* **Límites de PHP**: Se recomienda ajustar el `upload_max_filesize` a un mínimo de 2MB para permitir la subida de estandartes personalizados.

---

*Documentación técnica para el despliegue en sector operativo (InfinityFree).*
