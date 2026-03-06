
# 📝 Configuración Táctica y Económica

El sistema está diseñado para ser totalmente personalizable sin necesidad de modificar los archivos de lógica operativa (`logic/`). Toda la configuración centralizada se encuentra en el directorio `config/`.

---

## 🔤 1. Diccionario de Textos (`textos.php`)
El archivo `config/textos.php` funciona como el cerebro de la interfaz. Contiene un array asociativo con todas las cadenas de texto, etiquetas y alertas del sistema.

* **Personalización**: Si deseas cambiar términos (ej. cambiar "Petróleo" por "Combustible" o "Capital" por "Fondos"), solo debes editar el valor en este archivo.
* **Escalabilidad**: Este sistema permite que la web sea traducida a otros idiomas de forma íntegra modificando un solo punto de acceso.

```php
// Ejemplo de edición en config/textos.php
'recurso_acero' => 'Reservas de Acero',
'btn_comprar'   => 'ADQUIRIR ACTIVO',

```

---

## 💰 2. Matriz de Precios Globales (`precios.php`)

La economía del servidor se rige por la matriz definida en `config/precios.php`. Aquí se establecen los costos base de cada categoría de vehículo según su rango tecnológico (T-1 a T-8).

* **Balanceo**: El Staff puede ajustar estos valores para encarecer o abaratar la progresión militar global.
* **Estructura**: Los costos se dividen en Dinero, Acero y Petróleo.

```php
// Ejemplo de configuración de precios
'tanque' => [
    'Pesado' => [
        1 => ['dinero' => 400, 'acero' => 250, 'petroleo' => 25],
        2 => ['dinero' => 800, 'acero' => 500, 'petroleo' => 50],
    ]
]

```

---

## ⚙️ 3. Sincronización Automática

Cualquier cambio realizado en estos archivos se reflejará instantáneamente en:

1. **Tienda del Líder**: Actualización de precios y descripciones.
2. **Dashboard de Staff**: Los formularios de edición de recursos usarán los nuevos términos.
3. **Radar Público**: Las etiquetas de recursos y alertas se actualizarán globalmente.

---

*Documentación de configuración centralizada - War Thunder Soshy's Server.*
