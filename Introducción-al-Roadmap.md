El proyecto consiste en desarrollar una aplicación web que mostrará un ranking diario de canciones.
El backend se construirá con Python Flask para manejar las peticiones y la lógica de integración con las APIs, mientras que el frontend se encargará de la presentación de los datos.

Inicialmente, se obtendrán los datos básicos (posición, canción, autor) de la API de Meta y se mostrarán en una tabla. 
En etapas posteriores, se integrará la API de Spotify para enriquecer la información con enlaces a las canciones y la posibilidad de escuchar previsualizaciones de audio directamente desde la tabla. 

# Desarrollo de Ranking de Canciones Diario

Esta página describe el plan de desarrollo para una aplicación web que muestra un ranking diario de canciones. El desarrollo se realizará en tres sprints, utilizando un backend en Python Flask y consumiendo diversas APIs.

## Objetivo General

Crear una página web que muestre un ranking diario de canciones, proporcionando información básica (posición, canción, autor) inicialmente, y luego enriqueciéndose con enlaces a Spotify y la posibilidad de escuchar una previsualización.

## Stack Tecnológico

* *Backend:* Python Flask
* *APIs a Consumir:*
    * API de Meta (para obtener el ranking inicial)
    * API de Spotify (para obtener IDs, enlaces y previsualizaciones de audio)
* *Frontend:* HTML, CSS, JavaScript

## Plan de Desarrollo por Sprints

### Sprint 1: Mostrar Ranking Inicial con la API de Meta

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/63478107c4dcd76fd445b3028663007657a3b775/static/img/T50-prev-chromeless-home_ranking-sprint_1.png"></div>

*Objetivo:* Implementar la funcionalidad básica para mostrar una tabla con el ranking diario de canciones, obteniendo los datos de la API de Meta. La tabla incluirá la posición, el nombre de la canción y el nombre del autor.

*Backend (Flask):*

* Crear un endpoint /ranking-diario.
* Implementar la lógica dentro de este endpoint para:
    * Realizar una petición a la API de Meta para obtener los datos del ranking.
    * Procesar la respuesta de la API de Meta para extraer la posición, el nombre de la canción y el autor.
    * Estructurar los datos en formato JSON (una lista de diccionarios). Ejemplo:
        json
        [
          {"posicion": 1, "cancion": "Nombre de la Canción 1", "autor": "Autor 1"},
          {"posicion": 2, "cancion": "Nombre de la Canción 2", "autor": "Autor 2"},
          // ... más canciones
        ]
        
    * Responder al frontend con estos datos en formato JSON utilizando jsonify().

*Frontend:*

* Al cargar la página, realizar una petición GET al endpoint /ranking-diario del backend.
* Recibir la respuesta JSON.
* Utilizar JavaScript para crear dinámicamente una tabla HTML y mostrar los datos recibidos (posición, canción, autor) en sus respectivas columnas.
* Implementar un manejo básico de errores en caso de fallo en la petición a la API.

*Entregables del Sprint 1:*

* Endpoint /ranking-diario funcional en el backend Flask.
* Tabla HTML en el frontend que muestra el ranking de canciones obtenido de la API de Meta.

### Sprint 2: Obtener Enlace de Spotify

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/63478107c4dcd76fd445b3028663007657a3b775/static/img/T50-prev-chromeless-home_ranking-sprint_2.png"></div>

*Objetivo:* Enriquecer la tabla permitiendo a los usuarios acceder a la canción en Spotify. Esto se logrará utilizando la API de Spotify para buscar el ID de la canción y construir el enlace.

*Backend (Flask):*

* Crear un nuevo endpoint /obtener-enlace-spotify que reciba el nombre de la canción y el autor como parámetros.
* Implementar la lógica dentro de este endpoint para:
    * Utilizar la API de Spotify para buscar la canción utilizando el nombre y el autor recibidos.
    * Extraer el ID de la canción de la respuesta de Spotify.
    * Construir el enlace a la canción en Spotify utilizando el ID (ej. https://open.spotify.com/track/{ID}).
    * Responder con un JSON que contenga el enlace de Spotify. Ejemplo:
        json
        {"enlace_spotify": "[https://open.spotify.com/track/](https://open.spotify.com/track/)..."}
        

*Frontend:*

* Al interactuar el usuario con una fila de la tabla (ej. al hacer clic), obtener el nombre de la canción y el autor de esa fila.
* Realizar una petición al endpoint /obtener-enlace-spotify del backend, enviando el nombre de la canción y el autor.
* Recibir la respuesta JSON con el enlace de Spotify.
* Actualizar la fila de la tabla con un enlace o botón que permita al usuario abrir la canción en Spotify.

*Entregables del Sprint 2:*

* Endpoint /obtener-enlace-spotify funcional en el backend Flask.
* Integración en el frontend para mostrar un enlace a Spotify para cada canción en la tabla.

### Sprint 3: Previsualización de Audio de Spotify

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/main/static/img/T50-prev-chromeless-home_ranking-sprint_3.png"></div>

*Objetivo:* Permitir a los usuarios escuchar una previsualización de la canción al interactuar con una fila de la tabla, utilizando nuevamente la API de Spotify.

*Backend (Flask):*

* Modificar el endpoint /obtener-enlace-spotify (o crear un nuevo endpoint como /obtener-info-spotify) para que también devuelva la URL de la previsualización del audio proporcionada por la API de Spotify (si está disponible).
* La respuesta JSON podría incluir:
    json
    {
      "enlace_spotify": "[https://open.spotify.com/track/](https://open.spotify.com/track/)...",
      "previsualizacion_url": "[https://p.scdn.co/mp3-preview/](https://p.scdn.co/mp3-preview/)..."
    }
    

*Frontend:*

* Al interactuar el usuario con una fila de la tabla:
    * Realizar la petición al endpoint del backend para obtener el enlace y la URL de previsualización.
    * Si se recibe una previsualizacion_url, crear dinámicamente un elemento <audio> en el frontend y establecer su atributo src a la URL de previsualización.
    * Mostrar controles de reproducción para este elemento de audio asociado a la fila de la tabla.
* Manejar el caso en que la previsualizacion_url no esté disponible para una canción.

*Entregables del Sprint 3:*

* Backend Flask actualizado para obtener y enviar la URL de previsualización de Spotify.
* Integración en el frontend para permitir la reproducción de una previsualización de audio al interactuar con las filas de la tabla.

## Consideraciones Adicionales

* *Manejo de Errores:* Implementar un manejo robusto de errores en cada sprint, tanto en el backend (fallos en las llamadas a las APIs externas) como en el frontend (fallos en las peticiones al backend).
* *Autenticación y Autorización:* Si las APIs de Meta o Spotify requieren autenticación, asegurarse de implementarla de forma segura en el backend.
* *Rendimiento:* Considerar el rendimiento de las llamadas a las APIs, especialmente si el ranking es muy extenso. Podrían ser necesarias estrategias de caching en el backend.
* *Interfaz de Usuario (UI) y Experiencia de Usuario (UX):* Prestar atención al diseño de la tabla y la forma en que los usuarios interactúan con las funcionalidades añadidas en cada sprint.

