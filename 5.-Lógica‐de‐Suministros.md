# 🛒 Sistema de Suministros y Árbol Tecnológico

El sistema de adquisiciones del **War Thunder Soshy's Server** regula la progresión militar mediante una lógica de control territorial y solvencia económica.

---

## 🌫️ 1. Mecánica de Jurisdicción (Niebla de Guerra)
El acceso a la tecnología no es libre; depende de las fronteras controladas por la facción. El sistema utiliza la configuración de "Naciones Activas" para determinar el acceso en la [Tienda Militar](views/lider_tienda.php):

* **Zonas Habilitadas**: El líder tiene acceso total para ver y comprar activos de las naciones que el Staff le ha asignado.
* **Zonas Restringidas**: Se aplica un filtro visual oscurecido mediante la clase `.sector-locked`. Estas áreas muestran el sello **"ZONA FUERA DE JURISDICCIÓN"**, bloqueando cualquier interacción o compra.

---

## 📈 2. Clasificación por Rangos (Tier)
Los activos militares están categorizados para asegurar un escalado justo en el conflicto:
* **Escala**: Los vehículos se organizan del **Rango T-1** (Básico) al **Rango T-8** (Avanzado).
* **Tipos de Unidad**: El catálogo diferencia entre Blindados (Pesados, Ligeros, MBT) y Aeronaves (Cazas, Interceptores, Atacantes).

---

## 💸 3. Lógica de Transacción y Compra
Cuando un Líder intenta adquirir una unidad, el sistema ejecuta un protocolo de validación en tres fases antes de confirmar la entrega:

1.  **Validación de Solvencia**: Se comprueba que la facción tenga suficiente Capital, Acero y Petróleo según los costos definidos en la matriz económica.
2.  **Verificación de Existencia**: El sistema confirma que el ID del vehículo es válido y está activo en el catálogo global.
3.  **Actualización de Inventario**: Tras procesar el pago, el stock se incrementa automáticamente en el hangar del líder mediante una sentencia de actualización segura (`ON DUPLICATE KEY UPDATE`).

---

## 🛡️ 4. Unidades de Élite (Premium)
Ciertos vehículos pueden ser marcados por el Staff como **PREMIUM**. Estas unidades poseen un distintivo visual especial en la tienda y suelen representar prototipos o activos de alto rendimiento que requieren una inversión mayor de recursos.

---
_Documentación del motor logístico - Desarrollado por **Tarquitet**._