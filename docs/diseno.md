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

**[Nombre de la pantalla] — alta fidelidad:**

`[Insertar imagen o enlace a prototipo navegable: diagramas/ui-pantalla1.png]`

**Prototipo navegable (si aplica):** [enlace a Figma / similar]

---

## 6. Patrones de diseño aplicados

| Patrón | Dónde se aplica | Por qué |
|---|---|---|
| [ej. MVC] | [módulo o capa] | [beneficio que aporta] |
| [ej. Repository] | [módulo o capa] | [beneficio que aporta] |

---

## 7. Diagrama de despliegue

`[Insertar imagen: diagramas/despliegue.png]`

[Descripción de la infraestructura: servidores, servicios, dispositivos cliente y cómo se conectan.]

---

## 8. Plan de pruebas

| Tipo de prueba | Alcance | Criterio de éxito |
|---|---|---|
| Pruebas unitarias | [ej. lógica de negocio en el backend] | [ej. cobertura mínima del 70%] |
| Pruebas de integración | [ej. API ↔ base de datos] | [ej. todos los endpoints responden lo esperado] |
| Pruebas de aceptación | [ej. flujos principales con el usuario real] | [ej. el usuario valida cada caso de uso principal] |

---

## 9. Stack tecnológico final

| Componente | Tecnología confirmada | Justificación final |
|---|---|---|
| Lenguaje de programación | [tecnología] | [justificación] |
| Framework | [tecnología] | [justificación] |
| Base de datos | [tecnología] | [justificación] |
| Otras herramientas | [ej. control de versiones, CI/CD, hosting] | [justificación] |

---

[← Anterior: Análisis](analisis.md)
