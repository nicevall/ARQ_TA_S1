# 0001. Implementación de Arquitectura Orientada a Eventos Asíncrona para el Módulo de Checkout

## Estado
Aceptado

## Contexto
El sistema de comercio electrónico actual está implementado como un monolito sincrónico. Durante picos de tráfico (ej. campañas promocionales), el módulo de *checkout* experimenta una degradación severa del rendimiento. Actualmente, cuando un usuario confirma un pedido, el hilo de ejecución del servidor web queda bloqueado esperando la respuesta sincrónica de múltiples sistemas de entrada/salida (I/O): validación de inventario en base de datos, pasarela de pago externa y envío de correo electrónico. 

Esta arquitectura sincrónica exacerba el cuello de botella de Von Neumann; la CPU pasa la mayor parte del tiempo ociosa esperando operaciones de I/O de alta latencia, mientras que la memoria RAM se satura al tener que mantener vivos los contextos de miles de hilos de ejecución bloqueados. Como resultado, el sistema alcanza su límite de *throughput* rápidamente, aumentando la latencia general y causando la caída de conexiones (timeouts), lo que se traduce en pérdida de ventas y mala experiencia de usuario.

## Decisión
Migraremos el proceso de *checkout* de un modelo sincrónico a una arquitectura orientada a eventos (EDA) asíncrona, utilizando un *message broker* (ej. Apache Kafka o RabbitMQ). 

Cuando un usuario realice un pedido, la API de recepción únicamente validará la estructura del *payload* y publicará un evento `PedidoRecibido` en una cola de mensajes de alta velocidad, retornando inmediatamente un código de éxito al usuario. Los servicios de backend (inventario, pagos, notificaciones) actuarán como consumidores de estos eventos, procesándolos a su propio ritmo.

## Consecuencias

### Positivas
*   **Mejora drástica en Latencia y Throughput:** Al eliminar el bloqueo por I/O sincrónico, los hilos del servidor web se liberan en milisegundos, permitiendo a la CPU manejar un volumen mucho mayor de peticiones concurrentes con la misma cantidad de memoria.
*   **Alta Disponibilidad (Resiliencia):** Si el servicio de pagos o de correos experimenta caídas o lentitud, los mensajes se encolan sin afectar la recepción de nuevos pedidos por parte de los usuarios.
*   **Optimización de Recursos (Costos):** Permite escalar horizontalmente solo los consumidores (workers) que requieren más capacidad de cómputo de manera independiente.

### Negativas
*   **Mayor Complejidad Operacional:** Se introduce un nuevo componente crítico de infraestructura (*message broker*) que requiere monitorización y mantenimiento.
*   **Consistencia Eventual:** Se pierde la consistencia fuerte (transacciones ACID tradicionales). El usuario recibe la confirmación de recepción, pero la confirmación final de pago e inventario ocurre de manera diferida, lo que requiere diseñar flujos de compensación (patrón Saga) en caso de fallos posteriores.

### Neutras
*   Se requerirá implementar observabilidad distribuida (Distributed Tracing) para rastrear el ciclo de vida completo de un pedido a través de los múltiples componentes asíncronos.
