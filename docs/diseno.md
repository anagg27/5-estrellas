---
title: "Diseño"
layout: default
---

[← Volver al inicio](index.md)

# Entrega 3 · Diseño

> *Cómo se construirá el sistema: arquitectura y detalle técnico.*

---

## 1. Arquitectura del sistema

**Estilo arquitectónico elegido:** [ej. Arquitectura en capas / Cliente-servidor / Microservicios]

**Diagrama de arquitectura:**

`[Insertar imagen: diagramas/arquitectura.png]`

**Justificación:** [por qué se eligió este estilo para este proyecto]

---

## 2. Diagrama de clases de diseño

`[Insertar imagen: diagramas/clases-diseno.png]`

[Breve descripción de las clases principales, sus responsabilidades y relaciones. Indicar patrones de diseño aplicados dentro de este modelo, si corresponde.]

---

## 3. Diseño de base de datos

**Modelo entidad-relación / diagrama físico:**
 
![Modelo entidad-relación](modelo-er.png)
 
El diseño físico en MySQL/MariaDB usa claves primarias (`id`) y foráneas (`*_id`) para garantizar integridad referencial y trazabilidad. `categorias` y `marcas` clasifican a `productos`; `clientes` y `proveedores` se vinculan con ventas y compras respectivamente; `users` registra qué operador realiza cada transacción.
 
**Diccionario de datos (tablas principales):**
 
### Tabla: users
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del usuario |
| name | VARCHAR(45) | NOT NULL | Nombre del usuario |
| email | VARCHAR(45) | NOT NULL, UNIQUE | Correo de acceso |
| password | VARCHAR(255) | NOT NULL | Contraseña (hash) |
| nivel | VARCHAR(20) | NOT NULL | Rol: admin, vendedor o deposito |
| estado | TINYINT | NOT NULL | 1 = activo, 0 = inactivo |
 
### Tabla: clientes
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del cliente |
| ci_ruc | VARCHAR(45) | NOT NULL | Documento o RUC |
| nombre | VARCHAR(100) | NOT NULL | Nombre |
| apellido | VARCHAR(45) | | Apellido |
| telefono | VARCHAR(45) | | Teléfono de contacto |
| estado | TINYINT | NOT NULL | 1 = activo, 0 = inactivo |
 
### Tabla: proveedores
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del proveedor |
| ruc | VARCHAR(45) | NOT NULL | RUC del proveedor |
| nombre | VARCHAR(45) | NOT NULL | Nombre o razón social |
| telefono | VARCHAR(45) | | Teléfono de contacto |
| estado | TINYINT | NOT NULL | 1 = activo, 0 = inactivo |
 
### Tabla: categorias y marcas
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador |
| nombre | VARCHAR(45) | NOT NULL | Nombre de la categoría o marca (una tabla para cada una) |
 
### Tabla: productos
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del producto |
| codigo | VARCHAR / BIGINT | NOT NULL | Código de barras (tipo amplio para evitar desbordamiento) |
| nombre | VARCHAR(45) | NOT NULL | Nombre del producto |
| stock | INT | NOT NULL | Cantidad disponible |
| precio | INT | NOT NULL | Precio de venta en Gs |
| oferta | INT | | Precio en oferta |
| impuesto | INT | | Impuesto aplicable |
| categoria_id | INT | FK → categorias | Categoría del producto |
| marca_id | INT | FK → marcas | Marca del producto |
| estado | TINYINT | NOT NULL | 1 = activo, 0 = inactivo |
 
### Tabla: cabecera_ventas
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la venta |
| tipo_pago | VARCHAR(20) | NOT NULL | contado o credito |
| clientes_id | INT | FK → clientes | Cliente de la venta |
| usuario_id | INT | FK → users | Operador que registró la venta |
| estado | TINYINT | NOT NULL | 1 = vigente, 0 = anulada |
| created_at | TIMESTAMP | | Fecha y hora |
 
### Tabla: detalle_ventas
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la línea |
| cabecera_id | INT | FK → cabecera_ventas | Venta a la que pertenece |
| producto_id | INT | FK → productos | Producto vendido |
| cantidad | INT | NOT NULL | Unidades vendidas |
| precio_unitario | INT | NOT NULL | Precio por unidad al momento de la venta |
 
### Tablas: cabecera_compras y detalle_compra
 
Misma estructura que las tablas de ventas, con `proveedores_id` (FK → proveedores) en lugar de `clientes_id`.
 
### Tablas de entregas parciales (crédito)
 
| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador de la entrega |
| cabecera_id | INT | FK → cabecera de venta o compra | Operación a crédito asociada |
| usuario_id | INT | FK → users | Usuario que registró el abono |
| monto | INT | NOT NULL, > 0 | Monto entregado en Gs |
| tipo_pago | VARCHAR(20) | NOT NULL | Forma en que se entregó el monto |
| observacion | VARCHAR(255) | | Comentario opcional |
| estado | TINYINT | NOT NULL | 1 = vigente, 0 = anulada |
 
**Nivel de normalización alcanzado:** **3FN**.
 
- **1FN:** todas las columnas guardan valores atómicos (por ejemplo, `nombre` y `apellido` separados).
- **2FN:** todos los atributos no clave dependen de la clave primaria `id`.
- **3FN:** los datos descriptivos de clientes, proveedores, categorías, marcas y productos viven en sus propias tablas, sin repetirse en cabeceras ni detalles. Los totales se calculan desde `cantidad * precio_unitario`, evitando redundancia.
 
**Integridad y borrado lógico:** se usa la columna `estado` (1 = vigente, 0 = inactivo/anulado) en lugar de borrar filas, para preservar el historial de ventas, compras, stock y cuentas corrientes. Las operaciones críticas se ejecutan dentro de `DB::transaction()`.
 
---

## 4. Diagramas de secuencia de diseño

**Registrar una venta y descontar stock — versión técnica:**
 
![Diagrama de secuencia: registrar una venta](secuencia-venta.png)
 
El operador envía la operación desde la vista reactiva al componente Livewire, que valida los datos y la existencia de stock. Si pasa los controles, abre una transacción (`DB::transaction()`), registra la cabecera (`CabeceraVenta` o `CabeceraCompra`), inserta cada línea de detalle y actualiza el stock en `Producto` (`decrement` en ventas, `increment` en compras). Al confirmar, la vista se actualiza sin recargar. Ante cualquier fallo o validación rechazada, se notifica al usuario sin dejar registros parciales.
 
**Registrar entrega parcial en crédito — versión técnica:**
 
![Diagrama de secuencia: registrar entrega parcial](secuencia-entrega-parcial.png)
 
El componente Livewire consulta el estado de la operación y la suma de entregas activas (`estado = 1`) para obtener el saldo pendiente real. Valida que el importe sea positivo y no supere ese saldo, lo guarda dentro de una transacción, recalcula el saldo y actualiza la fila y los totales del panel (marcando la operación como saldada cuando el saldo llega a cero).
 
**Anulación:** el cambio de estado (`estado = 0`) y la reversión del impacto en inventario se coordinan de forma atómica en el servidor, para preservar la integridad del stock y el historial contable.
 
---

## 5. Diseño de interfaz de usuario

Las pantallas corresponden al **prototipo navegable y funcional** del sistema (Blade + Livewire + Bootstrap 5). Cada una responde a un caso de uso: registrar venta, consultar ventas del día, gestionar clientes, consultar historial y administrar usuarios.

**Registrar una venta — carga de productos y total en tiempo real:**

![Pantalla de carga de una venta](ui-cargar-venta.png)

**Confirmación de venta — aparece un ícono de confirmación y el sistema queda limpio para una nueva venta:**

![Confirmación de venta registrada](ui-venta-confirmada.png)

**Panel de resumen de ventas del día:**

![Panel de ventas del día](ui-panel-ventas.png)

**Registro de clientes:**

![Registro de clientes](ui-clientes.png)

**Historial de ventas:**

![Historial de ventas](ui-historial-ventas.png)

**Detalle de cada venta — se consulta en un modal:**

![Detalle de una venta](ui-detalle-venta.png)

**Registro de usuarios — cada usuario tiene un nivel que determina qué puede hacer en el sistema:**

![Registro de usuarios](ui-usuarios.png)

**Pantalla de inicio:**

![Pantalla de inicio](ui-inicio.png)

**Prototipo navegable:** el propio sistema en funcionamiento (Laravel 12 + Livewire) es el prototipo navegable.

---


## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| MVC adaptado con componentes Livewire | Toda la estructura de Laravel 12: rutas/controladores o vistas Blade, componentes Livewire y modelos Eloquent | Separa la presentación (Blade + Bootstrap 5) de la lógica y la persistencia, y permite actualizar partes de la interfaz sin recargar la página |
| Active Record (Eloquent ORM) | Clases de modelo: `User`, `Cliente`, `Proveedor`, `Producto`, `CabeceraVenta`, `DetalleVenta`, `CabeceraCompra`, `DetalleCompra` y entregas parciales | Mapea cada tabla a una clase PHP con sus relaciones (`hasMany`, `belongsTo`) y consultas de forma directa y expresiva |
| Unit of Work / transacción atómica | Registro de ventas y compras (cabecera + detalles + stock), anulaciones y entregas parciales, con `DB::transaction()` | Todo el conjunto de cambios se confirma o se revierte en bloque, evitando stock desfasado o registros incompletos |
| Observer / reactividad por eventos | Hooks de Livewire (`updated...`) y eventos de interfaz como `mostrar-alerta`; refresco de tablas, saldos y gráficos | Desacopla las reacciones de la interfaz (alertas, recálculo, cierre de modales) del flujo principal de guardado |
| Soft Delete / estado lógico | Campo `estado` en catálogos y registros transaccionales | Conserva la trazabilidad histórica, contable y de auditoría en lugar de borrar filas |
| Guard / Middleware (RBAC) | Acceso a rutas y módulos según la sesión y el rol (`admin`, `vendedor`, `deposito`) | Restringe acciones sensibles a los perfiles autorizados y protege la integridad operativa |

---



## 7. Diagrama de despliegue

![Diagrama de despliegue](despliegue.png)

**Nodos cliente:** equipos de escritorio, notebooks o móviles con un navegador moderno (HTML5, CSS3/Bootstrap 5, JavaScript y Chart.js). Acceden por HTTP/HTTPS y no requieren instalar software en cada terminal.

**Servidor de aplicación:** aloja el código de Laravel 12, los componentes Livewire, las reglas de autenticación/roles y los recursos compilados, servido por un servidor web con PHP (Apache o Nginx), en entorno local de desarrollo o en un servidor web/VPS en producción. Procesa las solicitudes, aplica validaciones, coordina transacciones y devuelve las respuestas renderizadas o las actualizaciones de estado de Livewire.

**Servidor de base de datos:** MySQL/MariaDB, con los catálogos, usuarios, ventas, compras, detalles, movimientos de stock y registros de crédito. Se comunica con el servidor de aplicación por TCP/IP mediante PDO y Eloquent ORM.

---



## 8. Plan de pruebas

| Tipo de prueba | Alcance | Criterio de éxito |
|---|---|---|
| Pruebas unitarias | Cálculo de subtotales y totales, validación de montos positivos, cálculo de saldos pendientes en créditos, verificación de roles y control de desbordamiento en códigos de producto | Todas las reglas aisladas devuelven el resultado esperado |
| Pruebas de integración | Componentes Livewire + modelos Eloquent + base de datos dentro de `DB::transaction()`: ventas y compras con actualización de stock, anulaciones (`estado = 0`) y entregas parciales | Stock, montos en cabeceras/detalles y saldos de crédito coinciden exactamente tras cada transacción o anulación |
| Pruebas de aceptación | Flujos completos desde el navegador: inicio de sesión, acceso por rol, carga de ventas y compras, paneles y gráficos en Gs, manejo de errores y stock insuficiente | El usuario valida cada caso de uso principal; sin errores críticos en autenticación, ventas, compras, inventario, paneles y créditos |

**Escenarios críticos:**

- Ventas y compras al contado y a crédito: totales correctos y stock actualizado de inmediato.
- Control de excepciones: vender sin stock suficiente o registrar una entrega mayor al saldo debe rechazarse con rollback completo.
- Anulación y borrado lógico: devolución del stock cuando corresponda y preservación del historial.
- Permisos y reactividad: acceso restringido según el rol y actualización fluida de tablas, totales y gráficos.

**Criterios generales de éxito:** cero errores críticos en los flujos principales; integridad de datos del 100 %; ningún dato inválido o saldo excedido se guarda en la base, con mensajes claros al usuario.

---


## 9. Stack tecnológico final

| Componente | Tecnología confirmada | Justificación final |
|---|---|---|
| Lenguaje de programación | PHP | Lenguaje de Laravel; maduro y muy extendido, con hosting económico y disponible |
| Framework | Laravel 12 + Livewire + Blade | Ruteo, autenticación con roles, validaciones y transacciones (`DB::transaction()`) en una estructura clara; Livewire da interfaz reactiva sin mantener una SPA ni una API separada |
| Base de datos | MySQL/MariaDB + Eloquent ORM | Motor relacional con claves foráneas e integridad transaccional para stock, ventas y cuentas a crédito |
| Interfaz y gráficos | Bootstrap 5 + Chart.js | Diseño adaptable, tablas, formularios y modales; gráficos de ingresos vs. egresos y contado vs. crédito |
| Otras herramientas | Apache/Nginx, MySQL Workbench, Draw.io, Git/GitHub y GitHub Pages | Servidor web compatible con PHP; modelado EER y diagramas UML; control de versiones y publicación de la documentación |

---

