Como **Tarquitet**, he preparado el contenido técnico detallado para las secciones restantes de tu Wiki en GitHub. Estos documentos están diseñados para servir como manual de ingeniería para el mantenimiento y operación del **War Thunder Soshy's Server**.

---

### ⚙️ 1. Página: `Instalación-y-Despliegue`

Esta guía detalla los pasos para poner en marcha el sistema en un entorno de servidor como InfinityFree.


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

## 📂 2. Gestión de Permisos (Uploads)

Para que los líderes y el staff puedan cargar estandartes y fotos de activos, es vital configurar los permisos de escritura.

Asegúrese de que las siguientes rutas tengan permisos **775** o **777** vía FTP:

* `/uploads/banderas/`: Almacén de estandartes de facción.
* `/uploads/vehiculos/`: Almacén de fotografías del catálogo.

## 🌐 3. Requisitos de Entorno

* **Lenguaje**: PHP 8.2 o superior.
* **Límites de PHP**: Se recomienda un `upload_max_filesize` de al menos 2MB para evitar errores al cargar imágenes pesadas.

```

---

### 🛡️ 2. Página: `Manual-de-Mando-Operativo`

Guía para los comandantes de facción (Líderes).


# 🛡️ Manual de Mando Operativo (Líder)

Como Comandante de Facción, tu misión es gestionar la identidad, los recursos y la fuerza naval de tu nación.

## 🚩 1. Identidad Táctica
En el [Dashboard de Líder](views/lider_dashboard.php), puedes acceder al protocolo de identidad:
* **Nombre de Facción**: Denominación oficial que aparecerá en el radar.
* **Estandarte**: Carga un archivo de imagen para representar a tu nación.

## 📡 2. Radar de Inteligencia
El panel principal permite monitorear a las facciones enemigas:
* **Recursos**: Visualización del capital y materiales de los rivales.
* **Jurisdicción**: Seguimiento de los territorios controlados por otras potencias.

## 🚢 3. Gestión de Flotas Navales
El sistema permite el despliegue de hasta **3 grupos de combate** en el [Hangar Operativo](views/lider_inventario.php).

Para cada slot, puedes configurar:
* **Unidad Insignia**: El navío principal de la flota.
* **Escoltas**: Hasta 4 unidades de apoyo táctico.

> **Nota**: El estado de la flota cambiará a "OPERATIVO" una vez confirmada la configuración.



---

### 🛒 3. Página: `Lógica-de-Suministros`

Documentación sobre el funcionamiento de la Tienda Militar y el Árbol Tecnológico.


# 🛒 Sistema de Suministros y Árbol Tecnológico

El sistema de adquisiciones regula la progresión militar mediante una lógica de control territorial y solvencia económica.

## 🌫️ 1. Mecánica de Jurisdicción (Niebla de Guerra)
La tienda utiliza la columna `naciones_activas` del usuario para determinar el acceso:
* **Zonas Habilitadas**: El líder puede ver y comprar activos de las naciones que tiene asignadas por el Staff.
* **Zonas Restringidas**: Se aplica un filtro visual oscurecido (`.sector-locked`) que impide la interacción y muestra el sello "ZONA FUERA DE JURISDICCIÓN".

## 📈 2. Clasificación por Rangos
Los activos se organizan de forma ascendente:
* **Niveles**: Del T-1 (Básico) al T-8 (Avanzado).
* **Costo Dinámico**: El precio aumenta automáticamente según el rango definido en el motor económico.

## 💸 3. Lógica de Transacción
Antes de procesar una compra, el sistema realiza tres validaciones:
1.  **Solvencia**: ¿Tiene la facción suficiente Dinero, Acero y Petróleo?
2.  **Existencia**: ¿El activo existe en el catálogo global?
3.  **Actualización**: Tras el pago, el stock se incrementa automáticamente en el hangar mediante la sentencia `ON DUPLICATE KEY UPDATE`.



---

### 📝 4. Página: `Configuración-Táctica`

Instrucciones para personalizar el servidor sin tocar el código lógico.


# 📝 Configuración Táctica y Económica

El sistema está diseñado para ser totalmente personalizable mediante archivos de configuración centralizados.

## 🔤 1. Diccionario de Textos
El archivo `config/textos.php` contiene todas las cadenas de texto del sitio.
* **Uso**: Si deseas cambiar "Petróleo" por "Combustible" o renombrar un botón, edita el valor correspondiente en este array.
* **Importancia**: Esto permite traducir todo el sistema a otro idioma de forma instantánea.

## 💰 2. Matriz Económica
Los costos base de producción se gestionan en `config/precios.php`.
* **Estructura**: Los precios están anidados por [Categoría] -> [Clase] -> [Rango].
* **Ajuste Global**: Modificar un valor aquí actualizará automáticamente los precios en la tienda del líder y los formularios del staff.

```php
// Ejemplo en config/precios.php
'tanque' => [
    'Pesado' => [
        1 => ['dinero' => 400, 'acero' => 250, 'petroleo' => 25],
    ]
]



```

---

### 🎨 5. Página: `Framework-Visual`

Documentación del estilo multimedia personalizado.


# 🎨 Military CSS Framework

La estética del proyecto evoca las interfaces de mando táctico clásicas mediante el archivo `assets/css/military.css`.

## 🖼️ Componentes Principales
* **`.m-panel`**: Contenedor base con bordes de madera estilo "3D doble" y sombra interna para dar profundidad.
* **`.btn-m`**: Botones con gradientes militares (`--olive-drab`) y relieve táctico que reaccionan al clic.
* **`.m-input`**: Campos de texto con fondo oscuro semitransparente y bordes resaltados para simular inserción en consola.

## 🔡 Tipografías
* **Cinzel**: Utilizada para títulos y botones para dar un tono épico y solemne.
* **Crimson Pro**: Utilizada para datos técnicos y descripciones por su alta legibilidad en documentos de estilo clásico.

## 🚦 Colores Tácticos
* **Dorado AOE**: `#ffcc00` - Para elementos de alta jerarquía.
* **Verde Oliva**: `#3d441e` - Color base de la infraestructura militar.
* **Madera**: `#4a2c2a` - Usado exclusivamente para bordes y divisiones estructurales.

