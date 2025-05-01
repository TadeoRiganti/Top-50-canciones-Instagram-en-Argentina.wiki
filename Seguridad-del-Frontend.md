# Seguridad del Frontend

Esta página describe las consideraciones de seguridad implementadas en el frontend de nuestra aplicación, que se sirve como archivos estáticos (HTML, CSS, JavaScript) a través de GitHub Pages.

## Prevención de Cross-Site Scripting (XSS)

El Cross-Site Scripting (XSS) es un tipo de vulnerabilidad que permite a atacantes inyectar código malicioso (generalmente JavaScript) en un sitio web visto por otros usuarios. Dado que nuestro frontend principalmente muestra datos obtenidos de forma segura del backend, las principales medidas para prevenir XSS se centran en cómo se manipula el DOM (Document Object Model) con los datos recibidos:

* **Escapado de Datos (Contexto HTML):** Cuando el código JavaScript inserta dinámicamente datos en el HTML (por ejemplo, el título y el autor de la canción en la tabla), se asegura que estos datos se traten de forma segura para evitar que se interpreten como código HTML o JavaScript. Esto generalmente implica usar métodos del DOM como `textContent` en lugar de `innerHTML` para insertar texto plano.
* **Confianza en la Fuente de Datos:** Confiamos en que el backend, al procesar los datos de la API de Meta, realiza las validaciones y el saneamiento necesarios antes de enviarlos al frontend. Esto reduce el riesgo de que el frontend reciba datos maliciosos desde el backend.
* **Revisión del Código:** Se realiza una revisión cuidadosa del código JavaScript para identificar y corregir cualquier posible punto donde se puedan introducir vulnerabilidades XSS al manipular los datos dinámicamente.

## Manejo de Datos en el Frontend

Actualmente, nuestro frontend principalmente recibe y muestra datos. No se almacena información sensible de forma persistente en el navegador del usuario (ni en LocalStorage, ni en cookies). En el futuro, si se requiere almacenar información en el frontend, se evaluarán cuidadosamente las implicaciones de seguridad y se implementarán las medidas de protección adecuadas.

**Qué NO hacer en el Frontend:**

* **No incluir el token de acceso a la API de Meta directamente en el código JavaScript.**
* **No almacenar el token de acceso en LocalStorage o cookies.**
* **Evitar el uso indiscriminado de `innerHTML` para insertar datos dinámicos; preferir `textContent` cuando sea apropiado.**
* **Tener precaución al integrar código o librerías de terceros, ya que podrían introducir vulnerabilidades XSS.**

## Comunicación Segura (HTTPS)

GitHub Pages sirve todos los sitios web a través de HTTPS de forma predeterminada. Esto asegura que la comunicación entre el navegador del usuario y el servidor de GitHub Pages esté cifrada, protegiendo los datos en tránsito de posibles interceptaciones (ataques Man-in-the-Middle).

## Seguridad de las Dependencias del Frontend (Consideración Futura)

Actualmente, nuestro frontend no utiliza frameworks o librerías de terceros. Sin embargo, si en el futuro se incorporan dependencias de JavaScript, se tomarán las siguientes precauciones:

* **Selección Cuidadosa:** Se elegirán librerías de fuentes confiables y con un historial de seguridad sólido.
* **Mantenimiento y Actualizaciones:** Las dependencias se mantendrán actualizadas a las últimas versiones para corregir cualquier vulnerabilidad de seguridad conocida.
* **Auditoría de Seguridad:** Se considerará la realización de auditorías de seguridad de las dependencias si el proyecto crece en complejidad.

El objetivo de estas medidas es asegurar que nuestro frontend sea robusto contra las amenazas de seguridad comunes en el lado del cliente y que la información mostrada a los usuarios sea confiable y segura.