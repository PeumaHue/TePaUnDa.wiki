# Pasos a seguir para instalar y configurar el eclipse para php

## Instalar WAMP Stack

1. Descargar WAMP Stack desde https://bitnami.com/stack/wamp .
2. Instalar sólo el framework CodeIgniter.
3. Setear como contraseña del root de mysql: 123456.
4. Elegir como puerto del apache el 8080.

## Instalar xdebug

1. Descargar la dll **php_xdebug-2.4.0-5.6-vc11.dll** de https://xdebug.org/files/php_xdebug-2.4.0-5.6-vc11.dll .
2. Copiar la dll descargada a C:\Bitnami\wampstack-5.6.19-0\php\ext .
3. Editar el archivo C:\Bitnami\wampstack-5.6.19-0\php\php.ini , buscando la entrada [XDebug] y descomentando las siguientes lineas para que queden así:

`zend_extension="C:\Bitnami\wampstack-5.6.19-0\php\ext\php_xdebug-2.4.0-5.6-vc11.dll"`
 
`xdebug.remote_enable=true`

`xdebug.remote_host=127.0.0.1`

`xdebug.remote_port=9000`

`xdebug.remote_handler=dbgp`

4.Reiniciar el apache

## Instalar la Java Virtual Machine

1. Descargar la JVM de http://www.java.com/es/download/windows_xpi.jsp y seguir el proceso de instalación.
2. El instalador puede advertir si queremos desinstalar las versiones viejas existentes, aceptar y continuar.

## Instalar Eclipse PHP PDT

1. Descargar el Eclipse para PHP Development Tools (PDT) de https://eclipse.org/pdt/ .
2. Descomprimir en el directorio deseado, usualmente C:\eclipse .


