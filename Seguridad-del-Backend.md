# Seguridad del Backend

Esta página detalla las medidas de seguridad implementadas en el backend de nuestra aplicación, que se ejecuta en Python Anywhere y es responsable de interactuar con la API de Instagram y servir los datos al frontend.

## Manejo del Token de Acceso a la API de Meta

Como se mencionó en la [Introducción a la Ciberseguridad](https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/wiki/Ciberseguridad-%C2%B7-Introducci%C3%B3n), la protección del token de acceso a la API de Meta es una prioridad. Las siguientes medidas se han implementado para garantizar su seguridad:

* **Almacenamiento mediante Variables de Entorno:** El token de acceso se almacena como una variable de entorno en la configuración de Python Anywhere. Esto evita que el token esté hardcodeado en el código fuente y reduce el riesgo de exposición accidental en el repositorio o en los archivos del proyecto.
* **Acceso Restringido:** El token solo es accedido por el módulo específico del backend responsable de realizar las llamadas a la API de Meta. Se limita su acceso a otras partes de la aplicación.
* **Evitar el Logging del Token:** Bajo ninguna circunstancia se incluye el token de acceso en los archivos de registro (logs) de la aplicación. Esto previene su exposición en caso de que los logs sean accedidos por personal no autorizado o si se produce una brecha de seguridad en los logs.
* **Transmisión Segura (Interna):** Aunque el token reside en el servidor, cualquier transmisión interna dentro del backend se realiza de forma segura para evitar su interceptación.

## Seguridad de la API del Backend (Endpoints)

Nuestro backend expone un endpoint (`/top-canciones`) para que el frontend obtenga los datos del top 50. La seguridad de este endpoint se considera de la siguiente manera:

* **CORS (Cross-Origin Resource Sharing):** Se ha configurado CORS para permitir solicitudes únicamente desde el dominio de nuestro frontend en GitHub Pages. Esto evita que otros sitios web maliciosos puedan hacer solicitudes a nuestro backend y potencialmente abusar de sus recursos. La configuración específica de CORS se realiza en la aplicación Flask.
* **Validación de Entrada (si aplica en el futuro):** Aunque actualmente el endpoint `/top-canciones` no recibe parámetros del usuario, en el futuro, si se añaden funcionalidades que requieran entrada del usuario, se implementarán mecanismos robustos de validación para prevenir ataques de inyección y otros tipos de manipulación maliciosa.
* **Limitación de Tasa (Rate Limiting) (Consideración Futura):** Para prevenir ataques de denegación de servicio (DoS), se podría considerar la implementación de limitación de tasa en los endpoints del backend en el futuro.

## Seguridad de la Base de Datos (Si se Implementa)

Si en el futuro decidimos implementar una base de datos (por ejemplo, SQLite) para almacenar los datos del top 50, se aplicarán las siguientes consideraciones de seguridad:

* **Acceso Controlado:** El acceso a la base de datos estará estrictamente limitado a las partes del backend que necesiten interactuar con ella.
* **Almacenamiento Seguro de Credenciales (si aplica):** Si la base de datos requiere credenciales de acceso, estas se gestionarán de forma segura (por ejemplo, mediante variables de entorno).
* **Prevención de Inyecciones SQL (si aplica):** Al construir consultas a la base de datos, se utilizarán prácticas seguras (como ORMs o consultas parametrizadas) para prevenir ataques de inyección SQL.

## Actualizaciones y Dependencias

* **Mantenimiento Activo:** Nos comprometemos a mantener actualizadas las librerías y dependencias utilizadas en el backend (Flask, `requests`, etc.) para corregir cualquier vulnerabilidad de seguridad conocida que se descubra.
* **Revisión de Seguridad:** Periódicamente, se revisará la configuración y el código del backend para identificar posibles vulnerabilidades o áreas de mejora en la seguridad.

## Consideraciones Específicas de Python Anywhere

* **Seguridad de la Plataforma:** Confiamos en las medidas de seguridad implementadas por Python Anywhere a nivel de infraestructura. Sin embargo, seguimos las mejores prácticas para asegurar nuestra propia aplicación dentro de este entorno.
* **Permisos de Archivos:** Se asegura que los archivos de la aplicación en Python Anywhere tengan los permisos adecuados para evitar el acceso no autorizado.