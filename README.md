# **Dependencias en .NET**

## Qué hice

1. Creé un servicio (`OrderService`) que tiene un **ID único** (un Guid) cuando se crea. Así podemos rastrearlo.
2. El servicio también tiene una lista interna para guardar ordenes o pedidos.
3. Registré este servicio **3 veces** en `Program.cs` con una "clave" para cada uno:
    - `"transient"`
    - `"scoped"`
    - `"singleton"`
4. Creé 3 APIs (`/api/transient`, `/api/scoped`, `/api/singleton`) para probar cada uno.

---

## COMPORTAMIENTO

### 1. Transient

- **Comportamiento:** Te da una instancia **NUEVA** cada vez que la pides, cuando pedí dos servicios en la misma llamada, los dos IDs eran diferentes
- **Lista de Pedidos:** Nunca guardó nada. Hacía un `POST`, luego un `GET` y la lista estaba en ceros.
- **Conclusión:** Es un usar y tirar.

### 2. Scoped

- **Comportamiento:** Te da una instancia **NUEVA** por cada solicitud HTTP,  Cuando pedí dos servicios en la misma llamada, los dos IDs eran iguales.
- **Lista de Pedidos:** Se reinicia con cada solicitud. Hice un `POST` (contó 1), pero al hacer `GET` (otra solicitud), la lista estaba en ceros.
- **Conclusión:** La instancia vive lo que dura la solicitud y luego muere.

### 3. Singleton

- **Comportamiento:** Te da siempre la misma instancia. Se crea cuando la app arranca y ya.
- **Prueba (`POST` y `GET`):**
    1. Hice `POST /singleton/manzana`. (Contador en 1)
    2. Hice `POST /singleton/pera`. (Contador en 2)
    3. Hice `GET /singleton`.
- **Resultado:** El `InstanceId` fue **idéntico en las 3 llamadas** y la lista de pedidos tenía "manzana" y "pera".
- **Conclusión:** Es global. Lo que uno hace todos los demás lo ven.

---

## Diagrama

Transient: Solicitud 1 -> Pide A -> [Instancia 1], Pide B -> [Instancia 2] 
Scoped: Solicitud 1 -> Pide A -> [Instancia 1], Pide B -> [Instancia 1] 
Singleton: (App Inicia) -> [Instancia 1], Solicitud 1 -> [Instancia 1], Solicitud 2 -> [Instancia 1]

---

## ¿Cuándo usar cada uno?

- **Transient:** Para cosas rápidas y que no guardan nada.
    - Ejemplo: Un ticket de "Tome su turno”
- **Scoped:** Para cosas que deben vivir durante una solicitud.
    - Ejemplo: un carrito de compras
- **Singleton:** Para cosas que deben ser globales y compartidas por todos.
    - Ejemplo: El menú del día en una app de un restaurante
