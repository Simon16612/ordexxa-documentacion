# Ordexxa - Documento de Arquitectura de Software

**Universidad Católica de Oriente**  
**Programa:** Ingeniería de Sistemas  
**Materia:** Ingeniería de Software II  
**Docente:** Wider Farid  
**Integrante:** Simón Ochoa Ríos  
**Proyecto:** Ordexxa  
**Fecha de entrega:** 20 de mayo de 2026  

---

## Control de cambios y revisiones

| Versión | Fecha | Tipo | Descripción | Autor |
|---|---|---|---|---|
| 1.0 | 20/05/2026 | Creación | Documento de Arquitectura de Software de Ordexxa en formato README. | Simón Ochoa Ríos |

---

## Contenido

1. [Propósito del proyecto](#1-propósito-del-proyecto)
2. [Motivadores de la arquitectura](#2-motivadores-de-la-arquitectura)
3. [Tácticas y estrategias](#3-tácticas-y-estrategias)
4. [Modelo de contexto](#4-modelo-de-contexto)
5. [Arquetipo de solución/referencia](#5-arquetipo-de-soluciónreferencia)
6. [Arquitectura de solución/referencia](#6-arquitectura-de-soluciónreferencia)
7. [Línea base arquitectónica](#7-línea-base-arquitectónica)
8. [Justificación alternativa de solución](#8-justificación-alternativa-de-solución)
9. [Vistas de arquitectura del sistema](#9-vistas-de-arquitectura-del-sistema)

---

## 1. Propósito del proyecto

Ordexxa es una aplicación web orientada a apoyar la operación comercial de Importados Vape mediante la centralización de procesos relacionados con pedidos, ventas, inventario, productos, proveedores, usuarios internos, comprobantes de pago externos, reportes y trazabilidad.

El propósito principal del proyecto es reducir la dependencia de procesos manuales y dispersos, mejorar el control operativo del negocio y permitir que los usuarios internos consulten y registren información confiable para la toma de decisiones. La solución se enfoca en una microempresa y prioriza una primera versión realista, sin asumir la complejidad de plataformas empresariales más grandes.

La visión del producto se resume así: para Importados Vape y sus usuarios internos, Ordexxa es una aplicación web que permite organizar y controlar la operación comercial del negocio, facilitando el registro y seguimiento de pedidos, el control de inventario, la gestión de productos y proveedores, y la consulta de información clave para decidir con mayor oportunidad.

---

## 2. Motivadores de la arquitectura

Los motivadores de la arquitectura son los factores que condicionan las decisiones de diseño del sistema. En Ordexxa estos motivadores provienen de las restricciones técnicas, las restricciones de negocio, los atributos de calidad y las funcionalidades críticas del proyecto.

### 2.1 Restricciones técnicas

Las restricciones técnicas orientan la forma en que el sistema debe ser construido, desplegado, mantenido y protegido. En Ordexxa se prioriza una solución modular, limpia y viable para el alcance académico.

| Tipo | Restricción técnica | Justificación |
| --- | --- | --- |
| Prácticas de diseño | Se debe propender por la adopción de una arquitectura limpia y modular para el sistema. | Permite separar la lógica del negocio de Ordexxa, especialmente en pedidos, inventario, productos y usuarios. Esto facilita realizar cambios sin afectar todo el sistema y hace más viable su mantenimiento dentro del alcance académico. |
| Prácticas de diseño | Se debe propender por la aplicación de principios SOLID en el diseño y desarrollo del software. | Favorece que el sistema sea entendible, mantenible y extensible. En Ordexxa ayuda a organizar responsabilidades en gestión de pedidos, control de stock y administración de productos, reduciendo retrabajo en futuras mejoras. |
| Patrones de diseño | Se debe propender por la aplicación de patrones y principios de diseño que promuevan bajo acoplamiento y alta cohesión. | Ayuda a que los cambios en una parte del sistema no afecten innecesariamente otras. Esto es importante porque módulos como inventario, ventas y reportes están relacionados, pero no deben quedar fuertemente acoplados. |
| Implementación | Se debe propender por la aplicación de prácticas de código limpio, evitando código desordenado, duplicado y difícil de mantener. | Aporta legibilidad, reduce errores y facilita que el equipo continúe el desarrollo sin depender excesivamente de una sola persona. Es importante por el tiempo limitado del proyecto universitario. |
| Prácticas de diseño | Se debe propender por la construcción de componentes y módulos reutilizables dentro del sistema. | Reutilizar formularios, tablas, validaciones y componentes comunes acelera el desarrollo y mantiene coherencia entre pantallas como productos, proveedores, usuarios y pedidos. |
| Marco metodológico | Se debe propender por el uso de Scrum como marco de trabajo principal, complementado con prácticas ágiles ligeras tomadas de XP. | Permite trabajar en iteraciones cortas, validar avances frecuentes y ajustar el alcance según retroalimentación. Es adecuado porque ayuda a priorizar pedidos, inventario, usuarios y reportes básicos. |
| Metodológico | Se debe propender por mantener documentación mínima y viva durante el desarrollo del proyecto. | La documentación breve pero actualizada favorece continuidad, reduce confusiones y permite explicar decisiones técnicas ante revisión académica. |
| Prácticas DevOps | Se debe propender por la adopción de prácticas DevOps ligeras, apoyadas en control de versiones, integración continua y despliegues simples. | Permite detectar errores temprano, mejorar estabilidad y facilitar entregas incrementales. Es suficiente y más defendible que un esquema DevOps empresarial completo. |
| Prácticas DevOps | Se debe propender por la adopción selectiva de los 12 factores de aplicación, especialmente en configuración por entorno, dependencias declaradas y manejo de logs. | Ayuda a que el sistema sea más ordenado y portable entre ambientes de desarrollo y prueba, sin sobredimensionar la solución ni introducir complejidad innecesaria. |

### 2.2 Restricciones de negocio

Las restricciones de negocio representan reglas, políticas y condiciones reales de la operación de Importados Vape que la arquitectura debe respetar.

| Tipo | Restricción de negocio | Justificación | Plan de acción |
| --- | --- | --- | --- |
| Proceso / Operativa | La negociación comercial con el cliente se realiza fuera del sistema, principalmente por WhatsApp, y Ordexxa solo formaliza el pedido acordado. | La negociación no ocurre dentro de una plataforma de e-commerce sino de forma directa entre asesor y cliente. El sistema no debe reemplazar ese canal, sino registrar el resultado de la negociación. | Diseñar el módulo de pedidos para registrar condiciones negociadas, observaciones y evidencia opcional, sin incluir chat ni automatización comercial avanzada. |
| Proceso / Operativa | Ningún pedido se considera confirmado hasta que el negocio verifique el prepago realizado por el cliente. | El negocio trabaja bajo política de prepago para reducir riesgo de cartera y evitar despachos sin respaldo de pago. Esta es una regla central del flujo operativo. | Definir estados de pedido coherentes con esta política y exigir el registro del comprobante antes de pasar el pedido a procesado. |
| Alcance | Ordexxa no procesa pagos ni se integra con pasarelas; solo registra los datos del pago externo realizado por el cliente. | El negocio recibe pagos por transferencia o consignación externa. Incluir pasarela de pagos ampliaría demasiado el alcance y no responde a la necesidad inmediata. | Implementar un registro de comprobante con número de transacción, banco, fecha, valor y soporte adjunto opcional. |
| Proceso / Operativa | Ningún producto puede venderse por debajo del precio mínimo definido, salvo autorización explícita del administrador. | La empresa necesita proteger su margen de ganancia y evitar ventas por debajo del piso comercial. Esta restricción evita pérdidas y descuentos arbitrarios. | Validar el precio mínimo por producto y permitir excepciones solo a usuarios autorizados, dejando motivo registrado. |
| Proceso / Operativa | Al registrar un pedido en espera de pago, el sistema debe reservar las cantidades solicitadas del inventario. | El negocio vende al por mayor y necesita evitar sobreventa o promesas de stock que ya está comprometido en otros pedidos. | Manejar stock disponible y stock reservado como valores diferenciados dentro del flujo de pedidos. |
| Tiempo | Si el cliente no paga dentro del plazo definido, la reserva del pedido debe liberarse. | Mantener mercancía apartada por tiempo indefinido afecta la rotación del inventario y puede bloquear nuevas ventas. | Definir fecha límite de pago por pedido y liberar automáticamente la reserva cuando el pedido venza o sea cancelado. |
| Proceso / Operativa | Un pedido no puede marcarse como entregado si no tiene completos los datos básicos de entrega del cliente. | Para la empresa es indispensable asegurar trazabilidad mínima del despacho y reducir errores de entrega. | Validar antes del cierre del pedido la existencia de nombre, contacto, dirección y datos mínimos definidos por el negocio. |
| Proceso / Operativa | Las devoluciones aceptadas por garantía no generan devolución de dinero; se atienden mediante reposición o manejo del producto como defectuoso. | Esta política protege la liquidez del negocio y refleja una práctica comercial común en operaciones mayoristas con productos importados. | Registrar devoluciones con motivo y evidencia, y manejar la reposición o clasificación del producto en estado de garantía o defectuoso. |
| Humano | Las acciones sensibles del negocio deben estar restringidas por rol. | No todos los usuarios deben modificar precios, confirmar pagos, ajustar inventario o autorizar excepciones, porque eso afecta ingresos y control interno. | Definir roles mínimos como asesor, bodeguero, contador y administrador, con permisos diferenciados según responsabilidad. |

### 2.3 Atributos de calidad

Los atributos de calidad definen las propiedades que debe favorecer la arquitectura para que el sistema sea útil, mantenible, seguro y coherente con la operación esperada.

#### 2.3.1 Priorización de atributos de calidad

| Atributo de calidad | Prioridad |
| --- | --- |
| Experiencia de usuario / usabilidad | 1 |
| Confiabilidad | 2 |
| Disponibilidad | 3 |
| Rendimiento | 4 |
| Seguridad | 5 |
| Capacidad para ser mantenido | 6 |
| Escalabilidad | 7 |

#### 2.3.2 Ponderación por actores

![Mapa de empatía](./docs/assets/MapaDeEmpatia.png)

| Atributo | Administrador | Asesor comercial | Bodeguero | Cliente | Contador | Proveedor | Total | Ponderación |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Experiencia de usuario / usabilidad | 1 | 1 | 2 | 1 | 3 | 2 | 10 | 5.95% |
| Confiabilidad | 3 | 4 | 1 | 3 | 1 | 1 | 13 | 7.74% |
| Disponibilidad | 4 | 3 | 4 | 2 | 4 | 3 | 20 | 11.90% |
| Seguridad | 2 | 5 | 5 | 5 | 2 | 4 | 23 | 13.69% |
| Rendimiento | 5 | 2 | 3 | 4 | 5 | 5 | 24 | 14.29% |
| Capacidad para ser mantenido | 6 | 6 | 6 | 6 | 6 | 6 | 36 | 21.43% |
| Escalabilidad | 7 | 7 | 7 | 7 | 7 | 7 | 42 | 25.00% |

#### 2.3.3 Escenarios de calidad

| Atributo | Característica | Descripción característica | Escenario | Descripción escenario |
| --- | --- | --- | --- | --- |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0001 | Al crear un pedido nuevo, el asesor debe completar cliente, ítems y confirmación en máximo 3 pasos visibles, pudiendo retroceder sin perder datos. |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0002 | Al registrar el comprobante de pago de un pedido en espera de pago, el sistema debe mostrar un resumen previo y permitir confirmar la acción sin navegar por más de 2 pantallas. |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0004 | Si el precio negociado está por debajo del piso permitido, el sistema debe bloquear la acción y mostrar un mensaje claro indicando la causa y el rol requerido para autorizar la excepción. |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0006 | Al consultar pedidos, el usuario debe poder combinar estado y rango de fechas y mantener esos filtros al entrar y salir del detalle. |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0008 | Al cancelar un pedido o registrar una devolución por garantía, el sistema debe pedir confirmación explícita y luego mostrar el nuevo estado con un mensaje entendible. |
| Usabilidad | CAR-USA-001 | El sistema debe guiar la creación y confirmación de pedidos con pasos visibles, breves y coherentes para reducir la curva de aprendizaje del usuario operativo. | ESC-CAL-USA-0010 | La interfaz debe usar términos del negocio como “pedido”, “stock reservado”, “precio piso” y “comprobante de pago”, evitando etiquetas técnicas poco comprensibles para el usuario operativo. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0001 | Al crear un pedido en estado en espera de pago, el sistema debe reservar exactamente las cantidades solicitadas y reflejarlas como stock reservado sin generar valores negativos. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0002 | Al cancelar un pedido en espera de pago, el sistema debe liberar por completo la reserva de inventario y dejar trazabilidad de la causa de cancelación. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0004 | Si ocurre un timeout al confirmar un pedido y el usuario reintenta, el sistema debe devolver el estado real del pedido sin crear uno nuevo. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0006 | Si se interrumpe la conexión durante la creación de un pedido, al volver a entrar el usuario debe poder identificar si el pedido quedó guardado, pendiente o no fue creado. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0008 | El sistema no debe permitir marcar un pedido como entregado si no cuenta con datos de entrega o quedan cantidades pendientes por entregar. |
| Confiabilidad | CAR-CON-001 | El sistema debe mantener consistencia entre pedidos, reservas e inventario durante las operaciones transaccionales. | ESC-CAL-CON-0010 | Todo ajuste de inventario, devolución por garantía o cambio de estado de pedido debe dejar evidencia auditable consultable posteriormente. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0001 | Durante el horario operativo definido por la empresa, el sistema debe permitir iniciar sesión y acceder a pedidos e inventario con disponibilidad mensual igual o superior al 95%. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0002 | Durante una jornada normal, una caída de un servicio no debe impedir por más de 15 minutos las consultas básicas de productos y pedidos. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0004 | Durante una ventana de mantenimiento planificado, el sistema debe bloquear operaciones de escritura y mostrar un mensaje visible con la hora estimada de regreso. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0006 | Si ocurre un incidente en persistencia, el sistema debe poder entrar en modo solo lectura para permitir consultas mientras se restablece la escritura. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0008 | Si el job de vencimiento falla repetidamente, el sistema debe generar una alerta visible al responsable antes de que el stock reservado quede bloqueado por más de 30 minutos. |
| Disponibilidad | CAR-DIS-001 | El sistema debe estar disponible para las operaciones principales durante el horario de atención definido por la empresa. | ESC-CAL-DIS-0010 | Si la red se restablece luego de una consulta fallida, el usuario debe poder reintentar la operación sin reiniciar toda la navegación del módulo. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0001 | Al buscar un producto por SKU o texto sobre un catálogo de hasta 5.000 referencias, la primera página de resultados debe mostrarse en máximo 2 segundos. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0002 | Al consultar un pedido por número o cliente sobre un histórico de hasta 20.000 pedidos, el detalle debe abrir en máximo 2 segundos. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0004 | Al editar cantidades o descuentos de un pedido en espera de pago, el recálculo de subtotales, impuestos y total debe reflejarse en máximo 1 segundo. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0006 | Si el sistema detecta stock insuficiente al confirmar un pedido, debe informar la cantidad disponible en máximo 2 segundos. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0008 | La exportación a Excel de un reporte operativo de pedidos o inventario debe completarse en máximo 12 segundos para rangos de fechas típicos. |
| Rendimiento | CAR-REN-001 | El sistema debe responder con rapidez en las búsquedas y consultas más frecuentes del negocio. | ESC-CAL-REN-0010 | Durante un conteo cíclico de inventario, la consulta y creación de pedidos deben seguir respondiendo dentro de los tiempos máximos definidos. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0001 | Un usuario con credenciales válidas debe iniciar sesión y acceder solo a las funciones de su rol. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0002 | Después de 5 intentos fallidos consecutivos, la cuenta debe bloquearse temporalmente y quedar registrada la novedad en auditoría. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0004 | Un usuario sin permisos no debe poder eliminar, reabrir ni cancelar pedidos por acceso directo a URL o API. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0006 | Los adjuntos de comprobantes de pago o evidencias de negociación solo deben ser visibles para roles autorizados. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0008 | Cada cambio de estado de pedido, ajuste de inventario o autorización excepcional debe quedar registrado con quién lo hizo, qué cambió y cuándo. |
| Seguridad | CAR-SEG-001 | El sistema debe garantizar autenticación segura y manejo controlado de intentos de acceso. | ESC-CAL-SEG-0010 | Al cerrar sesión, el token activo debe invalidarse de inmediato para impedir seguir operando desde la misma sesión. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0001 | Cambiar el umbral de stock bajo de un producto debe poder hacerse desde parámetros del sistema sin modificar código ni afectar el histórico. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0002 | Cambiar la regla de redondeo del total del pedido debe poder configurarse sin rehacer el módulo de pedidos. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0004 | Si se agrega un nuevo campo obligatorio al registro de clientes, el cambio debe afectar solo el módulo de terceros y sus validaciones asociadas. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0006 | Antes de publicar cambios en permisos, debe existir una validación automatizada que confirme que cada rol conserva sus restricciones principales. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0008 | Si un usuario reporta un error al procesar un pedido, el sistema debe permitir rastrear el evento mediante logs y auditoría sin revisar manualmente la base completa. |
| Capacidad para ser mantenido | CAR-MAN-001 | Las reglas de negocio parametrizables deben cambiarse sin rehacer el código del sistema. | ESC-CAL-MAN-0010 | La incorporación de un nuevo reporte operativo debe poder hacerse sin duplicar reglas de negocio ya implementadas en pedidos o inventario. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0001 | Si el catálogo crece de 500 a 5.000 productos, la búsqueda por SKU o texto debe mantenerse dentro de los tiempos definidos para rendimiento. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0002 | Si el histórico crece de 2.000 a 20.000 pedidos, las consultas operativas principales deben seguir funcionando sin requerir rediseño del módulo. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0004 | Si varios asesores y el bodeguero operan al mismo tiempo sobre el mismo catálogo, el sistema debe seguir controlando reservas y stock sin inconsistencias ni bloqueos prolongados. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0006 | La exportación de reportes debe poder manejar volúmenes mayores de registros sin impedir que el resto de usuarios continúe operando. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0008 | Si la bitácora alcanza decenas de miles de eventos, la consulta filtrada por fecha o usuario debe seguir siendo usable para auditoría interna. |
| Escalabilidad | CAR-ESCA-001 | La solución debe soportar crecimiento moderado del catálogo y del histórico transaccional sin rediseño inmediato. | ESC-CAL-ESCA-0010 | La incorporación de nuevos reportes operativos debe apoyarse en la arquitectura actual sin duplicar estructuras de datos principales. |

#### 2.3.4 Escenarios priorizados para decisiones de diseño

| Prioridad | Código | Atributo | Descripción escenario |
| --- | --- | --- | --- |
| 1 | ESC-CAL-CON-0001 | Confiabilidad | Al crear un pedido en estado en espera de pago, el sistema debe reservar exactamente las cantidades solicitadas y reflejarlas como stock reservado sin generar valores negativos. |
| 2 | ESC-CAL-SEG-0008 | Seguridad | Cada cambio de estado de pedido, ajuste de inventario o autorización excepcional debe quedar registrado con quién lo hizo, qué cambió y cuándo. |
| 3 | ESC-CAL-CON-0003 | Confiabilidad | Si el usuario presiona más de una vez “Procesar pedido”, el sistema debe registrar una sola confirmación de pago y descontar el stock una sola vez. |
| 4 | ESC-CAL-REN-0005 | Rendimiento | Al procesar un pedido con comprobante válido, el cambio a estado procesado y el descuento del stock reservado deben completarse en máximo 4 segundos. |
| 5 | ESC-CAL-SEG-0003 | Seguridad | Un bodeguero o asesor no debe poder autorizar ventas por debajo del precio piso; solo un administrador puede hacerlo registrando el motivo. |
| 6 | ESC-CAL-USA-0001 | Usabilidad | Al crear un pedido nuevo, el asesor debe completar cliente, ítems y confirmación en máximo 3 pasos visibles, pudiendo retroceder sin perder datos. |
| 7 | ESC-CAL-DIS-0008 | Disponibilidad | Si el job de vencimiento falla repetidamente, el sistema debe generar una alerta visible al responsable antes de que el stock reservado quede bloqueado por más de 30 minutos. |
| 8 | ESC-CAL-REN-0007 | Rendimiento | Un reporte mensual de ventas con top productos y clientes frecuentes debe generarse en pantalla en máximo 8 segundos. |
| 9 | ESC-CAL-CON-0007 | Confiabilidad | Un pedido no debe pasar a procesado si el valor registrado del comprobante de pago es menor al total del pedido. |
| 10 | ESC-CAL-REN-0001 | Rendimiento | Al buscar un producto por SKU o texto sobre un catálogo de hasta 5.000 referencias, la primera página de resultados debe mostrarse en máximo 2 segundos. |

#### 2.3.5 Especificación de escenarios priorizados

| Código | Nombre | Objetivo | Criterio de éxito | Medida de respuesta |
| --- | --- | --- | --- | --- |
| ESC-CAL-CON-0001 | Crear pedido en espera de pago reservando stock de forma consistente | Asegurar que la creación de un pedido reserve exactamente las cantidades solicitadas y mantenga coherencia entre el pedido y el inventario. | El pedido queda en estado en espera de pago, el stock reservado coincide con las cantidades solicitadas, no se generan valores negativos y la operación queda trazada. | En el 100% de los casos válidos, la cantidad reservada coincide exactamente con lo pedido, el stock no queda negativo y la confirmación es visible en máximo 3 segundos. |
| ESC-CAL-SEG-0008 | Registrar auditoría completa de cambios críticos | Garantizar que las acciones críticas del negocio queden registradas con suficiente detalle para control interno y revisión posterior. | Cada cambio crítico genera un registro consultable con usuario, fecha, hora, entidad afectada, acción y detalle del cambio. | El 100% de las acciones críticas definidas generan auditoría en la misma operación; el registro puede consultarse por filtros en máximo 2 segundos. |
| ESC-CAL-CON-0003 | Evitar duplicados al procesar un pedido por reintento | Prevenir duplicados cuando el usuario reintenta procesar un pedido por doble clic, latencia o reconexión. | Aunque existan múltiples intentos sobre la misma operación, solo queda un pedido procesado y un descuento real de inventario. | Solo se crea un resultado final por pedido; el stock se descuenta una sola vez; los reintentos quedan asociados al mismo pedido y la respuesta se entrega en máximo 4 segundos. |
| ESC-CAL-REN-0005 | Procesar pedido confirmado en máximo 4 segundos | Mantener un flujo ágil al confirmar pedidos para no frenar la atención comercial ni la actualización de inventario. | El pedido pasa a estado procesado, el stock reservado se descuenta y el usuario recibe confirmación dentro del tiempo esperado. | En al menos el 95% de los casos con hasta 15 líneas por pedido, la operación completa finaliza en 4 segundos o menos. |
| ESC-CAL-SEG-0003 | Autorizar precio por debajo del piso solo con rol administrador | Proteger la política comercial de la empresa evitando que usuarios no autorizados vendan por debajo del precio mínimo definido. | Los usuarios sin privilegio no pueden guardar el pedido con un precio inferior al piso; si existe autorización, queda con motivo y trazabilidad. | El 100% de los intentos no autorizados son bloqueados; el 100% de las excepciones autorizadas exigen motivo y quedan auditadas. |
| ESC-CAL-USA-0001 | Crear pedido en máximo 3 pasos visibles | Reducir la curva de aprendizaje y facilitar que el asesor complete el flujo principal sin ayuda constante. | El asesor crea el pedido recorriendo solo los pasos Cliente, Ítems y Confirmación, sin perder información al retroceder. | El flujo principal se completa en máximo 3 pasos visibles; al menos el 90% de usuarios de prueba lo termina en el primer intento sin ayuda externa. |
| ESC-CAL-DIS-0008 | Detectar y recuperar fallo del job de vencimiento de reservas | Evitar que el stock quede bloqueado por reservas vencidas cuando falla el proceso automático que cancela pedidos no pagados. | Ante fallos repetidos del job, el sistema reintenta, alerta al responsable y evita que el bloqueo de stock supere el umbral definido. | Se realiza al menos un reintento automático; la alerta se genera antes de 30 minutos de bloqueo de stock; no se duplican cancelaciones ni liberaciones. |
| ESC-CAL-REN-0007 | Generar reporte mensual de ventas en máximo 8 segundos | Entregar información oportuna para la toma de decisiones sin obligar a esperas excesivas en el módulo de reportes. | El reporte mensual se muestra con los totales, top productos y clientes frecuentes dentro del tiempo máximo definido. | En al menos el 95% de las consultas de un mes calendario, el reporte en pantalla se genera en 8 segundos o menos y sin inconsistencias en los totales. |
| ESC-CAL-CON-0007 | Bloquear procesamiento cuando el pago es insuficiente | Asegurar que un pedido solo pase a estado procesado cuando el valor pagado cubra el total definido por el sistema. | Los pedidos con monto pagado insuficiente permanecen en estado en espera de pago y no generan descuento de inventario. | El 100% de los pedidos con pago insuficiente quedan bloqueados; el stock reservado no se consume y el mensaje al usuario aparece de inmediato. |
| ESC-CAL-REN-0001 | Buscar productos sobre 5.000 referencias en máximo 2 segundos | Mantener una búsqueda ágil del catálogo cuando el negocio crezca de manera moderada y siga siendo operable en el día a día. | La primera página de resultados relevantes aparece dentro del tiempo esperado y permite continuar la operación sin demora. | En al menos el 95% de las búsquedas típicas, la primera página aparece en 2 segundos o menos y los resultados corresponden al criterio de búsqueda. |

### 2.4 Funcionalidades críticas

Las funcionalidades críticas son las capacidades que tienen mayor impacto sobre la operación del negocio y que condicionan decisiones de arquitectura, persistencia, seguridad, validación y experiencia de usuario.

| Identificador | Requisito funcional | Justificación | Observación |
| --- | --- | --- | --- |
| RF-010 | El sistema debe restringir el acceso a módulos y acciones según el rol y los permisos asignados al usuario autenticado. | Es crítica porque garantiza la separación de funciones entre administración, ventas, bodega y consulta de reportes. Si este control falla, cualquier usuario podría alterar pedidos, inventario o información sensible sin autorización. | Debe aplicarse tanto en la interfaz como en el servidor para evitar accesos indebidos por manipulación de rutas o acciones directas. |
| RF-054 | El sistema debe mostrar alertas visibles de stock bajo a los usuarios autorizados. | Es crítica porque convierte el inventario en una herramienta útil para la operación diaria. Sin alertas visibles, la empresa puede detectar tarde el desabastecimiento y perder ventas por ausencia de reposición oportuna. | Para el MVP basta con alertas dentro del sistema; no es necesario implementar notificaciones externas complejas. |
| RF-060 | El sistema debe reservar automáticamente el stock de cada producto incluido en un pedido en espera de pago. | Es crítica porque evita la sobreventa mientras el cliente completa el prepago. La reserva temporal del inventario es una regla central del negocio y afecta directamente la confiabilidad del sistema. | Debe manejar correctamente pedidos simultáneos sobre el mismo producto para no comprometer la disponibilidad real. |
| RF-063 | El sistema debe impedir registrar precios por debajo del precio mínimo del producto. | Es crítica porque protege el margen comercial de la empresa y formaliza una política de negocio que hoy puede incumplirse fácilmente en la operación manual. | Las excepciones deben quedar restringidas a usuarios autorizados y con motivo obligatorio para mantener trazabilidad. |
| RF-066 | El sistema debe calcular automáticamente el subtotal, los descuentos, los impuestos y el total general del pedido. | Es crítica porque la credibilidad del sistema depende de que los montos del pedido sean correctos. Un error en subtotales, descuentos, impuestos o total afecta el cobro, la validación del pago y la confianza del negocio. | Debe mantenerse una misma lógica de cálculo en creación, edición, consulta y exportación del pedido. |
| RF-069 | El sistema debe permitir registrar el comprobante de pago externo del pedido con referencia, banco, fecha, valor y adjunto opcional. | Es crítica porque el pago se realiza por fuera del sistema y este requisito funciona como puente entre la negociación externa y la confirmación interna del pedido. | No implica pasarela de pago; solo exige registrar evidencia suficiente para soportar la validación del prepago. |
| RF-070 | El sistema debe impedir procesar un pedido si el valor pagado registrado es inferior al total exigido por la política vigente. | Es crítica porque impide confirmar ventas sin respaldo de pago suficiente. Si esta validación falla, el sistema podría procesar pedidos que no cumplen la política comercial definida por la empresa. | Debe quedar clara la regla del MVP: no se procesan pedidos con pago insuficiente salvo que exista una política de abonos explícitamente habilitada. |
| RF-072 | El sistema debe descontar del inventario el stock previamente reservado al procesar el pedido. | Es crítica porque sincroniza la confirmación de la venta con la salida real del inventario. Si el descuento de stock no ocurre en el momento correcto, se distorsionan la disponibilidad y la trazabilidad de la operación. | Conviene tratar esta acción como parte de la misma operación de procesamiento del pedido para evitar inconsistencias. |
| RF-074 | El sistema debe permitir consultar pedidos por número, cliente, fecha, estado o responsable y mostrar su detalle completo. | Es crítica porque Ordexxa debe convertirse en la fuente interna de verdad sobre lo negociado, pagado, entregado y modificado. Sin una consulta completa del pedido, la trazabilidad del negocio queda incompleta. | La consulta debe mostrar información útil de operación, no solo un listado básico; por eso el detalle del pedido es determinante. |
| RF-077 | El sistema debe cancelar automáticamente los pedidos cuya fecha límite de pago haya vencido. | Es crítica porque libera automáticamente unidades que no deben seguir bloqueadas por pedidos vencidos. Sin este comportamiento, el inventario disponible pierde confiabilidad y se afecta la capacidad de venta. | Puede resolverse con una tarea programada simple y defendible para el alcance del proyecto. |
| RF-088 | El sistema debe permitir generar reportes de ingresos y cantidad de pedidos procesados por día, semana o mes. | Es crítica porque aporta el valor gerencial del sistema más allá del registro operativo. Permite convertir la información diaria de ventas en insumos concretos para seguimiento y toma de decisiones. | Debe priorizar filtros simples por día, semana y mes antes de pensar en analítica avanzada o tableros complejos. |
| RF-099 | El sistema debe permitir al administrador registrar proveedores, ingresando información como nombre, tipo y número de documento, datos de contacto, ubicación y productos asociados, validando los campos obligatorios y generando un identificador único para cada proveedor. | El registro de proveedores es crítico porque permite mantener actualizada la fuente de abastecimiento del inventario, lo cual impacta directamente la disponibilidad de productos y la continuidad del negocio. | Se debe garantizar que solo usuarios con rol administrador puedan registrar proveedores y que la información ingresada cumpla validaciones de integridad, evitando duplicados o datos incompletos. |

---

## 3. Tácticas y estrategias

Las tácticas y estrategias arquitectónicas son decisiones concretas que permiten responder a los motivadores de arquitectura. Para Ordexxa se adoptan tácticas enfocadas en seguridad, mantenibilidad, confiabilidad, rendimiento y trazabilidad.

| Táctica / estrategia | Atributos que apoya | Aplicación en Ordexxa |
| --- | --- | --- |
| API Gateway como entrada única | Seguridad, mantenibilidad | El frontend consume las APIs a través de Spring Cloud Gateway, evitando exponer directamente el backend. |
| WAF perimetral | Seguridad, disponibilidad | Cloudflare WAF filtra tráfico malicioso antes de que llegue a la aplicación. |
| Autenticación y autorización federada | Seguridad | Keycloak gestiona usuarios, roles y tokens para restringir acciones sensibles. |
| Validación de entrada y reglas de negocio | Confiabilidad, seguridad | El backend valida datos obligatorios, precio mínimo, pagos suficientes y stock disponible antes de modificar estados del negocio. |
| Transacciones en persistencia | Confiabilidad | PostgreSQL y Spring Data JPA soportan operaciones consistentes sobre pedidos, reservas, inventario y auditoría. |
| Caché de datos consultados con frecuencia | Rendimiento | Redis puede optimizar consultas repetitivas de catálogos, parámetros o información de apoyo. |
| Observabilidad | Disponibilidad, confiabilidad | Actuator, Prometheus y Grafana permiten monitorear estado, métricas y fallos operativos. |
| CI/CD y análisis estático | Mantenibilidad | GitHub Actions y Sonar apoyan integración continua, revisión de calidad y entregas controladas. |
| Catálogo de mensajes e internacionalización | Usabilidad, mantenibilidad | Spring MessageSource centraliza mensajes del sistema, errores y textos operativos. |
| Arquitectura limpia y separación por capas | Mantenibilidad, escalabilidad | El diseño separa dominio, aplicación, infraestructura, frontend y persistencia para reducir acoplamiento. |

---

## 4. Modelo de contexto

El modelo de contexto describe el sistema en relación con los actores, sistemas externos y componentes de apoyo con los que interactúa. En Ordexxa el centro de la solución es una aplicación web que permite a los usuarios internos operar pedidos, inventario, productos, proveedores y reportes.

| Elemento de contexto | Tipo | Relación con Ordexxa |
| --- | --- | --- |
| Administrador | Actor principal | Gestiona usuarios, proveedores, productos, reglas de negocio, reportes y autorizaciones sensibles. |
| Asesor comercial | Actor principal | Registra pedidos, consulta productos, registra comprobantes externos y realiza seguimiento comercial. |
| Bodeguero | Actor principal | Apoya el control de inventario, existencias, entregas y movimientos operativos. |
| Contador | Actor de consulta | Consulta reportes, trazabilidad y datos de soporte para revisión financiera interna. |
| Cliente | Actor indirecto | Realiza negociación externa y se beneficia de mayor orden en seguimiento de pedidos. |
| Proveedor | Actor indirecto | Se registra como fuente de abastecimiento relacionada con productos e inventario. |
| Frontend Web Ordexxa | Sistema desarrollado | Interfaz web usada por los usuarios internos. |
| API Gateway | Componente de acceso | Centraliza el consumo de APIs y enruta hacia el backend. |
| Backend Ordexxa | Sistema desarrollado | Contiene la lógica de negocio, reglas, APIs, validaciones y trazabilidad. |
| Base de datos SQL | Componente de datos | Almacena clientes, proveedores, productos, pedidos, inventario, comprobantes, usuarios y auditoría. |
| Identity Provider | Servicio adoptado | Gestiona autenticación y autorización basada en roles. |
| Notification Gateway | Servicio adoptado | Permite enviar notificaciones operativas por correo. |

---

## 5. Arquetipo de solución/referencia

El arquetipo de solución representa la estructura de alto nivel sin amarrarla completamente a productos concretos. Permite explicar qué tipos de bloques arquitectónicos necesita Ordexxa para responder a los motivadores del sistema.

![Arquetipo de solución/referencia](./docs/assets/ArquetipoDeReferencia.png)

| Componente arquitectónico | Justificación | Tipo de adquisición |
| --- | --- | --- |
| CDN | Entrega contenido estático del frontend con menor latencia y apoya rendimiento y disponibilidad. | Adoptado |
| Blob Storage | Aloja recursos estáticos y adjuntos opcionales de forma simple y de bajo costo. | Adoptado |
| Frontend Web Ordexxa | Interfaz web para usuarios internos, orientada a pedidos, inventario, productos, proveedores y reportes. | Desarrollo propio |
| Web Application Firewall (WAF) | Protege la entrada web frente a tráfico malicioso antes de llegar al Gateway. | Adoptado |
| API Gateway | Centraliza el acceso a las APIs y evita exponer directamente el backend. | Desarrollo propio |
| Identity and Access Management | Gestiona autenticación, autorización y roles para acciones sensibles. | Adoptado |
| CI/CD Pipeline | Automatiza construcción, pruebas y entregas controladas. | Adoptado |
| Monitoring Platform | Permite observar disponibilidad, errores y métricas operativas. | Adoptado |
| Container / Container Management | Empaqueta y orquesta servicios de forma reproducible y portable. | Adoptado |
| Ordexxa Back End | Núcleo funcional que procesa reglas de negocio, APIs, validaciones, persistencia y trazabilidad. | Desarrollo propio |
| Cache de datos | Optimiza consultas frecuentes de catálogos, parámetros y datos de apoyo. | Adoptado |
| Parameter Catalog | Centraliza parámetros configurables como umbrales, tiempos y reglas. | Adoptado |
| Email Notification Gateway | Canal de notificación operativa para alertas y eventos del sistema. | Adoptado |
| Key Vault | Protege secretos, API keys y cadenas de conexión fuera del código fuente. | Adoptado |
| Message Catalog | Centraliza mensajes, textos de error y comunicación operativa del sistema. | Desarrollo propio |
| Database Server / Ordexxa Database SQL | Almacena datos transaccionales de terceros, productos, pedidos, inventario y auditoría. | Adoptado / Desarrollo propio |

---

## 6. Arquitectura de solución/referencia

La arquitectura de solución concreta los componentes del arquetipo en tecnologías y servicios seleccionados para Ordexxa. Esta arquitectura mantiene una separación clara entre frontend, gateway, backend, persistencia, seguridad, observabilidad y servicios de apoyo.

![Arquitectura de solución/referencia](./docs/assets/ArquitecturaDeReferencia.png)

| Tipo | Componente | Tecnología | Versión | Justificación |
| --- | --- | --- | --- | --- |
| Adoptado | Web Application Firewall (WAF) | Cloudflare WAF | Free Tier | Protección perimetral para tráfico malicioso y OWASP Top 10. |
| Adoptado | Content Delivery Network (CDN) | Cloudflare CDN | Free Tier | Entrega rápida de contenido estático del frontend. |
| Adoptado | Blob Storage | Cloudflare R2 | Free Tier | Almacenamiento de archivos estáticos y adjuntos opcionales. |
| Adoptado | Identity and Access Management | Keycloak | 24.x | Autenticación, JWT/OAuth2, autorización y roles. |
| Adoptado | CI/CD Pipeline | GitHub Actions | Hosted Runners | Integración continua, pruebas y despliegues controlados. |
| Adoptado | Monitoring Platform | Prometheus + Grafana | Prometheus 2.x / Grafana 10.x | Métricas, monitoreo y visualización operativa. |
| Adoptado | Container Management | Docker Compose | 2.x | Orquestación local simple para servicios de apoyo. |
| Adoptado | Container | Docker Engine | 25.x | Empaquetado reproducible del backend y servicios. |
| Adoptado | Cache de datos | Redis | 7.x | Caché para consultas frecuentes y datos de apoyo. |
| Adoptado | Parameter Catalog | Spring configuration / application.yml | Spring Boot 4.0.6 | Parámetros externalizables por ambiente. |
| Adoptado | Email Notification Gateway | Resend | API v1 | Notificaciones de correo para eventos operativos. |
| Adoptado | Key Vault | HashiCorp Vault | Community Edition 1.17.x | Gestión segura de secretos y credenciales. |
| Adoptado | Database Server | Railway | Free Tier | Hospedaje gestionado para PostgreSQL en ambiente académico. |
| Desarrollo propio | Frontend Web Ordexxa | React + Vite + TypeScript | React 18.x / Vite 5.x / TypeScript 5.x | Interfaz web para operación interna del negocio. |
| Desarrollo propio | API Gateway | Spring Cloud Gateway | 4.1.x | Entrada controlada hacia APIs del backend. |
| Desarrollo propio | Ordexxa Back End | Spring Boot + Java | Spring Boot 4.0.6 / Java 26 | Lógica de negocio, APIs REST, persistencia, validaciones y trazabilidad. |
| Desarrollo propio | Message Catalog | Spring MessageSource | Spring Framework 7 | Mensajes, textos y respuestas consistentes del sistema. |
| Desarrollo propio | Ordexxa Database SQL | PostgreSQL | 16.x | Persistencia relacional con transacciones e integridad referencial. |
| Herramienta | Gestor backend | Apache Maven | 3.9.x | Gestión de dependencias y empaquetado del backend. |
| Herramienta | Gestor frontend | npm | 10.x | Gestión de dependencias del frontend React. |

---

## 7. Línea base arquitectónica

La línea base arquitectónica define los elementos mínimos que deben orientar la implementación del sistema. En Ordexxa se adopta una línea base alineada con arquitectura limpia, APIs REST, seguridad por roles, observabilidad, CI/CD y separación de responsabilidades.

### 7.1 Línea base arquitectónica de componentes

| Elemento de línea base | Aplicación en Ordexxa |
| --- | --- |
| Seguridad de secretos | Key Vault para credenciales, cadenas de conexión y llaves sensibles. |
| CI/CD y DevOps | GitHub Actions para compilar, probar y facilitar entregas controladas. |
| Análisis estático | Sonar para control de calidad del código y detección temprana de defectos. |
| Identity Provider | Keycloak para autenticación, autorización y roles. |
| API Gateway | Spring Cloud Gateway como entrada única a las APIs del backend. |
| WAF | Cloudflare WAF como protección perimetral. |
| Monitoreo e instrumentación | Prometheus, Grafana y Actuator para métricas y health checks. |
| Notification Gateway | Resend para notificaciones de correo relacionadas con eventos operativos. |
| Catálogos | Catálogo de mensajes, parámetros y notificaciones para textos y configuraciones controladas. |
| Buenas prácticas | Clean Architecture, Clean Code, SOLID, separación de responsabilidades y bajo acoplamiento. |
| APIs REST | Servicios REST documentados con Swagger/OpenAPI y consumidos a través del Gateway. |
| Seguridad de APIs | HTTPS, autorización de consumo, validación de entrada y controles OWASP. |
| Caché | Redis para datos consultados con alta frecuencia. |

#### 7.1.1 Componente Backend

| Elemento | Decisión para Ordexxa | Motivación |
| --- | --- | --- |
| Lenguaje | Java 26 | Alineación con la línea base trabajada en clase y con el ecosistema Spring. |
| Framework principal | Spring Boot 4.0.6 | Permite construir APIs, gestionar dependencias y configurar el backend de forma productiva. |
| Framework base | Spring Framework 7 | Provee inyección de dependencias, configuración y ciclo de vida de componentes. |
| API REST | spring-boot-starter-webmvc | Expone endpoints HTTP para interacción con frontend y API Gateway. |
| Soporte reactivo | spring-boot-starter-webflux | Permite adoptar flujos reactivos cuando el caso de uso lo justifique. |
| Persistencia | spring-boot-starter-data-jpa | Implementa acceso a datos relacional mediante repositorios y entidades. |
| Base de datos | PostgreSQL | Soporta transacciones, integridad referencial y consistencia para pedidos e inventario. |
| Construcción | Maven | Gestiona dependencias, compilación y empaquetado del backend. |

#### 7.1.2 Componente Frontend

| Elemento | Decisión para Ordexxa | Motivación |
| --- | --- | --- |
| Framework de interfaz | React 18 | Construcción de interfaz web reactiva basada en componentes. |
| Herramienta de construcción | Vite 5 | Desarrollo local rápido y build eficiente del frontend. |
| Lenguaje | TypeScript 5 | Contratos de datos más claros y menor riesgo de errores en frontend. |
| Gestión de rutas | React Router | Navegación entre módulos como pedidos, inventario, productos, proveedores y reportes. |
| Cliente HTTP | Axios o Fetch centralizado | Consumo del API Gateway desde un punto controlado. |
| Internacionalización / mensajes | i18n / catálogo de mensajes | Consistencia terminológica y preparación para textos centralizados. |

### 7.2 Estilos y patrones arquitectónicos adoptados

#### 7.2.1 Arquitectura limpia

**Nombre:** Clean Architecture.  
**Problema:** Evitar que reglas de negocio de pedidos, proveedores, inventario y reportes dependan directamente de frameworks, bases de datos o detalles externos.  
**Solución/Motivación:** Separar dominio, casos de uso, puertos e infraestructura, de forma que el núcleo del negocio pueda evolucionar con menor acoplamiento.

#### 7.2.2 Arquitectura por capas

**Nombre:** Arquitectura por capas.  
**Problema:** Separar responsabilidades entre presentación, aplicación, dominio, infraestructura y datos.  
**Solución/Motivación:** Organizar backend y frontend en capas entendibles para facilitar mantenimiento, pruebas y evolución del código.

#### 7.2.3 API Gateway

**Nombre:** Gateway Pattern.  
**Problema:** Evitar que el frontend consuma directamente el backend y distribuir controles de acceso en múltiples puntos.  
**Solución/Motivación:** Centralizar la entrada a las APIs, el enrutamiento, la validación de seguridad y el control de tráfico.

#### 7.2.4 Repositorio y adaptadores

**Nombre:** Repository Pattern y Adapter Pattern.  
**Problema:** Evitar que los casos de uso dependan directamente de JPA, PostgreSQL o servicios externos.  
**Solución/Motivación:** Definir contratos de acceso desde la aplicación e implementar detalles técnicos en infraestructura.

#### 7.2.5 Componentes reutilizables de frontend

**Nombre:** Component-Based UI.  
**Problema:** Evitar duplicar formularios, botones, tablas, validaciones y estructuras visuales en cada módulo.  
**Solución/Motivación:** Construir componentes reutilizables en React para mantener consistencia, velocidad de desarrollo y facilidad de cambio.

---

## 8. Justificación alternativa de solución

La alternativa de solución seleccionada para Ordexxa consiste en una aplicación web separada en frontend, API Gateway, backend, base de datos relacional y servicios de apoyo para seguridad, observabilidad, caché, notificaciones y gestión de secretos.

### 8.1 Justificación

Esta alternativa responde al problema operativo de Importados Vape porque centraliza información dispersa y permite gestionar pedidos, proveedores, inventario, productos y reportes desde una aplicación web. La separación entre frontend, backend y base de datos permite mantener responsabilidades claras, mientras que el API Gateway y el Identity Provider refuerzan la seguridad de acceso.

La solución también es coherente con el alcance académico porque aprovecha tecnologías ampliamente documentadas, gratuitas o de bajo costo, sin exigir infraestructura empresarial compleja.

### 8.2 Ventajas

| Ventaja | Explicación |
| --- | --- |
| Modularidad | La separación por capas y componentes permite evolucionar módulos sin afectar todo el sistema. |
| Seguridad | WAF, API Gateway, Keycloak, roles y validaciones reducen exposición y accesos indebidos. |
| Trazabilidad | Auditoría, logs, métricas y reglas transaccionales ayudan a reconstruir operaciones críticas. |
| Mantenibilidad | Clean Architecture, SOLID, CI/CD y análisis estático favorecen una base de código controlada. |
| Viabilidad académica | La arquitectura demuestra buenas prácticas sin exigir infraestructura empresarial compleja. |
| Experiencia de usuario | React y Vite permiten construir una interfaz web ágil, clara y reactiva. |

### 8.3 Desventajas

| Desventaja | Mitigación |
| --- | --- |
| Mayor cantidad de componentes a configurar | Priorizar implementación incremental y documentar cada servicio usado. |
| Curva de aprendizaje de seguridad federada | Iniciar con roles mínimos y reglas claras para acciones sensibles. |
| Riesgo de complejidad en el API Gateway | Mantener rutas simples y filtros justificados por seguridad y acceso. |
| Dependencia de servicios externos | Usar capas gratuitas, alternativas open source y configuración por entorno. |
| Esfuerzo adicional de observabilidad | Empezar con métricas básicas de salud, errores y tiempos de respuesta. |

---

## 9. Vistas de arquitectura del sistema

Las vistas de arquitectura muestran el sistema desde distintas perspectivas para entender su propósito funcional, su organización lógica, su implementación, sus procesos de interacción y su despliegue.

### 9.1 Vista Funcional / Vista de Escenarios / Vista de Casos de Uso

Esta vista explica qué necesita resolver Ordexxa desde el punto de vista del negocio y de los usuarios. La operación principal gira alrededor de registrar proveedores, gestionar productos, controlar inventario, crear pedidos, registrar comprobantes externos, procesar pedidos y consultar reportes.

#### 9.1.1 Modelo de procesos del negocio

| Proceso | Descripción |
| --- | --- |
| Gestión de proveedores | Registrar, consultar, actualizar e inactivar proveedores asociados al abastecimiento. |
| Gestión de catálogo | Administrar productos, categorías, marcas, precios, IVA y estado. |
| Gestión de inventario | Controlar stock disponible, stock reservado, recepciones, ajustes, conteos y alertas. |
| Gestión de pedidos | Crear pedidos, reservar stock, validar precios, registrar comprobantes, procesar, entregar y cancelar. |
| Gestión de reportes | Consultar ingresos, pedidos procesados, productos destacados, clientes frecuentes y stock bajo. |
| Seguridad y auditoría | Autenticar usuarios, restringir acciones por rol y conservar evidencia de cambios críticos. |

#### 9.1.2 Modelado de dominio

El modelado de dominio permite reconocer los conceptos centrales del negocio y su responsabilidad dentro de la solución.

| Objeto de dominio | Responsabilidad principal |
| --- | --- |
| Proveedor | Fuente de abastecimiento con identificación, contacto, ubicación y productos asociados. |
| Cliente | Tercero comercial relacionado con pedidos, direcciones de entrega e historial. |
| Producto | Artículo comercializado con categoría, marca, costo, precio, precio mínimo, IVA y estado. |
| Inventario | Control de cantidades disponibles, reservadas, movimientos, ajustes y alertas. |
| Pedido | Formalización de la negociación, líneas, estados, totales, comprobantes y entrega. |
| Comprobante externo | Evidencia de pago realizado fuera del sistema. |
| Usuario interno | Persona con acceso al sistema y permisos según rol. |
| Auditoría | Registro de acciones críticas, cambios de estado y movimientos relevantes. |

#### 9.1.3 Modelo de contextos

El modelo de contextos acotados separa el dominio en áreas de responsabilidad para evitar mezclar reglas de negocio diferentes dentro de un mismo módulo.

##### 9.1.3.1 Diagrama

| Contexto | Intención | Relación principal |
| --- | --- | --- |
| Terceros | Gestiona clientes, proveedores y usuarios internos. | Alimenta pedidos, compras, seguridad y reportes. |
| Catálogo | Administra productos, categorías, marcas y precios mínimos. | Es consultado por pedidos, inventario y reportes. |
| Inventario | Controla disponibilidad, reservas, ajustes, recepciones y alertas. | Se actualiza al crear, procesar, cancelar o ajustar pedidos. |
| Pedidos | Orquesta creación, validación, comprobantes, procesamiento, entrega y cancelación. | Consume catálogo, inventario, terceros, seguridad y auditoría. |
| Reportes | Consulta información consolidada para análisis operativo. | Lee datos de pedidos, inventario, terceros y productos. |
| Seguridad | Autentica, autoriza y audita acciones sensibles. | Opera de forma transversal sobre los demás contextos. |

##### 9.1.3.2 Documentación contextos

Cada contexto agrupa reglas y datos relacionados: terceros concentra clientes, proveedores y usuarios; catálogo administra productos y precios; inventario protege disponibilidad y reservas; pedidos orquesta la operación comercial; reportes consolida información; seguridad controla accesos y auditoría transversal.

#### 9.1.4 Modelo de mapeo de contextos

El mapeo de contextos muestra cómo se comunican los contextos y qué dependencia existe entre ellos.

##### 9.1.4.1 Diagrama

| Relación | Tipo de relación | Justificación |
| --- | --- | --- |
| Pedidos → Terceros | Customer/Supplier | Pedidos requiere clientes y usuarios responsables para crear y consultar operaciones. |
| Pedidos → Catálogo | Customer/Supplier | Pedidos consulta productos activos, precios, IVA y precio mínimo. |
| Pedidos ↔ Inventario | Conformist / Shared Kernel operacional | Pedidos reserva, libera y descuenta stock; inventario conserva disponibilidad confiable. |
| Pedidos → Seguridad | Customer/Supplier | Pedidos usa roles para autorizar acciones sensibles como precios por debajo del mínimo. |
| Reportes → Pedidos/Inventario | Customer/Supplier | Reportes lee información consolidada sin modificar operaciones transaccionales. |
| Auditoría transversal | Shared Kernel técnico | Las operaciones críticas registran usuario, fecha, entidad, acción y cambio realizado. |

##### 9.1.4.2 Documentación mapeo de contextos

Pedidos se ubica como el contexto que más integra información: consume terceros para asociar clientes y usuarios, catálogo para validar productos y precios, inventario para reservar y descontar stock, seguridad para autorizar acciones y auditoría para dejar trazabilidad. Reportes se mantiene como un consumidor de información consolidada.

#### 9.1.5 Modelos de dominio

Los modelos de dominio describen los conceptos que concentran las reglas principales del negocio.

##### 9.1.5.1 Contexto de terceros

| Concepto | Responsabilidad |
| --- | --- |
| Cliente | Representa el comprador asociado a pedidos y direcciones de entrega. |
| Proveedor | Representa una fuente de abastecimiento con datos de identificación, contacto y productos asociados. |
| Usuario interno | Representa personas autorizadas para operar el sistema según su rol. |

##### 9.1.5.2 Contexto de catálogo e inventario

| Concepto | Responsabilidad |
| --- | --- |
| Producto | Contiene nombre, SKU, categoría, marca, precios, IVA y estado. |
| Inventario | Controla stock disponible, reservado y total. |
| Movimiento de inventario | Registra entradas, salidas, ajustes, recepciones y operaciones relacionadas. |
| Alerta de stock bajo | Identifica productos por debajo del umbral configurado. |

##### 9.1.5.3 Contexto de pedidos

| Concepto | Responsabilidad |
| --- | --- |
| Pedido | Formaliza la negociación y controla estados del flujo comercial. |
| Línea de pedido | Registra producto, cantidad, precio negociado, descuento e impuestos. |
| Comprobante externo | Guarda evidencia de pago realizado fuera del sistema. |
| Entrega | Registra datos de entrega, transportadora, guía y cantidades entregadas. |

#### 9.1.6 Flujo de eventos / Event Storming

El flujo de eventos resume los eventos de negocio relevantes alrededor del pedido, la reserva de stock, el pago externo y la trazabilidad.

##### 9.1.6.1 Diagrama

| Orden | Evento | Resultado |
| --- | --- | --- |
| 1 | El asesor crea pedido | Se registra cliente, líneas, cantidades, precios y fecha límite de pago. |
| 2 | El sistema valida reglas | Se valida stock disponible, datos obligatorios, precio mínimo y permisos. |
| 3 | El sistema reserva stock | El pedido queda en espera de pago y el inventario refleja stock reservado. |
| 4 | El usuario registra comprobante externo | Se guarda referencia, banco, fecha, valor y soporte opcional. |
| 5 | El sistema procesa el pedido | Si el pago cubre el total, cambia a procesado y descuenta el stock reservado. |
| 6 | El sistema registra auditoría | Quedan trazados cambios de estado, movimientos y usuario responsable. |
| 7 | El sistema permite consulta/reportes | La información alimenta detalle de pedido, historial y reportes básicos. |

##### 9.1.6.2 Especificación

El flujo inicia cuando un asesor registra un pedido y termina cuando el sistema conserva información útil para consulta o reportes. Las validaciones de stock, precio mínimo, pago suficiente y auditoría actúan como controles para proteger la consistencia del negocio.

#### 9.1.7 Glosario de términos del negocio

| Término | Definición |
| --- | --- |
| Comprobante externo | Evidencia del pago realizado fuera del sistema, como transferencia o consignación. |
| Pedido en espera de pago | Pedido creado con stock reservado mientras el cliente realiza el prepago. |
| Pedido procesado | Pedido con pago externo validado y stock reservado descontado del inventario. |
| Precio mínimo | Valor mínimo de venta permitido para proteger el margen comercial. |
| Reserva de stock | Cantidad apartada temporalmente para un pedido mientras se confirma el pago. |
| Stock disponible | Cantidad que puede comprometerse en nuevos pedidos. |
| Stock reservado | Cantidad comprometida temporalmente por pedidos en espera de pago. |
| Tercero | Cliente, proveedor o usuario interno registrado en el sistema. |

#### 9.1.8 Especificación de requisitos de software

La especificación de requisitos organiza las necesidades del producto en requisitos de usuario, requisitos funcionales, requisitos no funcionales, requisitos de información y reglas de negocio.

##### 9.1.8.1 Requisitos de usuario

| Código | Requisito de usuario |
| --- | --- |
| RU-001 | El administrador necesita registrar y consultar usuarios, proveedores, productos, pedidos y reportes desde una interfaz clara. |
| RU-002 | El asesor comercial necesita crear pedidos, consultar productos y registrar comprobantes sin recorridos innecesarios. |
| RU-003 | El bodeguero necesita controlar disponibilidad, alertas de stock y movimientos de inventario. |
| RU-004 | El contador necesita consultar reportes y trazabilidad sin modificar operaciones sensibles. |
| RU-005 | El negocio necesita mantener evidencia de pagos externos, cambios de estado y operaciones críticas. |

##### 9.1.8.2 Requisitos del sistema

Los requisitos del sistema describen las capacidades que debe ofrecer Ordexxa para satisfacer las necesidades operativas y de calidad del negocio.

###### 9.1.8.2.1 Requisitos funcionales

| Código | Requisito funcional |
| --- | --- |
| RF-001 | El sistema debe permitir a los usuarios internos autenticarse mediante usuario y contraseña. |
| RF-002 | El sistema debe bloquear temporalmente la cuenta después de cinco intentos fallidos consecutivos de inicio de sesión. |
| RF-003 | El sistema debe permitir cerrar sesión invalidando la sesión activa del usuario. |
| RF-004 | El sistema debe permitir al administrador registrar usuarios internos con sus datos básicos y credenciales de acceso. |
| RF-005 | El sistema debe permitir consultar usuarios internos por nombre, documento, rol o estado. |
| RF-006 | El sistema debe permitir actualizar la información de usuarios internos existentes. |
| RF-007 | El sistema debe permitir inactivar usuarios internos conservando su histórico de operaciones. |
| RF-008 | El sistema debe permitir reactivar usuarios internos inactivos cuando sea necesario. |
| RF-009 | El sistema debe permitir asignar roles a los usuarios internos según su responsabilidad en el negocio. |
| RF-010 | El sistema debe restringir el acceso a módulos y acciones según el rol y los permisos asignados al usuario autenticado. |
| RF-011 | El sistema debe permitir registrar clientes con datos básicos, documento, teléfono y observaciones comerciales. |
| RF-012 | El sistema debe permitir consultar clientes por nombre, documento, teléfono o ciudad. |
| RF-013 | El sistema debe permitir actualizar la información de clientes existentes. |
| RF-014 | El sistema debe permitir inactivar clientes conservando su historial de pedidos. |
| RF-015 | El sistema debe permitir registrar una o varias direcciones de entrega para cada cliente. |
| RF-016 | El sistema debe permitir marcar una dirección de entrega del cliente como principal. |
| RF-017 | El sistema debe permitir registrar proveedores con datos básicos, documento o NIT, teléfono y observaciones comerciales. |
| RF-018 | El sistema debe permitir consultar proveedores por nombre, documento o NIT, teléfono o ciudad. |
| RF-019 | El sistema debe permitir actualizar la información de proveedores existentes. |
| RF-020 | El sistema debe permitir inactivar proveedores conservando su histórico de compras. |
| RF-021 | El sistema debe permitir registrar ubicaciones normalizadas de departamento y ciudad. |
| RF-022 | El sistema debe permitir asociar una ubicación registrada a un cliente o proveedor. |
| RF-023 | El sistema debe permitir actualizar la ubicación asociada a un cliente o proveedor conservando trazabilidad del cambio. |
| RF-024 | El sistema debe permitir registrar categorías de productos. |
| RF-025 | El sistema debe permitir consultar las categorías registradas. |
| RF-026 | El sistema debe permitir actualizar el nombre de una categoría conservando la relación con los productos asociados. |
| RF-027 | El sistema debe permitir inactivar categorías para que no aparezcan en nuevas asignaciones. |
| RF-028 | El sistema debe permitir registrar marcas de productos. |
| RF-029 | El sistema debe permitir consultar las marcas registradas. |
| RF-030 | El sistema debe permitir actualizar el nombre de una marca conservando la relación con los productos asociados. |
| RF-031 | El sistema debe permitir inactivar marcas para que no aparezcan en nuevas asignaciones. |
| RF-032 | El sistema debe permitir registrar productos con nombre, categoría, marca, costo, precio de venta, precio mínimo, IVA y estado. |
| RF-033 | El sistema debe generar un identificador único para cada producto registrado. |
| RF-034 | El sistema debe permitir registrar un stock inicial al crear un producto. |
| RF-035 | El sistema debe permitir consultar productos por SKU, nombre, categoría, marca o estado. |
| RF-036 | El sistema debe mostrar en la ficha del producto el stock disponible, el stock reservado y el stock total. |
| RF-037 | El sistema debe permitir actualizar la información editable de productos existentes. |
| RF-038 | El sistema debe permitir inactivar productos conservando su histórico de movimientos. |
| RF-039 | El sistema debe impedir seleccionar productos inactivos en nuevos pedidos. |
| RF-040 | El sistema debe permitir definir un umbral de stock bajo por producto. |
| RF-041 | El sistema debe permitir registrar compras a proveedores indicando proveedor, fecha, documento de soporte y observaciones. |
| RF-042 | El sistema debe permitir agregar al registro de compra uno o varios productos con cantidad, costo unitario y subtotal. |
| RF-043 | El sistema debe permitir consultar compras registradas por proveedor, fecha, número de documento o estado. |
| RF-044 | El sistema debe permitir registrar recepciones totales o parciales de una compra. |
| RF-045 | El sistema debe aumentar el stock disponible de los productos cuando una recepción sea confirmada. |
| RF-046 | El sistema debe recalcular el costo promedio del producto después de cada recepción confirmada. |
| RF-047 | El sistema debe permitir generar ajustes de inventario de entrada o salida indicando motivo, responsable y observación. |
| RF-048 | El sistema debe registrar cada movimiento de inventario con tipo, fecha, usuario y cantidad afectada. |
| RF-049 | El sistema debe permitir iniciar conteos cíclicos de inventario por rango de productos o por categoría. |
| RF-050 | El sistema debe permitir registrar las cantidades contadas durante un conteo cíclico. |
| RF-051 | El sistema debe calcular las diferencias entre la cantidad teórica y la cantidad contada en cada producto. |
| RF-052 | El sistema debe permitir confirmar las diferencias del conteo para generar el ajuste correspondiente. |
| RF-053 | El sistema debe identificar los productos que se encuentren por debajo del umbral de stock configurado. |
| RF-054 | El sistema debe mostrar alertas visibles de stock bajo a los usuarios autorizados. |
| RF-055 | El sistema debe permitir crear pedidos asociados a un cliente. |
| RF-056 | El sistema debe permitir agregar al pedido uno o varios productos con cantidad, precio negociado y descuento por línea. |
| RF-057 | El sistema debe validar que exista stock disponible suficiente antes de agregar o actualizar una línea del pedido. |
| RF-058 | El sistema debe generar un identificador único para cada pedido registrado. |
| RF-059 | El sistema debe dejar el pedido en estado en espera de pago al momento de su creación. |
| RF-060 | El sistema debe reservar automáticamente el stock de cada producto incluido en un pedido en espera de pago. |
| RF-061 | El sistema debe permitir editar un pedido mientras permanezca en estado en espera de pago. |
| RF-062 | El sistema debe recalcular la reserva de inventario cuando se modifiquen las cantidades del pedido en espera de pago. |
| RF-063 | El sistema debe impedir registrar precios por debajo del precio mínimo del producto. |
| RF-064 | El sistema debe permitir que un administrador autorice excepcionalmente un precio por debajo del mínimo registrando el motivo. |
| RF-065 | El sistema debe permitir registrar notas de negociación y adjuntar evidencias asociadas al pedido. |
| RF-066 | El sistema debe calcular automáticamente el subtotal, los descuentos, los impuestos y el total general del pedido. |
| RF-067 | El sistema debe aplicar la regla de redondeo definida por la empresa y mostrar el valor del redondeo por separado. |
| RF-068 | El sistema debe permitir definir una fecha límite de pago para cada pedido en espera de pago. |
| RF-069 | El sistema debe permitir registrar el comprobante de pago externo del pedido con referencia, banco, fecha, valor y adjunto opcional. |
| RF-070 | El sistema debe impedir procesar un pedido si el valor pagado registrado es inferior al total exigido por la política vigente. |
| RF-071 | El sistema debe cambiar el pedido a estado procesado cuando el pago registrado cumpla las condiciones definidas. |
| RF-072 | El sistema debe descontar del inventario el stock previamente reservado al procesar el pedido. |
| RF-073 | El sistema debe impedir procesar dos veces el mismo pedido. |
| RF-074 | El sistema debe permitir consultar pedidos por número, cliente, fecha, estado o responsable y mostrar su detalle completo. |
| RF-075 | El sistema debe permitir cancelar pedidos en estado en espera de pago registrando el motivo de la cancelación. |
| RF-076 | El sistema debe liberar automáticamente el stock reservado al cancelar un pedido en espera de pago. |
| RF-077 | El sistema debe cancelar automáticamente los pedidos cuya fecha límite de pago haya vencido. |
| RF-078 | El sistema debe notificar al usuario responsable cuando un pedido sea cancelado automáticamente por vencimiento. |
| RF-079 | El sistema debe permitir registrar los datos de entrega del cliente para el pedido confirmado, incluyendo nombre, documento, teléfono y dirección. |
| RF-080 | El sistema debe permitir registrar la transportadora y el número de guía del pedido con fines informativos. |
| RF-081 | El sistema debe permitir registrar entregas totales o parciales por línea de pedido. |
| RF-082 | El sistema debe cambiar el pedido a estado entregado cuando todas sus líneas hayan sido entregadas. |
| RF-083 | El sistema debe permitir al administrador reabrir un pedido registrando el motivo de la reapertura. |
| RF-084 | El sistema debe permitir registrar devoluciones por garantía totales o parciales asociadas a un pedido. |
| RF-085 | El sistema debe registrar en la devolución por garantía el producto, la cantidad y el motivo reportado. |
| RF-086 | El sistema debe marcar los productos devueltos por garantía en un estado o ubicación separada del inventario vendible. |
| RF-087 | El sistema debe permitir registrar la reposición de productos derivados de una garantía sin generar devolución de dinero. |
| RF-088 | El sistema debe permitir generar reportes de ingresos y cantidad de pedidos procesados por día, semana o mes. |
| RF-089 | El sistema debe permitir generar rankings de productos más vendidos por cantidad y por ingresos en un rango de fechas. |
| RF-090 | El sistema debe permitir generar rankings de clientes por número de pedidos y valor comprado en un rango de fechas. |
| RF-091 | El sistema debe permitir generar reportes de productos con stock bajo según el umbral configurado. |
| RF-092 | El sistema debe permitir generar reportes de pedidos en espera de pago próximos a vencer o vencidos. |
| RF-093 | El sistema debe permitir exportar pedidos y reportes en formato PDF. |
| RF-094 | El sistema debe permitir exportar pedidos y reportes en formato Excel. |
| RF-095 | El sistema debe registrar en bitácora las operaciones críticas realizadas sobre pedidos, inventario, productos, clientes y proveedores. |
| RF-096 | El sistema debe almacenar en la bitácora el usuario, la fecha, la hora, la entidad afectada y la acción realizada. |
| RF-097 | El sistema debe conservar en la bitácora el valor anterior y el valor nuevo cuando aplique un cambio de información o de estado. |
| RF-098 | El sistema debe permitir consultar la bitácora con filtros por fecha, usuario, entidad y acción. |
| RF-099 | El sistema debe permitir al administrador registrar proveedores, ingresando información como nombre, tipo y número de documento, datos de contacto, ubicación y productos asociados, validando los campos obligatorios y generando un identificador único para cada proveedor. |

###### 9.1.8.2.2 Requisitos no funcionales

| Atributo | Enfoque dentro de Ordexxa |
| --- | --- |
| Usabilidad | Interfaz clara, pasos visibles, mensajes comprensibles y consistencia terminológica. |
| Confiabilidad | Consistencia entre pedidos, reservas, pagos, inventario y auditoría. |
| Disponibilidad | Continuidad operativa durante horario de atención y recuperación ante fallos controlados. |
| Rendimiento | Búsquedas, registro de pedidos, procesamiento y reportes dentro de tiempos aceptables. |
| Seguridad | Autenticación, autorización por rol, HTTPS, protección de adjuntos y auditoría. |
| Mantenibilidad | Arquitectura limpia, configuración por entorno, pruebas y bajo acoplamiento. |
| Escalabilidad | Crecimiento moderado de catálogo, histórico, usuarios y reportes sin rediseño inmediato. |

###### 9.1.8.2.3 Requisitos de información

| Entidad de información | Datos principales |
| --- | --- |
| Clientes | Nombre, documento, teléfono, ubicación, direcciones de entrega, observaciones e historial de pedidos. |
| Proveedores | Nombre, tipo y número de documento o NIT, contacto, ubicación, observaciones y productos asociados. |
| Usuarios internos | Datos básicos, credenciales, rol, estado y operaciones asociadas. |
| Productos e inventario | SKU, nombre, categoría, marca, costo, precio, precio mínimo, IVA, stock disponible, stock reservado, estado y umbral. |
| Pedidos | Cliente, líneas, cantidades, precios, descuentos, impuestos, total, estado, comprobante, entrega y auditoría. |
| Reportes | Ingresos por período, productos más vendidos, clientes frecuentes, stock bajo y pedidos próximos a vencer. |
| Auditoría | Usuario, fecha, hora, entidad, acción, valor anterior y valor nuevo cuando aplique. |

###### 9.1.8.2.4 Reglas de negocio

| Regla | Descripción |
| --- | --- |
| Precio mínimo | Ninguna línea de pedido puede usar precio inferior al mínimo sin autorización del administrador. |
| Pago suficiente | Un pedido no se procesa si el valor pagado registrado no cubre el total definido. |
| Stock suficiente | Al crear o editar un pedido se valida disponibilidad para reservar las cantidades solicitadas. |
| Datos de entrega | Un pedido no se marca como entregado si no cuenta con datos mínimos de entrega. |
| Reserva con vencimiento | La reserva se libera cuando el cliente no paga dentro del plazo definido. |
| Auditoría obligatoria | Los cambios críticos sobre pedidos, inventario, productos, clientes y proveedores deben quedar registrados. |

#### 9.1.9 Casos de uso

Los casos de uso describen cómo los actores interactúan con Ordexxa para cumplir objetivos concretos del negocio.

##### 9.1.9.1 Modelo de contexto

| Actor | Objetivo principal |
| --- | --- |
| Administrador | Gestionar usuarios, productos, proveedores, autorizaciones y reportes. |
| Asesor comercial | Registrar pedidos, comprobantes y seguimiento comercial. |
| Bodeguero | Controlar stock, alertas, entregas y movimientos de inventario. |
| Contador | Consultar reportes y trazabilidad. |

##### 9.1.9.2 Diagramas de casos de uso

| Caso de uso | Referencia | Actor principal | Objetivo |
| --- | --- | --- | --- |
| CU-PROV-RegistrarProveedor | RF-099 | Administrador | Registrar proveedor con datos obligatorios, ubicación y productos asociados. |
| CU-PED-CrearPedido | RF-055 a RF-060 | Asesor comercial | Crear pedido en espera de pago, validar stock y reservar cantidades. |
| CU-PED-ProcesarPedido | RF-069 a RF-073 | Asesor comercial / Administrador | Registrar comprobante externo, validar pago y descontar stock reservado. |
| CU-INV-AlertarStockBajo | RF-040, RF-053, RF-054 | Bodeguero / Administrador | Identificar productos por debajo del umbral y mostrar alertas visibles. |
| CU-SEG-AutenticarAutorizar | RF-001 a RF-010 | Usuario interno | Autenticar usuario, cerrar sesión y restringir acciones según rol. |
| CU-RPT-GenerarReportes | RF-088 a RF-094 | Administrador / Contador | Generar reportes y exportaciones operativas. |

#### 9.1.10 Incepción Ágil

La Incepción Ágil permite alinear propósito, alcance, comunidad, riesgos, tamaño, trade-off y costos del producto antes de profundizar en diseño e implementación.

#### 9.1.11 Por qué estamos aquí

El proyecto existe para construir una solución web que reduzca errores manuales y mejore la gestión de pedidos, inventario, productos, proveedores, usuarios y reportes de Importados Vape. Ordexxa busca centralizar información operativa que actualmente se encuentra dispersa y facilitar trazabilidad para la toma de decisiones.

#### 9.1.12 Visión / Elevator Pitch

##### 9.1.12.1 Visión

Para Importados Vape y sus usuarios internos, Ordexxa es una aplicación web que permite organizar y controlar de forma más eficiente la operación comercial del negocio, facilitando el registro y seguimiento de pedidos, el control de inventario y la consulta de información clave para la toma de decisiones. A diferencia de sistemas empresariales complejos, Ordexxa prioriza una solución simple, clara y ajustada al contexto operativo de la empresa.

##### 9.1.12.2 Project Canvas

| Elemento | Definición |
| --- | --- |
| Problema | Procesos manuales y dispersos para pedidos, ventas, inventario, productos y proveedores. |
| Usuarios principales | Administrador, asesores comerciales, bodeguero y contador. |
| Solución | Aplicación web para centralizar registro, consulta, validación y trazabilidad operativa. |
| Diferenciador | Solución ajustada al proceso real de Importados Vape, sin complejidad de ERP empresarial. |
| Valor principal | Reducir errores, ahorrar tiempo administrativo y mejorar control operativo. |

##### 9.1.12.3 Mapa de impacto

| Actor | Impacto esperado | Entregable asociado |
| --- | --- | --- |
| Administrador / dueño | Obtener visibilidad clara y oportuna del estado del negocio. | Panel principal, reportes y consulta consolidada de pedidos. |
| Asesor comercial | Registrar pedidos y ventas de forma más rápida, ordenada y con menos errores. | Módulo de pedidos, validaciones y consulta de historial. |
| Responsable de inventario / bodeguero | Mantener un control más preciso de la disponibilidad de productos. | Módulo de inventario, productos y alertas de stock. |
| Contador | Consultar información operativa para revisión interna. | Reportes por período y exportaciones. |
| Proveedor | Mantener información de abastecimiento organizada. | Módulo de proveedores y asociación con productos. |

#### 9.1.13 Caja de producto

| Elemento | Contenido |
| --- | --- |
| Nombre del producto | Ordexxa |
| Tipo de producto | Aplicación web de gestión de ventas, pedidos, proveedores e inventario. |
| Beneficio central | Centralizar información operativa, reducir errores y mejorar trazabilidad del negocio. |
| Características principales | Gestión de pedidos, productos, inventario, proveedores, usuarios, comprobantes externos, reportes y auditoría. |
| Diferenciador | Enfoque específico en el proceso real de Importados Vape y en una primera versión viable para microempresa. |

#### 9.1.14 Lo que sí, lo que no

| Incluido en el alcance | Fuera del alcance |
| --- | --- |
| Gestión de clientes, proveedores y usuarios internos. | Pasarela de pagos o procesamiento financiero directo. |
| Gestión de productos, categorías, marcas e inventario. | Integración con WhatsApp o transportadoras. |
| Creación de pedidos, reserva de stock y comprobantes externos. | Facturación electrónica y contabilidad completa. |
| Reportes básicos y exportación de información. | Analítica avanzada o predicción de tendencias. |
| Seguridad por roles, auditoría y trazabilidad. | Automatización avanzada de marketing. |

##### 9.1.14.1 Mapa de historias de usuario

| Sprint | Actividad | Enfoque |
| --- | --- | --- |
| Sprint 1 | Configuración básica del sistema | Autenticación, terceros y validaciones base |
| Sprint 2 | Gestión de inventario y pedidos | Catálogo, stock, reservas y flujo de pedidos |
| Sprint 3 | Automatización y optimización | Alertas, notificaciones internas y reglas automáticas |
| Sprint 4 | Reportes y análisis de datos | Reportes básicos por período, productos y clientes |
| Sprint 5 | Expansión y mejoras futuras | Mejoras controladas sobre funcionalidades priorizadas |

##### 9.1.14.2 Product Backlog Item

| PBI | Descripción |
| --- | --- |
| PBI-01 | Implementar autenticación segura y gestión de roles de usuario. |
| PBI-02 | Diseñar el módulo de registro y gestión de clientes y proveedores. |
| PBI-03 | Implementar control de inventario con alertas de stock bajo. |
| PBI-04 | Desarrollar el módulo de pedidos y generación de reportes de ventas. |
| PBI-05 | Permitir la aplicación controlada de descuentos y políticas comerciales. |
| PBI-06 | Crear un panel administrativo para visualizar y gestionar ventas y pedidos. |
| PBI-07 | Diseñar un sistema de notificación para eventos operativos. |
| PBI-08 | Implementar validaciones para evitar errores en la gestión de datos. |
| PBI-09 | Permitir integraciones controladas mediante APIs y adjuntos definidos. |
| PBI-10 | Implementar reportes y análisis de tendencias de ventas básicas. |
| PBI-11 | Desarrollar funcionalidades de fidelización acotadas al alcance. |
| PBI-12 | Optimizar rendimiento y estructura para crecimiento moderado. |

#### 9.1.15 La comunidad

| Grupo | Integrantes / relación |
| --- | --- |
| Núcleo de impacto directo | Dueño del negocio, administradores y empleados. |
| Usuarios frecuentes | Asesores comerciales, bodegueros, contador y proveedores registrados. |
| Impacto indirecto | Clientes mayoristas que se benefician de mejor seguimiento de pedidos. |
| Equipo de desarrollo | Simón Ochoa Ríos y José Alejandro Valencia Henao. |
| Interesados académicos | Profesor y evaluadores de Ingeniería de Software II. |

#### 9.1.16 La solución

Ordexxa se plantea como una aplicación web con separación entre frontend, API Gateway, backend y base de datos. El frontend ofrece la experiencia de usuario para la operación diaria; el API Gateway controla el acceso a las APIs; el backend concentra reglas de negocio, validaciones, seguridad, persistencia y auditoría; la base de datos relacional conserva la información transaccional del negocio.

#### 9.1.17 Los riesgos / Los miedos

| Código | Riesgo | Probabilidad | Impacto | Acción preventiva |
| --- | --- | --- | --- | --- |
| R001 | Experiencia técnica limitada | 70% | Alto | Estudiar tecnologías clave con antelación y desarrollar prototipos en fases tempranas. |
| R002 | Escalabilidad del sistema | 50% | Medio | Diseñar una arquitectura modular y preparada para expansión desde la primera versión. |
| R003 | Seguridad de los datos | 40% | Alto | Implementar cifrado, roles de usuario y control de accesos desde el diseño inicial. |
| R004 | Integración con otros sistemas | 30% | Medio | Planificar la arquitectura con API y documentar posibles integraciones a futuro. |
| R005 | Levantamiento incompleto de requisitos | 60% | Alto | Realizar reuniones constantes con el usuario final para validar requerimientos clave. |
| R006 | Documentación insuficiente | 40% | Medio | Establecer estándares de documentación desde el inicio y documentar cada iteración. |
| R007 | Disponibilidad del equipo | 80% | Alto | Definir un cronograma realista y distribuir tareas según la carga académica. |
| R008 | Resistencia al cambio | 50% | Medio | Incluir a los usuarios desde fases tempranas del desarrollo y ofrecer acompañamiento inicial. |
| R009 | Curva de aprendizaje del sistema | 40% | Medio | Diseñar una interfaz amigable e incluir guía básica para los usuarios. |
| R010 | Insatisfacción del cliente con el producto final | 30% | Alto | Validar entregas parciales con el cliente y permitir retroalimentación continua. |
| R011 | Costos futuros de servidores y mantenimiento | 60% | Medio | Empezar con soluciones gratuitas o de bajo costo y evaluar migración progresiva. |
| R012 | Disponibilidad de recursos y herramientas | 50% | Medio | Priorizar herramientas gratuitas u open source y prever requerimientos técnicos desde el inicio. |

#### 9.1.18 Tamaño / Talla de historias de usuario

El tamaño del producto se aborda de manera incremental, priorizando primero los módulos con mayor impacto operativo: seguridad, terceros, productos, inventario, pedidos y reportes básicos.

##### 9.1.18.1 Tallaje del producto

| Talla | Criterio |
| --- | --- |
| S | Cambio pequeño, validación simple o ajuste de interfaz. |
| M | Funcionalidad con formulario, validaciones y persistencia básica. |
| L | Flujo con múltiples reglas, integración entre módulos o efectos sobre inventario. |
| XL | Funcionalidad transversal con seguridad, auditoría, reportes o concurrencia. |

##### 9.1.18.2 Release Plan

| Sprint | Actividad | Entregables asociados |
| --- | --- | --- |
| Sprint 1 | Configuración básica del sistema | Autenticación, terceros y validaciones base |
| Sprint 2 | Gestión de inventario y pedidos | Catálogo, stock, reservas y flujo de pedidos |
| Sprint 3 | Automatización y optimización | Alertas, notificaciones internas y reglas automáticas |
| Sprint 4 | Reportes y análisis de datos | Reportes básicos por período, productos y clientes |
| Sprint 5 | Expansión y mejoras futuras | Mejoras controladas sobre funcionalidades priorizadas |

#### 9.1.19 Trade off de atributos de calidad

El trade-off prioriza atributos que impactan directamente la operación y evolución del sistema. La arquitectura equilibra usabilidad para adopción, confiabilidad para proteger pedidos e inventario, seguridad para restringir acciones sensibles, rendimiento para operaciones frecuentes y mantenibilidad para sostener cambios en el tiempo.

| Atributo de calidad | Prioridad |
| --- | --- |
| Experiencia de usuario / usabilidad | 1 |
| Confiabilidad | 2 |
| Disponibilidad | 3 |
| Rendimiento | 4 |
| Seguridad | 5 |
| Capacidad para ser mantenido | 6 |
| Escalabilidad | 7 |

#### 9.1.20 Cuánto cuesta

La solución se orienta a minimizar costos de licenciamiento mediante tecnologías open source, capas gratuitas y servicios de bajo costo. Las decisiones arquitectónicas priorizan herramientas con disponibilidad educativa o gratuita, evitando dependencias costosas y permitiendo una evolución incremental del sistema.

| Elemento de costo | Estrategia de control |
| --- | --- |
| Licenciamiento | Uso de tecnologías open source o capas gratuitas. |
| Infraestructura | Servicios freemium y despliegue incremental. |
| Desarrollo | Priorización de MVP y funcionalidades críticas. |
| Mantenimiento | Arquitectura modular, documentación viva y CI/CD. |

### 9.2 Vista Lógica

La vista lógica describe la organización interna del sistema desde sus responsabilidades principales. Para Ordexxa, esta vista se expresa mediante modelos por capas para backend y frontend.

#### 9.2.1 Modelo por capas del backend

![Modelo por capas del backend](./docs/assets/ModeloPorCapasBackend.png)

| Capa | Responsabilidad |
| --- | --- |
| Presentación / entrada | Controladores REST que reciben solicitudes desde el API Gateway. |
| Aplicación | Casos de uso, puertos de entrada, puertos de salida, DTOs y mapeadores. |
| Dominio | Reglas del negocio, objetos de dominio y validaciones propias de proveedores, pedidos e inventario. |
| Infraestructura | Persistencia JPA, repositorios, adaptadores, seguridad, caché y servicios externos. |
| Transversal | Excepciones, validaciones comunes, sanitización, mensajes, auditoría y utilidades. |

#### 9.2.2 Modelo por capas del frontend

![Modelo por capas del frontend](./docs/assets/ModeloPorCapasFrontend.png)

| Capa | Responsabilidad |
| --- | --- |
| Presentación | Páginas, formularios y componentes visuales React. |
| Enrutamiento | Rutas públicas, rutas protegidas y navegación de la SPA. |
| Estado y hooks | Manejo de estado local, efectos, validaciones y lógica de interacción. |
| Servicios | Cliente HTTP y servicios por módulo para comunicarse con el API Gateway. |
| Tipos y contratos | Interfaces TypeScript compartidas entre formularios, servicios y respuestas. |
| Transversal | Componentes reutilizables, utilidades, configuración e internacionalización. |

### 9.3 Vista de Despliegue / Vista de Desarrollo / Vista de Implementación

Esta vista muestra cómo se implementan y organizan los componentes y paquetes del sistema.

#### 9.3.1 Diagrama de componentes

##### 9.3.1.1 Backend

![Diagrama de componentes del backend](./docs/assets/DiagramaDeComponentesDelBackend.png)

El backend se representa como un artefacto `jar` construido sobre Java 26 y Spring Boot 4.0.6, con dependencias principales de Spring Framework 7, Web MVC, WebFlux, Data JPA y PostgreSQL.

##### 9.3.1.2 Frontend

![Diagrama de componentes del frontend](./docs/assets/DiagramaDeComponentesDelFrontend.png)

El frontend se representa como una aplicación React + Vite + TypeScript, estructurada alrededor de componentes de interfaz, rutas, servicios HTTP, autenticación y comunicación con el API Gateway.

#### 9.3.2 Diagrama de paquetes

##### 9.3.2.1 Backend

![Diagrama de paquetes del backend](./docs/assets/DiagramaDePaquetesDelBackend.png)

La organización del backend toma como referencia una estructura por `features`, con paquetes de aplicación, dominio, infraestructura y elementos transversales. La transacción base de implementación para Ordexxa es registrar proveedor.

##### 9.3.2.2 Frontend

![Diagrama de paquetes del frontend](./docs/assets/DiagramaDePaquetesDelFrontend.png)

La organización del frontend agrupa la aplicación en `src`, `app`, `routes`, `layouts`, `features`, `shared`, `services`, `types`, `config`, `i18n` y `assets`, priorizando separación por funcionalidad y componentes reutilizables.

### 9.4 Vista de Procesos

La vista de procesos describe la interacción temporal entre componentes durante la ejecución de una operación. En Ordexxa se documentan secuencias para backend y frontend alrededor de la transacción registrar proveedor.

#### 9.4.1 Diagrama de secuencia del backend

![Diagrama de secuencia del backend](./docs/assets/DiagramaDeSecuenciaBackend.png)

La secuencia del backend describe el flujo desde el controlador REST hasta el caso de uso, dominio, persistencia, auditoría y respuesta al API Gateway.

#### 9.4.2 Diagrama de secuencia del frontend

![Diagrama de secuencia del frontend](./docs/assets/DiagramaDeSecuenciaFrontend.png)

La secuencia del frontend describe la interacción del usuario con la página de registrar proveedor, el formulario, las validaciones, el servicio HTTP, el cliente API y la respuesta visual al usuario.

### 9.5 Vista Física / Vista de Implantación

La vista física describe los elementos de infraestructura y despliegue que soportan la ejecución de Ordexxa.

#### 9.5.1 Diagrama de despliegue

![Diagrama de despliegue / arquitectura de referencia](./docs/assets/ArquitecturaDeReferencia.png)

#### 9.5.2 Documentación de despliegue

| Nodo / componente | Descripción |
| --- | --- |
| Navegador del usuario | Ejecuta el frontend web y permite la interacción de usuarios internos. |
| Cloudflare WAF / CDN | Protege y acelera el acceso a la aplicación web. |
| Frontend Web Ordexxa | Aplicación React + Vite + TypeScript servida como contenido web. |
| API Gateway | Entrada única hacia los servicios backend. |
| Identity Provider | Autenticación y autorización basada en roles. |
| Backend Ordexxa | Servicio Spring Boot + Java 26 con lógica de negocio y APIs REST. |
| PostgreSQL | Persistencia relacional de información operativa y trazabilidad. |
| Redis | Caché de datos consultados con frecuencia. |
| Resend | Envío de notificaciones operativas por correo. |
| HashiCorp Vault | Gestión de secretos y credenciales. |
| Prometheus + Grafana | Métricas, monitoreo y observabilidad del sistema. |

---

## Referencias internas del repositorio

| Archivo | Uso dentro del README |
| --- | --- |
| docs/assets/ArquetipoDeReferencia.png | Imagen del arquetipo de solución/referencia. |
| docs/assets/ArquitecturaDeReferencia.png | Imagen de arquitectura de solución/referencia y despliegue. |
| docs/assets/MapaDeEmpatia.png | Imagen de apoyo para actores y atributos de calidad. |
| docs/assets/DiagramaDeComponentesDelBackend.png | Vista de componentes del backend. |
| docs/assets/DiagramaDeComponentesDelFrontend.png | Vista de componentes del frontend. |
| docs/assets/DiagramaDePaquetesDelBackend.png | Vista de paquetes del backend. |
| docs/assets/DiagramaDePaquetesDelFrontend.png | Vista de paquetes del frontend. |
| docs/assets/ModeloPorCapasBackend.png | Vista lógica por capas del backend. |
| docs/assets/ModeloPorCapasFrontend.png | Vista lógica por capas del frontend. |
| docs/assets/DiagramaDeSecuenciaBackend.png | Vista de procesos del backend. |
| docs/assets/DiagramaDeSecuenciaFrontend.png | Vista de procesos del frontend. |
