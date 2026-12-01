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