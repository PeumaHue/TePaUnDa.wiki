# Pasos a seguir para instalar y configurar el eclipse para php

#### IMPORTANTE: No descargar ninguna aplicación desde internet ya que pueden diferir las versiones, descargar todo de la carpeta compartida \\\10.86.39.161\PeumaHue, salvo que se indique otra cosa.

## Instalar WAMP Stack

1. Descargar WAMP Stack (Versión 5.6.19-0) de Soft\WAMP Stack.
2. Instalar sólo el framework CodeIgniter.
3. Setear como contraseña del root de mysql: 123456.
4. Elegir como puerto del apache el 8080.

## Instalar xdebug

1. Descargar la dll **php_xdebug-2.4.0-5.6-vc11.dll** de Soft\XDebug.
2. Copiar la dll descargada a C:\Bitnami\wampstack-5.6.19-0\php\ext .
3. Editar el archivo C:\Bitnami\wampstack-5.6.19-0\php\php.ini , buscando la entrada **[XDebug]** y descomentando las siguientes lineas para que queden así:

`zend_extension="C:\Bitnami\wampstack-5.6.19-0\php\ext\php_xdebug-2.4.0-5.6-vc11.dll"`
 
`xdebug.remote_enable=true`

`xdebug.remote_host=127.0.0.1`

`xdebug.remote_port=9000`

`xdebug.remote_handler=dbgp`

4.Reiniciar el apache

## Instalar la Java Virtual Machine

1. Descargar la JVM (Versión 8) de Soft\Java Virtual Machine y seguir el proceso de instalación.
2. El instalador puede advertir si queremos desinstalar las versiones viejas existentes, aceptar y continuar.

## Instalar Eclipse PHP PDT

1. Descargar el Eclipse para PHP Development Tools (PDT) (Versión Mars.2 Release (4.5.2)) de Soft\Eclipse PHP.
2. Descomprimir en el directorio deseado, usualmente C:\eclipse .
3. Setear el default workspace en C:\Bitnami\wampstack-5.6.19-0\apache2\htdocs y tildar la opción para que no vuelva a preguntar.

## Configurar Eclipse para debuggear con xdebug

1. Abrir eclipse, ingresar a Window -> Preferences -> PHP -> Servers, seleccionar el Default PHP Web Server y editarlo.
2. En la primer solapa (Server), cambiar la Base URL por http://localhost:8080 .
3. En la segunda solapa (Debugger), seleccionar la opción XDebug en el combo Debugger y verificar que el puerto sea 9000 y que no este tiladada la opción Use Proxy, guardar todos los cambios.
4. Ingresar a Window -> Preferences -> General -> Web Browser, y seleccionar la opción Use external web browser y tildar Internet Explorer, guardar todos los cambios.

