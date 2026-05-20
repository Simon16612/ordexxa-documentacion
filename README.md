# Ordexxa - Documento de Arquitectura de Software

**Universidad Católica de Oriente**  
**Programa:** Ingeniería de Sistemas  
**Materia:** Ingeniería de Software II  
**Docente:** Wider Farid  
**Integrante:** Simon Ochoa Rios  
**Fecha de entrega:** 20 de mayo de 2026  

---

## Tabla de contenido

1. [Introducción](#1-introducción)
2. [Contexto del sistema](#2-contexto-del-sistema)
3. [Visión del producto](#3-visión-del-producto)
4. [Mapa de impacto](#4-mapa-de-impacto)
5. [Alcance del sistema](#5-alcance-del-sistema)
6. [Comunidad del proyecto y actores](#6-comunidad-del-proyecto-y-actores)
7. [Línea base arquitectónica requerida](#7-línea-base-arquitectónica-requerida)
8. [Arquitectura de referencia](#8-arquitectura-de-referencia)
9. [Plataformas tecnológicas](#9-plataformas-tecnológicas)
10. [Vista de despliegue](#10-vista-de-despliegue)
11. [Vista lógica del backend](#11-vista-lógica-del-backend)
12. [Vista lógica del frontend](#12-vista-lógica-del-frontend)
13. [Drivers arquitectónicos y atributos de calidad](#13-drivers-arquitectónicos-y-atributos-de-calidad)
14. [Funcionalidades críticas](#14-funcionalidades-críticas)
15. [Restricciones técnicas](#15-restricciones-técnicas)
16. [Restricciones de negocio](#16-restricciones-de-negocio)
17. [Seguridad, integración y operación](#17-seguridad-integración-y-operación)
18. [Trazabilidad entre requisitos y arquitectura](#18-trazabilidad-entre-requisitos-y-arquitectura)
19. [Diagramas pendientes por desarrollar](#19-diagramas-pendientes-por-desarrollar)
20. [Pendientes por confirmar](#20-pendientes-por-confirmar)
21. [Conclusión](#21-conclusión)

---

## 1. Introducción

**Ordexxa** es una aplicación web diseñada para apoyar la gestión operativa de **Importados Vape**, permitiendo centralizar procesos relacionados con pedidos, ventas, inventario, productos, proveedores, usuarios internos, comprobantes de pago externos, reportes y trazabilidad.

Este documento presenta la documentación arquitectónica y de análisis del sistema en formato Markdown, con el propósito de consolidar la información principal del proyecto en un archivo apto para ser publicado en GitHub. La documentación describe el contexto, la visión del producto, el mapa de impacto, los atributos de calidad, las funcionalidades críticas, las restricciones, las decisiones arquitectónicas y las vistas principales de la solución.

El enfoque del documento es académico y técnico. Por lo tanto, se prioriza una arquitectura realista, modular y mantenible, sin sobredimensionar la solución para el alcance de la asignatura **Ingeniería de Software II**.

---

## 2. Contexto del sistema

Importados Vape requiere mejorar la forma en que administra su operación comercial. Actualmente, la gestión de pedidos, ventas, productos, inventario y proveedores puede depender de información dispersa o procesos manuales, lo que genera desorganización, demoras, reprocesos y riesgo de errores.

Ordexxa busca resolver esta necesidad mediante una aplicación web que permita organizar la información operativa del negocio y facilitar el seguimiento de los pedidos desde su registro hasta su procesamiento y entrega.

El sistema no reemplaza la negociación comercial externa con el cliente ni procesa pagos de manera directa. La negociación puede ocurrir por canales externos, y Ordexxa se encarga de registrar las condiciones acordadas, reservar inventario, controlar precios mínimos, registrar comprobantes de pago externos, procesar pedidos confirmados y mantener trazabilidad de las operaciones.

---

## 3. Visión del producto

Para **Importados Vape** y sus usuarios internos, especialmente el dueño o administrador del negocio y los empleados encargados de registrar pedidos, ventas, productos, inventario y proveedores, **Ordexxa** es una aplicación web que permitirá organizar y controlar de forma más eficiente la operación comercial.

El principal beneficio del producto es reducir errores operativos, ahorrar tiempo administrativo y mejorar la trazabilidad del negocio mediante la centralización de información clave para la toma de decisiones.

A diferencia de aplicaciones empresariales más amplias, Ordexxa se diferencia por enfocarse en el proceso real de Importados Vape, priorizando únicamente las funciones que la empresa necesita en esta etapa: gestión de pedidos, ventas, inventario, productos, proveedores y reportes básicos, sin la complejidad de plataformas empresariales más grandes.

---

## 4. Mapa de impacto

### 4.1 Objetivo

Centralizar la información operativa de Importados Vape para mejorar el control sobre pedidos, ventas, inventario, productos y proveedores, reduciendo errores manuales y fortaleciendo la trazabilidad del negocio.

### 4.2 Impactos esperados

| Actor | Impacto esperado | Entregables asociados |
|---|---|---|
| Administrador / dueño del negocio | Obtener visibilidad clara y oportuna del estado del negocio. | Panel principal con indicadores básicos de ventas, pedidos e inventario. |
| Administrador / dueño del negocio | Analizar el comportamiento comercial por períodos. | Módulo de reportes de ventas por día, semana o mes. |
| Administrador / dueño del negocio | Consultar el estado de los pedidos registrados. | Consulta consolidada del estado de pedidos. |
| Administrador / dueño del negocio | Mejorar la toma de decisiones sobre productos y stock. | Reporte de productos con mayor rotación y reporte de productos con stock bajo o agotado. |
| Empleado / asesor de ventas | Registrar pedidos y ventas de forma más rápida, ordenada y con menos errores. | Módulo de registro de pedidos, ventas asociadas y validaciones en formularios. |
| Responsable de inventario / bodeguero | Mantener un control más preciso de la disponibilidad de productos. | Módulo de gestión de productos y existencias; actualización del inventario al confirmar pedidos. |
| Responsable de inventario / bodeguero | Detectar productos críticos oportunamente. | Alertas de stock bajo para productos críticos. |
| Responsable de inventario / bodeguero | Mejorar la organización de abastecimiento y catálogo. | Módulo de gestión de proveedores y módulo de administración del catálogo de productos. |

---

## 5. Alcance del sistema

### 5.1 Funcionalidades incluidas

Ordexxa contempla las siguientes capacidades funcionales principales:

- Autenticación de usuarios internos.
- Gestión de roles y permisos.
- Gestión de clientes.
- Gestión de proveedores.
- Gestión de productos, categorías y marcas.
- Registro y consulta de pedidos.
- Reserva de stock al crear pedidos pendientes de pago.
- Validación de precio mínimo por producto.
- Registro de comprobantes de pago externos.
- Procesamiento de pedidos con pago validado.
- Descuento de inventario al procesar pedidos.
- Registro informativo de datos de entrega, transportadora y guía.
- Cancelación de pedidos vencidos por falta de pago.
- Liberación de stock reservado cuando un pedido vence o se cancela.
- Registro de devoluciones por garantía.
- Gestión de inventario, ajustes y alertas de stock bajo.
- Registro de compras y recepciones a proveedores.
- Reportes operativos por período, productos, clientes y stock.
- Auditoría de operaciones críticas.

### 5.2 Funcionalidades fuera de alcance

La primera versión del sistema no contempla:

- Procesamiento directo de pagos.
- Integración con pasarelas de pago.
- Integración con WhatsApp.
- Integración con transportadoras.
- Cálculo dinámico de fletes.
- Ruteo logístico.
- Facturación electrónica.
- Contabilidad completa.
- Automatización avanzada de marketing.
- Analítica predictiva o inteligencia de negocios avanzada.

---

## 6. Comunidad del proyecto y actores

| Actor | Descripción | Responsabilidades o necesidades principales |
|---|---|---|
| Administrador | Usuario con mayor nivel de control dentro del sistema. | Administrar usuarios, revisar reportes, autorizar excepciones, consultar auditoría y supervisar la operación. |
| Asesor de ventas | Usuario encargado de registrar pedidos y condiciones comerciales. | Crear pedidos, consultar productos, registrar comprobantes externos y hacer seguimiento a clientes. |
| Bodeguero | Usuario encargado del control físico y lógico del inventario. | Consultar existencias, gestionar movimientos, confirmar entregas y revisar alertas de stock bajo. |
| Contador | Usuario orientado a consulta y revisión de información. | Consultar reportes, exportar información y revisar datos de auditoría sin modificar operaciones críticas. |
| Proveedor | Actor externo relacionado con el abastecimiento de productos. | Ser registrado y asociado a productos, compras o recepciones. |
| Cliente | Actor externo que realiza pedidos al negocio. | No opera directamente el sistema, pero su información se registra para pedidos, entrega e historial. |
| Docente y evaluadores | Interesados académicos del proyecto. | Revisar la coherencia técnica, funcional y arquitectónica de la solución. |

---

## 7. Línea base arquitectónica requerida

La línea base del proyecto exige que la arquitectura considere los siguientes elementos:

| Elemento requerido | Aplicación en Ordexxa |
|---|---|
| Baúl de secretos | Manejo seguro de credenciales y variables sensibles mediante Key Vault. |
| CI/CD | Automatización de integración y despliegue con GitHub Actions. |
| Análisis estático de código | Recomendación de uso de Sonar para revisar calidad y vulnerabilidades. |
| Identity Provider | Gestión federada de identidad mediante Keycloak. |
| API Gateway | Acceso obligatorio al backend a través de un gateway. |
| WAF | Protección perimetral de la aplicación web. |
| Monitoreo e instrumentación | Observabilidad con Prometheus y Grafana para logging, métricas y trazabilidad. |
| Notification Gateway | Envío de notificaciones operativas mediante Resend. |
| Catálogo de mensajes | Centralización de mensajes con Spring MessageSource. |
| Catálogo de parámetros | Configuración externalizable mediante archivos de configuración y variables de entorno. |
| Catálogo de notificaciones | Plantillas y reglas de notificación pendientes por definir en detalle. |
| Principios de diseño | Separación de responsabilidades, bajo acoplamiento y alta cohesión. |
| Clean Code | Código legible, mantenible y sin duplicación innecesaria. |
| Clean Architecture | Separación entre dominio, aplicación, infraestructura y componentes transversales. |
| APIs REST | Exposición de servicios mediante endpoints REST. |
| Swagger / OpenAPI | Documentación de servicios REST pendiente de formalizar en implementación. |
| HTTPS | Comunicación segura en accesos externos. |
| Aseguramiento de APIs | Autorización de consumo, validación de token y control de acceso. |
| Captcha | Pendiente por definir en el flujo de autenticación. |
| i18n | Preparación de mensajes centralizados para internacionalización. |
| OWASP ZAP / OWASP Sanitizer | Seguridad dinámica y sanitización de entradas pendiente de integración detallada. |
| Caché distribuida | Redis para datos de consulta frecuente. |
| OpenTelemetry / Prometheus / Grafana | Instrumentación y monitoreo del sistema. |
| Repositorio Git | Gestión del código y documentación en GitHub, con estrategia de ramificación pendiente por confirmar. |

---

## 8. Arquitectura de referencia

### 8.1 Arquetipo de referencia

El arquetipo de referencia representa los bloques principales de la solución, diferenciando componentes adoptados y componentes desarrollados por el equipo.

![Arquetipo de Referencia](./docs/assets/ArquetipoDeReferencia.png)

### 8.2 Arquitectura de referencia tecnológica

La arquitectura de referencia tecnológica presenta la selección concreta de plataformas, servicios y tecnologías para implementar los bloques arquitectónicos definidos.

![Arquitectura de Referencia](./docs/assets/ArquitecturaDeReferencia.png)

### 8.3 Componentes arquitectónicos principales

| Componente | Tipo de adquisición | Responsabilidad |
|---|---|---|
| CDN | Adoptado | Entregar el contenido estático del frontend de forma rápida y estable. |
| Blob Storage | Adoptado | Alojar archivos estáticos del frontend y posibles adjuntos del sistema. |
| Frontend Web Ordexxa | Desarrollo propio | Presentar la interfaz web para pedidos, inventario, productos, proveedores, usuarios y reportes. |
| Web Application Firewall | Adoptado | Proteger el acceso web expuesto a internet frente a tráfico malicioso. |
| API Gateway | Desarrollo propio | Centralizar la entrada a las APIs y evitar exposición directa del backend. |
| Identity and Access Management | Adoptado | Gestionar autenticación, autorización, roles y tokens. |
| CI/CD Pipeline | Adoptado | Automatizar construcción, pruebas y despliegue. |
| Monitoring Platform | Adoptado | Recolectar métricas, visualizar estado y detectar fallos. |
| Container Management | Adoptado | Orquestar contenedores de forma consistente en ambientes locales o de prueba. |
| Container | Adoptado | Empaquetar el backend y sus dependencias de forma reproducible. |
| Ordexxa Back End | Desarrollo propio | Implementar la lógica central del negocio. |
| Cache de datos | Adoptado | Reducir carga de consultas frecuentes sobre la base de datos. |
| Parameter Catalog | Adoptado | Centralizar parámetros de configuración del sistema. |
| Email Notification Gateway | Adoptado | Enviar notificaciones operativas. |
| Key Vault | Adoptado | Proteger secretos, credenciales y cadenas de conexión. |
| Message Catalog | Desarrollo propio | Centralizar mensajes, textos de error y plantillas del sistema. |
| Database Server | Adoptado | Hospedar la capa de datos del sistema. |
| Ordexxa Database SQL | Desarrollo propio | Almacenar datos transaccionales del negocio. |

---

## 9. Plataformas tecnológicas

### 9.1 Bloques de construcción adoptados

| Componente | Tecnología / proveedor | Propósito |
|---|---|---|
| WAF | Cloudflare WAF | Protección de la aplicación expuesta a internet. |
| CDN | Cloudflare CDN | Distribución del frontend estático. |
| Blob Storage | Cloudflare R2 | Almacenamiento de archivos estáticos y adjuntos opcionales. |
| IAM | Keycloak | Autenticación, autorización, roles y tokens. |
| CI/CD | GitHub Actions | Integración continua y despliegue continuo. |
| Monitoreo | Grafana + Prometheus | Métricas, tableros y diagnóstico operativo. |
| Contenedores | Docker Engine | Empaquetado reproducible del backend. |
| Orquestación local | Docker Compose | Levantamiento del stack de servicios en desarrollo. |
| Caché | Redis | Caché de catálogos, parámetros y consultas frecuentes. |
| Catálogo de parámetros | Configuración Spring Boot | Externalización de parámetros por entorno. |
| Notificaciones | Resend | Envío de correos operativos. |
| Baúl de secretos | HashiCorp Vault | Administración segura de secretos. |
| Servidor de base de datos | Railway | Hospedaje gestionado de PostgreSQL. |

### 9.2 Bloques de construcción desarrollados

| Componente | Tecnología principal | Propósito |
|---|---|---|
| Frontend Web Ordexxa | React 18 + Vite 5 + TypeScript | Interfaz web del sistema. |
| API Gateway | Spring Cloud Gateway 4.1.x | Enrutamiento, filtros y control de acceso hacia APIs. |
| Ordexxa Back End | Spring Boot 3.3.x + Java 21 LTS | Núcleo de lógica de negocio, APIs REST, validaciones y transacciones. |
| Message Catalog | Spring MessageSource | Centralización de mensajes del sistema. |
| Ordexxa Database SQL | PostgreSQL 16.x | Modelo relacional del sistema. |

### 9.3 Herramientas de desarrollo

| Herramienta | Uso |
|---|---|
| IntelliJ IDEA | Desarrollo del backend. |
| Visual Studio Code | Desarrollo del frontend. |
| Java 21 LTS | Lenguaje principal del backend. |
| TypeScript 5.x | Lenguaje principal del frontend. |
| Apache Maven 3.9.x | Gestión de dependencias del backend. |
| npm 10.x | Gestión de dependencias del frontend. |
| GitHub | Control de versiones y publicación de la documentación. |

---

## 10. Vista de despliegue

La vista de despliegue de Ordexxa se organiza alrededor de una arquitectura web con frontend estático, protección perimetral, gateway de APIs, backend contenerizado, servicios transversales, caché y base de datos relacional.

El usuario accede al sistema desde un navegador. La capa de Cloudflare protege y distribuye el frontend. Las peticiones hacia la lógica de negocio pasan por el API Gateway, que enruta las solicitudes hacia el backend. El backend consume servicios de identidad, secretos, caché, notificaciones, monitoreo y persistencia.

### 10.1 Relación general entre componentes

| Capa | Elementos |
|---|---|
| Cliente | Navegador web del usuario interno. |
| Entrega y protección web | Cloudflare CDN, Cloudflare WAF y Cloudflare R2. |
| Aplicación frontend | React + Vite + TypeScript. |
| Entrada a servicios | Spring Cloud Gateway. |
| Identidad | Keycloak. |
| Lógica de negocio | Backend Spring Boot sobre Java 21. |
| Datos y persistencia | PostgreSQL alojado en Railway. |
| Caché | Redis. |
| Secretos | HashiCorp Vault. |
| Notificaciones | Resend. |
| Monitoreo | Prometheus y Grafana. |
| Automatización | GitHub Actions y Docker. |

---

## 11. Vista lógica del backend

### 11.1 Responsabilidades del backend

El backend de Ordexxa es el núcleo funcional del sistema. Sus principales responsabilidades son:

- Exponer APIs REST para el frontend a través del API Gateway.
- Aplicar reglas de negocio sobre pedidos, pagos externos, reservas e inventario.
- Validar precio mínimo por producto.
- Controlar excepciones administrativas.
- Gestionar usuarios internos, roles y permisos.
- Registrar auditoría de operaciones críticas.
- Persistir información transaccional en PostgreSQL.
- Sincronizar pedidos, reservas, pagos y stock.
- Generar reportes operativos.
- Integrarse con Redis, Key Vault, Resend y servicios de monitoreo.
- Aplicar validaciones de entrada y sanitización de datos.

### 11.2 Componentes lógicos del backend

| Componente lógico | Responsabilidad |
|---|---|
| Seguridad y RBAC | Validar identidad, roles, permisos y acceso a recursos protegidos. |
| Usuarios internos | Registrar, consultar, actualizar e inactivar usuarios. |
| Clientes | Gestionar datos de clientes y direcciones de entrega. |
| Proveedores | Administrar proveedores y datos de abastecimiento. |
| Catálogo | Gestionar productos, categorías, marcas, estados y precios mínimos. |
| Inventario | Controlar stock disponible, stock reservado, ajustes, conteos y alertas. |
| Pedidos | Crear pedidos, reservar stock, calcular totales, registrar comprobantes y procesar pedidos. |
| Entregas | Registrar datos de entrega, transportadora y guía de forma informativa. |
| Devoluciones por garantía | Registrar devoluciones, motivo, evidencia y reposición o clasificación del producto. |
| Compras y recepciones | Registrar compras a proveedores y recepciones de mercancía. |
| Reportes | Generar reportes de ingresos, pedidos, productos, clientes y stock bajo. |
| Auditoría | Registrar cambios de estado, ajustes, excepciones y operaciones sensibles. |
| Notificaciones | Enviar alertas operativas mediante el gateway de correo. |
| Configuración y parámetros | Centralizar umbrales, tiempos de vencimiento, rutas y variables de entorno. |

### 11.3 Diagrama de componentes del backend

Pendiente por desarrollar y adjuntar.

Ruta definida para el repositorio:

[Diagrama de Componentes del Backend](./docs/assets/DiagramaDeComponentesDelBackend.png)

---

## 12. Vista lógica del frontend

### 12.1 Responsabilidades del frontend

El frontend de Ordexxa es la capa de interacción de los usuarios internos. Sus responsabilidades principales son:

- Presentar una interfaz clara para la operación diaria del negocio.
- Consumir APIs expuestas a través del API Gateway.
- Gestionar navegación entre módulos.
- Proteger rutas según sesión y permisos del usuario.
- Mostrar mensajes, validaciones, estados y alertas.
- Permitir el registro y consulta de pedidos, clientes, proveedores, productos e inventario.
- Presentar reportes operativos.
- Mantener consistencia visual entre módulos.
- Centralizar textos de interfaz para mejorar mantenibilidad e internacionalización futura.

### 12.2 Componentes lógicos del frontend

| Componente lógico | Responsabilidad |
|---|---|
| Autenticación | Gestionar inicio de sesión, cierre de sesión, token y rutas protegidas. |
| Layout y navegación | Definir estructura visual, menú principal y distribución de módulos. |
| Dashboard | Presentar indicadores básicos de pedidos, ventas e inventario. |
| Pedidos | Crear, consultar, editar y procesar pedidos según permisos. |
| Productos y catálogo | Administrar productos, categorías, marcas y precios. |
| Inventario | Consultar stock, reservas, alertas, conteos y ajustes. |
| Clientes | Gestionar datos básicos e información de entrega. |
| Proveedores | Registrar y consultar proveedores. |
| Reportes | Visualizar reportes operativos y exportaciones permitidas. |
| Administración | Gestionar usuarios, roles y configuraciones permitidas. |
| Servicios de API | Centralizar consumo HTTP hacia el API Gateway. |
| Componentes reutilizables | Formularios, tablas, filtros, botones, mensajes y validaciones. |
| Catálogo de mensajes / i18n | Centralizar textos visibles de la interfaz. |

### 12.3 Diagrama de componentes del frontend

Pendiente por desarrollar y adjuntar.

Ruta definida para el repositorio:

[Diagrama de Componentes del Frontend](./docs/assets/DiagramaDeComponentesDelFrontend.png)

---

## 13. Drivers arquitectónicos y atributos de calidad

### 13.1 Matriz de trade-off

La priorización de atributos de calidad para Ordexxa se organiza de la siguiente forma. El número menor representa mayor prioridad dentro del trade-off definido.

| Prioridad | Atributo de calidad |
|---:|---|
| 1 | Experiencia de usuario / usabilidad |
| 2 | Confiabilidad |
| 3 | Disponibilidad |
| 4 | Rendimiento |
| 5 | Seguridad |
| 6 | Capacidad para ser mantenido |
| 7 | Escalabilidad |

### 13.2 Ponderación de atributos de calidad por roles

La siguiente tabla refleja la valoración de atributos de calidad por rol. En la escala usada, los valores menores representan mayor prioridad percibida por el actor.

| Atributo de calidad | Administrador | Asesor comercial | Bodeguero | Cliente | Contador | Proveedor | Puntuación total | Ponderación global |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Experiencia de usuario / usabilidad | 1 | 1 | 2 | 1 | 3 | 2 | 10 | 6% |
| Confiabilidad | 3 | 4 | 1 | 3 | 1 | 1 | 13 | 8% |
| Disponibilidad | 4 | 3 | 4 | 2 | 4 | 3 | 20 | 12% |
| Seguridad | 2 | 5 | 5 | 5 | 2 | 4 | 23 | 14% |
| Rendimiento | 5 | 2 | 3 | 4 | 5 | 5 | 24 | 14% |
| Capacidad para ser mantenido | 6 | 6 | 6 | 6 | 6 | 6 | 36 | 21% |
| Escalabilidad | 7 | 7 | 7 | 7 | 7 | 7 | 42 | 25% |
| **Total** | **28** | **28** | **28** | **28** | **28** | **28** | **168** | **100%** |

### 13.3 Mapa de empatía

El mapa de empatía permite visualizar la priorización de los atributos de calidad según los diferentes actores considerados para Ordexxa.

![Mapa de Empatía](./docs/assets/MapaDeEmpatia.png)

### 13.4 Escenarios de calidad priorizados

| Prioridad | Código | Atributo | Escenario de calidad |
|---:|---|---|---|
| 1 | ESC-CAL-CON-0001 | Confiabilidad | Al crear un pedido en estado pendiente-pago, el sistema debe reservar exactamente las cantidades solicitadas y reflejarlas como stock reservado sin generar valores negativos. |
| 2 | ESC-CAL-SEG-0008 | Seguridad | Cada cambio de estado de pedido, ajuste de inventario o autorización excepcional debe quedar registrado con quién lo hizo, qué cambió y cuándo. |
| 3 | ESC-CAL-CON-0003 | Confiabilidad | Si el usuario presiona más de una vez “Procesar pedido”, el sistema debe registrar una sola confirmación de pago y descontar el stock una sola vez. |
| 4 | ESC-CAL-REN-0005 | Rendimiento | Al procesar un pedido con comprobante válido, el cambio a estado procesado y el descuento del stock reservado deben completarse en máximo 4 segundos. |
| 5 | ESC-CAL-SEG-0003 | Seguridad | Un bodeguero o asesor no debe poder autorizar ventas por debajo del precio piso; solo un administrador puede hacerlo registrando el motivo. |
| 6 | ESC-CAL-USA-0001 | Usabilidad | Al crear un pedido nuevo, el asesor debe completar cliente, ítems y confirmación en máximo 3 pasos visibles, pudiendo retroceder sin perder datos. |
| 7 | ESC-CAL-DIS-0008 | Disponibilidad | Si el job de vencimiento falla repetidamente, el sistema debe generar una alerta visible al responsable antes de que el stock reservado quede bloqueado por más de 30 minutos. |
| 8 | ESC-CAL-REN-0007 | Rendimiento | Un reporte mensual de ventas con top productos y clientes frecuentes debe generarse en pantalla en máximo 8 segundos. |
| 9 | ESC-CAL-CON-0007 | Confiabilidad | Un pedido no debe pasar a procesado si el valor registrado del comprobante de pago es menor al total del pedido. |
| 10 | ESC-CAL-REN-0001 | Rendimiento | Al buscar un producto por SKU o texto sobre un catálogo de hasta 5.000 referencias, la primera página de resultados debe mostrarse en máximo 2 segundos. |

### 13.5 Especificación resumida de escenarios principales

| Código | Nombre | Objetivo | Medida de respuesta |
|---|---|---|---|
| ESC-CAL-CON-0001 | Crear pedido pendiente-pago reservando stock de forma consistente. | Asegurar coherencia entre pedido e inventario. | En el 100% de los casos válidos, la cantidad reservada coincide exactamente con lo pedido, el stock no queda negativo y la confirmación es visible en máximo 3 segundos. |
| ESC-CAL-SEG-0008 | Registrar auditoría completa de cambios críticos. | Garantizar que las acciones críticas del negocio queden registradas con suficiente detalle para control interno. | El 100% de las acciones críticas generan auditoría en la misma operación y el registro puede consultarse por filtros en máximo 2 segundos. |
| ESC-CAL-CON-0003 | Evitar duplicados al procesar un pedido por reintento. | Prevenir doble descuento de inventario por doble clic, timeout o reintento. | Solo se crea un resultado final por pedido y el stock se descuenta una sola vez. |
| ESC-CAL-REN-0005 | Procesar pedido confirmado en máximo 4 segundos. | Mantener ágil el flujo de confirmación comercial. | En al menos el 95% de los casos con hasta 15 líneas, la operación finaliza en 4 segundos o menos. |
| ESC-CAL-SEG-0003 | Autorizar precio por debajo del piso solo con rol administrador. | Proteger la política comercial del negocio. | El 100% de intentos no autorizados son bloqueados y las excepciones autorizadas quedan auditadas. |

---

## 14. Funcionalidades críticas

| Identificador | Requisito funcional | Justificación |
|---|---|---|
| RF-010 | El sistema debe restringir el acceso a módulos y acciones según el rol y los permisos asignados al usuario autenticado. | Garantiza separación de funciones entre administración, ventas, bodega y consulta de reportes. |
| RF-054 | El sistema debe mostrar alertas visibles de stock bajo a los usuarios autorizados. | Permite detectar tarde el desabastecimiento y perder ventas por falta de reposición oportuna. |
| RF-060 | El sistema debe reservar automáticamente el stock de cada producto incluido en un pedido pendiente-pago. | Evita la sobreventa mientras el cliente completa el prepago. |
| RF-063 | El sistema debe impedir registrar precios por debajo del precio mínimo del producto. | Protege el margen comercial y formaliza una política crítica del negocio. |
| RF-066 | El sistema debe calcular automáticamente el subtotal, los descuentos, los impuestos y el total general del pedido. | La credibilidad del sistema depende de que los montos del pedido sean correctos. |
| RF-069 | El sistema debe permitir registrar el comprobante de pago externo del pedido con referencia, banco, fecha, valor y adjunto opcional. | Funciona como puente entre la negociación externa y la confirmación interna del pedido. |
| RF-070 | El sistema debe impedir procesar un pedido si el valor pagado registrado es inferior al total exigido por la política vigente. | Impide confirmar ventas sin respaldo de pago suficiente. |
| RF-072 | El sistema debe descontar del inventario el stock previamente reservado al procesar el pedido. | Sincroniza la confirmación de la venta con la salida real del inventario. |
| RF-074 | El sistema debe permitir consultar pedidos por número, cliente, fecha, estado o responsable y mostrar su detalle completo. | Ordexxa debe convertirse en fuente interna de verdad sobre lo negociado, pagado, entregado y modificado. |
| RF-077 | El sistema debe cancelar automáticamente los pedidos cuya fecha límite de pago haya vencido. | Libera automáticamente unidades que no deben seguir bloqueadas por pedidos vencidos. |
| RF-088 | El sistema debe permitir generar reportes de ingresos y cantidad de pedidos procesados por día, semana o mes. | Aporta valor gerencial para seguimiento y toma de decisiones. |
| RF-099 | El sistema debe permitir al administrador registrar proveedores con información obligatoria y productos asociados. | Mantiene actualizada la fuente de abastecimiento del inventario. |

---

## 15. Restricciones técnicas

| Tipo | Restricción técnica | Justificación |
|---|---|---|
| Prácticas de diseño | Propender por una arquitectura limpia y modular. | Permite separar dominio, aplicación, infraestructura y componentes transversales. |
| Prácticas de diseño | Aplicar principios SOLID. | Favorece mantenibilidad, extensibilidad y claridad de responsabilidades. |
| Patrones de diseño | Aplicar patrones y principios que promuevan bajo acoplamiento y alta cohesión. | Evita que cambios en inventario, pedidos o reportes afecten innecesariamente otros módulos. |
| Implementación | Aplicar código limpio y evitar código desordenado, duplicado o difícil de mantener. | Reduce errores y facilita continuidad del desarrollo. |
| Prácticas de diseño | Construir componentes y módulos reutilizables. | Acelera el desarrollo y mantiene coherencia entre formularios, tablas y validaciones. |
| Marco metodológico | Usar Scrum como marco principal, complementado con prácticas ágiles ligeras. | Permite trabajar en iteraciones cortas y priorizar funcionalidades críticas. |
| Metodológico | Mantener documentación mínima y viva. | Favorece continuidad del proyecto y explicación de decisiones técnicas. |
| Prácticas DevOps | Adoptar prácticas DevOps ligeras con control de versiones, CI/CD y despliegues simples. | Permite detectar errores temprano y entregar avances incrementales. |
| Prácticas DevOps | Adoptar selectivamente los 12 factores de aplicación. | Mejora portabilidad, configuración por entorno, dependencias declaradas y manejo de logs. |

---

## 16. Restricciones de negocio

| Tipo | Restricción de negocio | Plan de acción |
|---|---|---|
| Proceso / Operativa | La negociación comercial con el cliente se realiza fuera del sistema, principalmente por WhatsApp, y Ordexxa solo formaliza el pedido acordado. | Diseñar el módulo de pedidos para registrar condiciones negociadas, observaciones y evidencia opcional, sin incluir chat ni automatización comercial avanzada. |
| Proceso / Operativa | Ningún pedido se considera confirmado hasta que el negocio verifique el prepago realizado por el cliente. | Definir estados de pedido coherentes con esta política y exigir el registro del comprobante antes de pasar el pedido a procesado. |
| Alcance | Ordexxa no procesa pagos ni se integra con pasarelas; solo registra los datos del pago externo realizado por el cliente. | Implementar un registro de comprobante con número de transacción, banco, fecha, valor y soporte adjunto opcional. |
| Proceso / Operativa | Ningún producto puede venderse por debajo del precio mínimo definido, salvo autorización explícita del administrador. | Validar en el sistema el precio mínimo por producto y permitir excepciones solo a usuarios autorizados, dejando motivo registrado. |
| Proceso / Operativa | Al registrar un pedido pendiente de pago, el sistema debe reservar las cantidades solicitadas del inventario. | Manejar stock disponible y stock reservado como valores diferenciados dentro del flujo de pedidos. |
| Tiempo | Si el cliente no paga dentro del plazo definido, la reserva del pedido debe liberarse. | Definir fecha límite de pago por pedido y liberar automáticamente la reserva cuando el pedido venza o sea cancelado. |
| Proceso / Operativa | Un pedido no puede marcarse como entregado si no tiene completos los datos básicos de entrega del cliente. | Validar antes del cierre del pedido la existencia de nombre, contacto, dirección y demás datos mínimos definidos por el negocio. |
| Proceso / Operativa | Las devoluciones aceptadas por garantía no generan devolución de dinero; se atienden mediante reposición o manejo del producto como defectuoso. | Registrar devoluciones con motivo y evidencia, y manejar la reposición o clasificación del producto en estado de garantía. |
| Humano | Las acciones sensibles deben estar restringidas por rol. | Definir permisos mínimos para asesor, bodeguero, contador y administrador. |

---

## 17. Seguridad, integración y operación

### 17.1 Vista de seguridad

| Capa | Control |
|---|---|
| Perímetro | Cloudflare WAF filtra tráfico malicioso. |
| Entrega web | Cloudflare CDN entrega contenido estático del frontend. |
| Transporte | Comunicación mediante HTTPS. |
| Identidad | Keycloak gestiona autenticación, tokens y roles. |
| Entrada a APIs | API Gateway centraliza el acceso hacia backend. |
| Backend | Validación de reglas de negocio, permisos y datos de entrada. |
| Datos sensibles | Key Vault protege secretos y credenciales. |
| Persistencia | PostgreSQL mantiene consistencia transaccional. |
| Auditoría | Bitácora de operaciones críticas. |
| Monitoreo | Prometheus y Grafana permiten diagnóstico operativo. |

### 17.2 Flujo general de integración

1. El usuario accede al sistema desde el navegador.
2. El tráfico pasa por WAF y CDN.
3. El usuario se autentica mediante Keycloak.
4. El frontend obtiene un token válido.
5. Las peticiones se envían al API Gateway.
6. El API Gateway enruta las solicitudes al backend.
7. El backend ejecuta casos de uso y reglas de negocio.
8. PostgreSQL almacena los datos transaccionales.
9. Redis acelera consultas frecuentes.
10. Resend envía notificaciones operativas cuando aplique.
11. Prometheus y Grafana permiten observar estado y métricas del sistema.

---

## 18. Trazabilidad entre requisitos y arquitectura

| Necesidad | Soporte arquitectónico |
|---|---|
| Autenticación y roles | Keycloak, API Gateway, validación en backend y rutas protegidas en frontend. |
| Evitar acceso directo al backend | API Gateway como punto de entrada obligatorio. |
| Registro de pedidos | Módulo de pedidos en backend y vistas específicas en frontend. |
| Reserva de stock | Backend transaccional, módulo de inventario y PostgreSQL. |
| Control de precio mínimo | Regla de dominio en backend, validación en frontend y auditoría de excepciones. |
| Registro de comprobantes externos | Módulo de pedidos, persistencia en PostgreSQL y adjunto opcional. |
| Procesamiento de pedido | Validación de pago, cambio de estado y descuento de stock reservado. |
| Cancelación automática por vencimiento | Job programado, auditoría, monitoreo y alerta operativa. |
| Alertas de stock bajo | Módulo de inventario, frontend, Redis y notificaciones. |
| Reportes | Módulo de reportes, consultas optimizadas y exportaciones. |
| Auditoría | Componente transversal de bitácora. |
| Seguridad de APIs | HTTPS, WAF, API Gateway, Keycloak y validación de permisos. |
| Monitoreo | Prometheus, Grafana y métricas del backend. |
| CI/CD | GitHub Actions y despliegue automatizado. |
| Gestión de secretos | HashiCorp Vault. |
| Internacionalización | Spring MessageSource y organización de mensajes. |
| Caché | Redis para datos de consulta frecuente. |

---

## 19. Diagramas pendientes por desarrollar

Los siguientes diagramas deben desarrollarse y guardarse posteriormente en la carpeta `docs/assets` con los nombres indicados. En este momento solo se dejan como hipervínculos para que, cuando las imágenes sean creadas y subidas con esos nombres, el documento quede actualizado automáticamente.

| Diagrama | Ruta exacta que debe usarse en el repositorio |
|---|---|
| Diagrama de componentes del backend | `./docs/assets/DiagramaDeComponentesDelBackend.png` |
| Diagrama de paquetes del backend | `./docs/assets/DiagramaDePaquetesDelBackend.png` |
| Diagrama de componentes del frontend | `./docs/assets/DiagramaDeComponentesDelFrontend.png` |
| Diagrama de paquetes del frontend | `./docs/assets/DiagramaDePaquetesDelFrontend.png` |
| Diagrama de secuencia | `./docs/assets/DiagramaDeSecuenciaProcesarPedido.png` |

Referencias preparadas:

- [Diagrama de Componentes del Backend](./docs/assets/DiagramaDeComponentesDelBackend.png)
- [Diagrama de Paquetes del Backend](./docs/assets/DiagramaDePaquetesDelBackend.png)
- [Diagrama de Componentes del Frontend](./docs/assets/DiagramaDeComponentesDelFrontend.png)
- [Diagrama de Paquetes del Frontend](./docs/assets/DiagramaDePaquetesDelFrontend.png)
- [Diagrama de Secuencia - Procesar Pedido](./docs/assets/DiagramaDeSecuenciaProcesarPedido.png)

---

## 20. Pendientes por confirmar

| Pendiente | Observación |
|---|---|
| Diagrama de componentes del backend | Pendiente por crear y subir a `docs/assets`. |
| Diagrama de paquetes del backend | Pendiente por crear y subir a `docs/assets`. |
| Diagrama de componentes del frontend | Pendiente por crear y subir a `docs/assets`. |
| Diagrama de paquetes del frontend | Pendiente por crear y subir a `docs/assets`. |
| Diagrama de secuencia | Pendiente por definir si se hará sobre creación de pedido, procesamiento de pedido o vencimiento de reserva. |
| Estrategia de ramificación Git | Se recomienda una estrategia simple con `main`, `develop` y ramas `feature/*`. |
| Swagger / OpenAPI | Pendiente por formalizar durante la implementación del backend. |
| OWASP ZAP | Pendiente por confirmar su integración exacta en CI/CD. |
| OWASP Sanitizer | Pendiente por confirmar su uso exacto en formularios y entradas libres. |
| Captcha | Pendiente por definir si se implementará desde Keycloak, Cloudflare u otra herramienta. |

---

## 21. Conclusión

Ordexxa se plantea como una solución web modular, segura y realista para apoyar la operación comercial de Importados Vape. Su arquitectura separa frontend, API Gateway, backend, seguridad, caché, monitoreo, notificaciones y base de datos, lo que permite distribuir responsabilidades y mantener una estructura clara para el desarrollo.

El sistema prioriza la consistencia entre pedidos e inventario, el control de roles, la trazabilidad de acciones críticas, la facilidad de uso y la mantenibilidad. Además, la arquitectura propuesta se ajusta al contexto académico del proyecto, evitando una solución sobredimensionada y dejando una base suficiente para evolucionar el sistema en futuras iteraciones.

Los diagramas pendientes deberán agregarse posteriormente en la carpeta `docs/assets` con los nombres definidos, de forma que las referencias incluidas en este documento funcionen automáticamente en GitHub.
