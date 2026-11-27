### Requisitos No Funcionales

| ID | Requisito No Funcional | Descripción |
| :--- | :--- | :--- |
| RNF-01 | Extensibilidad de canales | Permitir agregar nuevos canales de notificación sin modificar el código del núcleo ni de las estrategias. |
| RNF-02 | Separación de capas | Mantener la lógica de negocio y el envío separados de `vista.consola` y `vista.gui` para que ambas usen el mismo núcleo. |
| RNF-03 | Organización y mantenibilidad | Estructurar el proyecto en Java por paquetes con responsabilidades claras (`modelo`, `canales`, `estrategias`, `nucleo`, `vista`). |
| RNF-04 | Testabilidad con JUnit | Contar con pruebas unitarias automatizadas en JUnit para validar fábricas, estrategias y el flujo de la fachada. |
| RNF-05 | Simulación en memoria | Ejecutar los envíos mediante servicios simulados y estructuras en memoria sin depender de servidores externos ni bases de datos pesadas. |