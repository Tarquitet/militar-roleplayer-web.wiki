
# ⚙️ Guía de Instalación y Despliegue

Este documento detalla la configuración técnica necesaria para el correcto funcionamiento del Radar de Facciones en servidores PHP/MySQL.

## 🗄️ 1. Configuración de Base de Datos
El sistema utiliza el motor de base de datos MySQL (MariaDB) y se conecta mediante PDO para mayor seguridad.

1.  **Importación**: Cargue el archivo `database.sql` en su gestor (phpMyAdmin).
2.  **Enlace**: Edite el archivo `config/conexion.php` con las credenciales proporcionadas por su hosting (InfinityFree).

```php
$host = 'sqlXXX.infinityfree.com'; // Servidor asignado
$dbname = 'ifXXX_militar_rp';      // Nombre de BD
$username = 'ifXXX_XXXXXX';        // Usuario de base de datos
$password = '********';            // Clave de seguridad

```

