#  **Sobre este manual**
## Introducción
Este manual describe como hacer la instalación del sistema.

## Alcance y público
Orientado al personal que realiza la instalación de sistemas y deployment. 
Abarca los pasos de instalación, condiciones previas y herramientas necesarias.

## Historia de cambios
Rev.|	Fecha	     |   Autor	              |  Descripción   
----|   ------------ |   ------------         |  ------------ 
1.0 |	18/12/2016   |	Ely Condori Guevara   |	Manual de instalación


# Overview del Sistema
## Introducción

Ionic es un Framework Open-source y gratuito para desarrollar aplicaciones móviles híbridas multiplataforma que utiliza HTML5, CSS (generado por SASS), JS (AngularJS) y Cordova como base, lo que asegura aplicaciones rápidas y escalables

## Prerequisitos

Antes de comenzar la aplicación Ionic debes instalar y configurar algunos programas necesarios para compilar la app:

*      *NodeJs*, Necesitas descargar nodeJS desde el  [sitio oficial]
 (https://nodejs.org/en/) 
*      *Git*, Descargalo en [https://git-scm.com/downloads](https://git-scm.com/downloads)
* Desde la consola de comando en windows (cmd) instalaremos : 
**bower** `npm install bower -g `
* Luego que termine de instalar bower instalaremos **gulp** `npm install gulp -g`

## Instalación del Framework ionic	

   Una vez que tengas esto instalado procedes con la instalación desde una consola de comandos de Windows(cmd) empleando el siguiente comando npm:

* npm install cordova ionic -g

## Instalación de la aplicación

* Descargar la aplicación móvil del repositorio gith hub  FALTA ENLACCEEEE y copiar en una unidad de su equipo
* Abrir la consola de comandos de Windows como administrador
* Siguiente a esto iremos al directorio donde esta copiada nuestra aplicación móvil y listamos el contenido
* Ejecutar el siguiente comando **ionic serve**
* Le muestra las siguientes opciones  

![](https://raw.githubusercontent.com/elycita/farmacia/master/ionicserve.JPG)

 Usted debe elegir la que dice localhost, en nuestro caso la opción **4**  enter
* Si tiene activado su Firewall de Windows, desplegará una ventana sobre alerta de seguridad
  le damos permitir acceso. 
* Luego en el navegador le mostrará la siguiente imagen:
 
![](https://raw.githubusercontent.com/elycita/farmacia/master/mesas.JPG)

* Para cambiar la presentación de la app *Click derecho inspeccionar* sobre la pantalla
 
![](https://raw.githubusercontent.com/elycita/farmacia/master/actualizar.JPG)

* En caso de que no se muestre las imágenes de la aplicación es porque anteriormente al instalar el servidor JBoss cambiamos el puerto diferente al *8080* 
* Si nuestro Servidor JBoss no esta usando el puerto *http://127.0.0.1:8080* con el editor de textos de su preferencia abrimos la aplicación móvil para cambiar el puerto. 
* Desplegará la siguiente estructura: 

![](https://raw.githubusercontent.com/elycita/farmacia/master/app.JPG)

Abrimos el archivo *app.js* que se encuentra en la carpeta *heladeriabambi/www/js* y procedemos a cambiar el puerto....

![](https://raw.githubusercontent.com/elycita/farmacia/master/puerto.JPG)

Buscamos la direcciones url como muestra en la imagen y reemplazamos por el puerto que vamos a utilizar 

* Actualizamos el Navegador...  



## Configurar plataforma

  para android...








