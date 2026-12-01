# Ejercicios T04: Computación en la nube (cloud, edge, fog y mist)

## EC4.1 — ¿IaaS, PaaS o SaaS?

| # | Servicio | Modelo |
| :-: | :--- | :---: |
| 1 | Amazon EC2 | IaaS |
| 2 | Google Workspace (Gmail, Docs) | SaaS |
| 3 | Heroku (desplegar una web) | PaaS |
| 4 | GitHub | SaaS |
| 5 | Salesforce | SaaS |
| 6 | Azure Virtual Machines | IaaS |
| 7 | Microsoft 365 | SaaS |
| 8 | Google App Engine | PaaS |

## EC4.2 — Modelos de despliegue

| Escenario | Modelo |
| :--- | :--- |
| Una pyme TIC de 10 personas contrata Google Workspace. | Cloud pública |
| Una consultoría IT aloja una aplicación en AWS para un cliente bancario europeo que obliga a mantener todos los datos en la UE. | Cloud pública (con geolocalización en la UE) |
| Varios hospitales públicos catalanes comparten una plataforma de gestión de pruebas médicas. | Cloud comunitaria |
| Una empresa de SaaS distribuye su servicio entre AWS y Azure para evitar depender de un único proveedor. | Multi-cloud |

## EC4.3 — ¿Qué gestiona el cliente?

| Nivel | Qué gestiona el cliente | Qué gestiona el proveedor |
| :--- | :--- | :--- |
| IaaS | Sistema operativo, runtime, middleware, datos y aplicaciones. | Servidores, red, disco/almacenamiento y virtualización. |
| PaaS | Datos y aplicaciones. | Servidores, red, disco, virtualización, SO, runtime, middleware y plataforma. |
| SaaS | Uso y configuración de la aplicación (y sus datos). | Todo el software y toda la infraestructura. |

## EC4.4 — Funciones principales de la cloud

| Función | Ejemplo |
| :--- | :--- |
| 1. Procesamiento de datos | Google Cloud SQL |
| 2. Intercambio de información | CloudFront CDN |
| 3. Ejecución de aplicaciones | AWS Lambda *(o Azure App Service / Amazon EC2)* |
| 4. Almacenamiento | Amazon S3 |

## EC4.5 — ¿Edge o cloud?

| Escenario | Decisión | Justificación |
| :--- | :---: | :--- |
| 1. Un coche autónomo detecta un peligro inminente y debe frenar. | Edge | Exige reacción inmediata en milisegundos sin depender de la latencia de red. |
| 2. Una web de comercio electrónico recomienda productos basándose en el historial del cliente. | Cloud | Aprovecha el cómputo centralizado y el análisis sobre datos históricos en la nube. |
| 3. Gafas AR que quieren reconocer objetos en menos de 50 ms. | Edge | Requiere muy baja latencia (< 50 ms) y procesamiento local rápido. |
| 4. Entrenamiento mensual de un modelo de IA con datos de los últimos 30 días. | Cloud | Es un proceso diferido y exigente en cómputo y almacenamiento histórico. |
| 5. Sensor de una fábrica que debe filtrar lecturas normales y solo enviar alarmas. | Edge | Filtra en el borde para ahorrar ancho de banda y evitar envíos innecesarios. |
| 6. Un dispositivo médico que debe seguir funcionando aunque la red caiga. | Edge | Mantiene la operación local sin depender de conexión continua a la nube. |

## EC4.6 — Cloud vs. edge vs. fog vs. mist

| Actividad | Nivel | Justificación |
| :--- | :---: | :--- |
| Control de un brazo robótico en tiempo real (ms). | Edge | Necesita latencia mínima y respuesta inmediata cerca del equipo. |
| Agregación de datos de 50 sensores de una nave industrial cada segundo. | Fog | Se realiza en la red local / gateway o servidor local antes de subir a la cloud. |
| Cálculo mensual de KPIs de producción de toda la planta. | Cloud | Análisis consolidado y diferido sobre datos históricos en la nube. |
| Filtrado de una lectura de temperatura dentro del propio sensor. | Mist | La lógica se ejecuta directamente en el sensor o microcontrolador. |
| Entrenamiento de un modelo de IA con 1 año de datos. | Cloud | Requiere alta capacidad de cómputo y almacenamiento histórico centralizado. |
| Pasarela entre [redes/capas] críticas dentro de un clúster de dispositivos IoT. | Fog | Actúa como nodo/pasarela de red local coordinando el tráfico del clúster. |

## EC4.7 — Ventajas de la cloud en sistemas conectados

* **Escalabilidad y elasticidad:** Absorbe picos repentinos de miles de sensores y el crecimiento del sistema sin rediseñar la infraestructura.
* **Coste adaptado al uso:** Se paga por consumo real (pay-as-you-go), ideal cuando la carga normal es baja y hay picos puntuales.
* **Disponibilidad global y geolocalización:** Despliegue en regiones europeas con alta disponibilidad (SLA) y menor latencia.
* **Seguridad gestionada y continuidad:** Incluye actualizaciones, monitorización, backups y recuperación sin gestionar hardware propio.
* **Integración rápida:** Facilita conectar bases de datos, analítica, alertas y otros servicios gestionados.

## EC4.8 — Arquitectura híbrida para una consultora IT

```mermaid
flowchart TB
    S["Sensores / maquinas"] --> E["Edge: control local y baja latencia"]
    E --> F["Fog: agregacion LAN y bufer"]
    F --> CP["Cloud privada: datos UE / sensibles"]
    F --> PU["Cloud publica: analitica, ML y escala"]
```

- **Dónde va cada componente:** *Edge* en planta/máquina (baja latencia y filtrado); *fog* en LAN de planta (agregación y búfer); *cloud privada* para datos regulados/UE; *cloud pública* para escalabilidad, analítica/ML y clientes sin restricción UE.
- **Qué datos viajan entre capas:** *Edge* -> *fog*: eventos y alertas filtradas; *fog* -> *cloud* (privada o pública): resúmenes y métricas; *cloud* -> *fog*/*edge*: configuraciones, umbrales y actualizaciones.
- **Ventajas:** Une baja latencia y resiliencia local con cumplimiento normativo y elasticidad cloud.
- **Riesgo principal y mitigación:** Envío/almacenamiento de datos fuera del entorno o región permitida (y complejidad híbrida). Se mitiga con etiquetado de políticas, enrutamiento estricto, cifrado y auditoría.