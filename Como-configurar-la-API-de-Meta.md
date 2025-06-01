Para llamar a una API, primero es necesario desarrollar una aplicación, la cual permite a Meta identificar y autenticar las solicitudes a su API.

# Requisitos para usar la API de Meta

1. [Registrarse como Desarrollador Meta](#1-registrarse-como-desarrollador-meta)
1. [Crear una aplicación de Meta](#2-crear-una-aplicaci%C3%B3n)
1. [Usar la herramienta No-Code `GRAPH API Explorer tool`](#3-usar-la-herramienta-no-code-graph-api-explorer-tool)
1. [Seguir leyendo la documentación](#4-seguir-leyendo-la-documentaci%C3%B3n)

Para más detalles, mirar alguno de los siguientes videos:

- [Playlist oficial de Meta](https://www.youtube.com/watch?v=4Q207Z-HkUo&list=PLb0IAmt7-GS07E5rzkP-q4CzRkoDfwuTp)
- [Introducción rapida ⏱️2'](https://www.youtube.com/watch?feature=shared&v=fJRKLxvCJC8)
- [Introducción con ejemplo de uso ⏱️15'](https://www.youtube.com/watch?v=_3orq6CEGaA&list=PLJY_V4DjUsO5cF33zw-an8cShYe6VJTbV&index=1)
- [Guia completa para no desarrolladores ⏱️30'](https://www.youtube.com/watch?v=IFM3Otvb7So&t=830s)
- [Tutorial para usar la API en Marketing ⏱️60'](https://www.youtube.com/watch?v=to4uTxSNo6Q&t=1065s)

<br>

## 1. Registrarse como Desarrollador Meta

1. **Empezar el proceso de registro** <br>
Cuando tengas la sesión iniciada en tu cuenta de Facebook, accede a https://developers.facebook.com/async/registration.

2. **Aceptar nuestras condiciones y políticas** <br>
Haz clic en Siguiente para aceptar las [Condiciones de la plataforma](https://developers.facebook.com/terms) y las [Políticas para desarrolladores](https://developers.facebook.com/devpolicy).

3. **Verificar la cuenta** <br>
Te enviaremos un código de confirmación al número de teléfono y la dirección de correo electrónico que proporciones para confirmar que tienes acceso a ellos. Solo usaremos estos datos para enviarte notificaciones importantes para desarrolladores sobre cambios que puedan afectar a tu aplicación.

4. **Seleccionar la ocupación** <br>
Selecciona la ocupación que mejor describa a qué te dedicas.

<br>

## 2. [Crear una aplicación](https://developers.facebook.com/docs/development/create-an-app)

### Antes de empezar

#### Requisitos:

Los siguientes requisitos son solo necesarios en el caso de que querramos lanzar publicamente la aplicación.
Si la vamos a usar de manera privada o como test, esto no es necesario completar (son elementos que luego se utilizaran para generar el menu para aceptar los permisos que necesita la app):

- Una imagen de icono única para tu app (512 x 512 px o 1024 x 1024 px).
- Una URL de la [Política de privacidad](https://en.wikipedia.org/wiki/Privacy_policy) de tu app.
- Una URL de las instrucciones o una devolución de llamada que permita al usuario eliminar sus datos de tu app.

#### Limitaciones

Se te permite tener un rol de desarrollador o administrador en un máximo de 15 apps que no estén vinculadas a una cuenta de empresa de Meta Verified.

### 1. Crear una app

#### Iniciar sesión como desarrollador

En la pagina inicial, hacer click en el botón 'Crear app'.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-1.png"></div>

<br>

En el momento que se creo esta guia, aparece una ventana modal que explica una nueva forma de crear una app.
Por el momento la ignoramos.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-2.png"></div>

<br>

#### Completamos los datos de nuestra app

En principio se nos pide el titulo de la app y una dirección de correo para que se puedan poner en contacto.

<br>
<----- **Corregir imagen; quitar el 'IG' del titulo** ----->
<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-4.png"></div>

<br>

Completamos los datos de nuestra app. Esto se puede cambiar más adelante.
Lo que si, mucho cuidado de no utilizar marcas registradas. 

### 2. Elegir el Caso de uso

Durante el proceso de creación de la app, deberás seleccionar al menos un caso de uso. El caso de uso es la primera forma en que tu app interactuará con Meta y determina qué API, funciones, permisos y productos estarán disponibles en tu app. Si necesitas un caso de uso que no se incluye en la lista, selecciona el tipo de app y agrega los permisos, funciones y productos necesarios.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-7.png"></div>

<br>

En nuestro caso utilizaremos el caso [Apps de servidor a servidor](https://developers.facebook.com/docs/development/create-an-app/server-to-server-apps)
Server-to-Server apps are apps that do not have a user interface. These apps are generally pulling backend data, such as products for a catalog.

If your app has no user interface because it exchanges data directly with our APIs, refer to this guide when configuring your app's [basic settings](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/basic-settings), and when completing [App Review](https://developers.facebook.com/docs/app-review).

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-8.png"></div>

<br>

..pero no lo encontré. Tal vez la documentación no esta actualizada.

#### Elegir el caso de uso 'Otro'

Asi que vamos a ir al final de la lista y elegiremos la opción `Otro`. Más adelante resolveremos la configuración.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-9.png"></div>

<br>

### 3. [Elegir tipo de aplicación](https://developers.facebook.com/docs/development/create-an-app/app-dashboard/app-types)

Llegaremos a la siguiente sección. Como podemos ver en la siguiente imagen, nos dan 2 opciones:
- Negocio (Business)
- Consumidor (Client)

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-10.png"></div>

<br>

Dependiendo del tipo de aplicación, los niveles de acceso y prestaciones que se van a ofrecer. 
Una vez elegido un tipo, no se puede cambiar, por lo que sera necesario crear otra app con el tipo correcto.

#### Elegir la opción Negocio
En la documentación no aclaran las diferencias, asi que me toca experimentar.
La tipologia `Negocio` pareciera tener más sentido en nuestro contexto.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-11.png"></div>

<br>

En la siguiente pantalla `Detalles`, podremos revisar y cambiar los datos ingresados hasta ahora e incluso asociar la app con un portfolio comercial.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-12.png"></div>

<br>

Finalmente nos pedira nuestra contraseña de usuario, para validar que seamos nosotros.

<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-14.png"></div>

<br>

### Agregar productos

#### Seleccionar productos

Agregar info sobre que es un producto

En este proyecto nos interesa la [~API de Instagram~](https://developers.facebook.com/products/instagram/apis/) [API de Live Video](https://developers.facebook.com/docs/video-api/getting-started). 

~Nos dirigimos al producto y seleccionamos el boton `Configurar`~... 
No queda claro en que producto se encuentra. Pero leyendo la documentación, pareciera que voy a necesitar tener vinculado una [pagina de facebook](https://developers.facebook.com/docs/graph-api/reference/page?locale=es_ES) (una fanpage', ¿sera acaso lo que aparece al principio como portfolio?)


Entonces hay que crear una [fanpage](https://web.facebook.com/profile.php?id=61576765028856) y luego en Meta Business Suite hay que crear un portfolio comercial; crear un "negocio" con el mismo nombre que la pagina y luego reclamar la propiedad de la fanpage (es necesario confirmar la propiedad con el correo).

Luego la APP de META habria que crearla vinculandola desde el inicio con ese portfolio comercial:
<br>

<div align="center"><img width="720px" src="https://github.com/TadeoRiganti/Top-50-canciones-Instagram-en-Argentina/blob/818921800261029b3762ff5e0e3d31be1eb5a4b5/static/img/t50-wiki-crear_app-15.png"></div>

<br>


## 3. Usar la herramienta No-Code `GRAPH API Explorer tool`

<br>

## 4. Seguir leyendo la documentación

<br>


