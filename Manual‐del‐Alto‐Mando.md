# 🕹️ Manual del Alto Mando (Administración Global)

El rol de **Staff** representa la autoridad máxima en el **War Thunder Soshy's Server**. Este manual detalla los protocolos operativos para gestionar la economía, el territorio y la estabilidad del sistema.

---

## 📊 1. Panel de Mando Central (Dashboard)

El [Mando Central](views/staff_dashboard.php) es el núcleo de la administración. Desde aquí, el Staff tiene visibilidad total sobre todas las facciones registradas.

### Gestión de Recursos y Facciones
Para cada equipo, el Staff puede modificar en tiempo real:
* **Identidad Operativa:** Cambio de nombre del equipo.
* **Seguridad:** Sobreescritura de la clave de enlace (Password) en caso de pérdida de acceso.
* **Capital ($):** Ajuste de fondos disponibles para compras.
* **Materiales:** Incremento o reducción de reservas de **Acero (t)** y **Petróleo (L)**.

> **Instrucción:** Tras realizar cualquier modificación en la fila de un equipo, se debe pulsar el botón **[SOBREESCRIBIR]** para sincronizar los datos con la red de inteligencia.

---

## 🌍 2. Control Territorial (Jurisdicción)

La capacidad de una facción para adquirir tecnología depende de sus fronteras activas.

### Asignación de Naciones
1. En el Dashboard, identifique la columna **Jurisdicción Habilitada**.
2. Pulse el botón **[EDITAR]** en el equipo deseado.
3. En el modal emergente, seleccione o desmarque los territorios asignados.
4. Al confirmar, el sistema actualizará automáticamente el acceso a la tienda del Líder.

### Mapa Global
Desde la sección [Mapa Global](views/staff_paises.php), el Staff puede anexar nuevas naciones al mundo o purgar territorios existentes de forma definitiva.

---

## ☢️ 3. Protocolo NUKE (Nuclear Reboot)

Esta herramienta se utiliza para el **reinicio de temporada** o en casos de colapso logístico total.

![Protocolo NUKE](images/README/1772743567261.avif)
> **Advertencia:** Esta acción es irreversible.

Al ejecutar la secuencia de lanzamiento:
1. Se purgan todos los inventarios de vehículos (tanques y aviones).
2. Se eliminan todas las flotas navales desplegadas.
3. Se resetean los recursos ($ 0, 0t, 0L) y naciones asignadas de todos los líderes.
4. Se registra la aniquilación en la bitácora del sistema.

---

## 🛒 4. Gestión del Catálogo y Precios

El Staff controla la oferta tecnológica a través de la [Tienda Staff](views/staff_tienda.php).

* **Registro de Activos:** Permite añadir nuevos vehículos definiendo su **Rango (1-8)**, Clase e Imagen Táctica.
* **Estatus de Élite:** Marcado de unidades como **PREMIUM** para resaltar activos especiales.
* **Editor de Economía:** Ajuste de los costos base por cada rango. Modificar estos valores balancea el progreso de todos los jugadores simultáneamente.

---

## 🔍 5. Inspección de Suministros

A través del botón **[INSPECCIONAR]**, el Staff puede entrar al hangar privado de cualquier facción ([staff_ver_inventario.php](views/staff_ver_inventario.php)) para validar legalidad de activos o destruir flotas navales sospechosas.

---
_Manual redactado por **Tarquitet** para el Alto Mando de Soshy's Server._