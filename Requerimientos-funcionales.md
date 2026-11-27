### Requisitos Funcionales

| ID | Requisito Funcional | Descripción |
| :--- | :--- | :--- |
| RF-01 | Registro de usuarios | Permitir registrar usuarios con identificador, nombre, contacto y preferencias de canales. |
| RF-02 | Selección de canal preferido | Definir un canal preferido por usuario y el conjunto de canales activos que acepta recibir. |
| RF-03 | Registro de plantillas | Permitir registrar y consultar plantillas de mensaje con asunto y cuerpo reutilizables. |
| RF-04 | Renderizado de variables | Reemplazar variables dinámicas (como `{{nombre}}`, `{{cuenta}}` y `{{detalle}}`) antes de enviar el mensaje. |
| RF-05 | Punto de entrada único | Exponer una operación centralizada para enviar notificaciones sin que las vistas conozcan los canales o estrategias. |
| RF-06 | Envío informativo | Enviar notificaciones priorizando el canal preferido del usuario si este se encuentra activo. |
| RF-07 | Envío urgente | Enviar notificaciones por todos los canales activos del usuario ante alertas de alta prioridad. |
| RF-08 | Reintentos ante fallo | Reintentar automáticamente el envío un número definido de veces cuando el canal simulado falle. |
| RF-09 | Historial en memoria | Guardar cada intento de envío con estado (enviado o fallido), canal, usuario y observación. |
| RF-10 | Consulta desde dos vistas | Permitir enviar notificaciones y consultar el historial tanto desde la consola como desde la interfaz gráfica. |
```[cite: 1, 2, 3]