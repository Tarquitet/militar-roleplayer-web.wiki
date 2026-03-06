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