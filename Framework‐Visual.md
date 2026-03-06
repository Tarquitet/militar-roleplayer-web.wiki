# 🎨 Military CSS Framework

La estética del **War Thunder Soshy's Server** no es casual; ha sido diseñada para evocar las interfaces de mando táctico y consolas militares de los años 90, combinando legibilidad técnica con una atmósfera de inmersión.

---

## 🏛️ 1. Filosofía de Diseño
El archivo central de estilo es `assets/css/military.css`. Este framework personalizado utiliza una paleta de colores "tierra y metal" y efectos de profundidad para simular terminales físicas de operaciones.

### Paleta de Colores Tácticos
* **Verde Oliva (`--olive-drab`)**: El tono base de la infraestructura militar.
* **Dorado AOE (`--gold-aoe`)**: Utilizado para resaltar jerarquías, títulos y estados activos.
* **Madera (`--wood-brown`)**: Empleado en los bordes de los paneles para dar una sensación de robustez "analógica".

---

## 🏗️ 2. Componentes Principales

### `.m-panel`
Es el contenedor base del sistema. Presenta un borde doble que simula un marco de madera y una sombra interna que da profundidad al contenido.
* **Uso**: Envoltorio de Dashboards, Hangares y Tiendas.

### `.btn-m`
Botones tácticos con gradientes lineales y relieve 3D.
* **Interacción**: Poseen efectos visuales al pasar el cursor (`hover`) y al hacer clic (`active`), simulando la pulsación de un botón físico.

### `.m-input`
Campos de entrada de datos con fondo oscuro semitransparente y bordes resaltados, optimizados para la lectura en entornos de baja luminosidad simulada.

---

## 🔡 3. Tipografía Táctica
La identidad visual se apoya en dos fuentes principales cargadas en el `head.php`:

1.  **Cinzel**: Una fuente de estilo romano/majestuoso utilizada exclusivamente para **títulos de mando**, encabezados de sección y botones de acción principal.
2.  **Crimson Pro**: Una fuente de alta legibilidad utilizada para **datos técnicos**, tablas de inventario y descripciones operativas.

---

## 🛰️ 4. Efectos Especiales de Interfaz

### Niebla de Guerra (`.sector-locked`)
Cuando una zona está fuera de la jurisdicción del líder, se aplica un filtro de brillo bajo y escala de grises. Este efecto se combina con un *overlay* que muestra el sello de "ZONA RESTRINGIDA".

### Control de Existencias (Grayscale)
En el hangar, las unidades que no tienen stock disponible se renderizan automáticamente en blanco y negro mediante filtros CSS. Esto permite al Comandante identificar de un vistazo qué activos necesitan reabastecimiento sin leer las cifras.

---
_Manual de identidad visual y estilos - Desarrollado por **Tarquitet**._