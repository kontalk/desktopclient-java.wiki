* [¿Como puedo usarlo?](#como-puedo-usarlo)
* [¿Puedo usar la versión de escritorio sin la aplicación para Android?](#puedo-usar-la-versi%C3%B3n-de-escritorio-sin-la-aplicaci%C3%B3n-para-android)
* [¿Qué pasa con la seguridad?](#qu%C3%A9-pasa-con-la-seguridad)
* [Alguien me envió un mensaje, ¿qué cliente lo recibirá?](#alguien-me-envi%C3%B3-un-mensaje-qu%C3%A9-cliente-lo-recibir%C3%A1)
* [He encontrado un error, ¿qué hago?](#he-encontrado-un-error-qu%C3%A9-hago)
* [¿Dónde están almacenados mis datos (configuración, mensajes, etc.)?](#d%C3%B3nde-est%C3%A1n-almacenados-mis-datos-configuraci%C3%B3n-mensajes-etc)

## ¿Como puedo usarlo?
Descarga el archivo zip, se descomprime en un directorio y se ejecuta el archivo *KontalkDesktopApp.jar* (Es necesatio tener la versión 8 de java instalada, se puede obtener de aquí) [aquí](https://java.com/download).    
**O en  Windows:** Descargar y ejecutar el archivo exe `KontalkInstaller` .

Ahora, [[Exporta tu clave desde la aplicación para Android|https://github.com/kontalk/androidclient/wiki/%5Bes%5D-Exportar-clave-personal-a-otro-dispositivo]], envíala a tu pc (ejem. con una memoria usb) y selecciónalo en el asistente de importación. ¡Hecho!

## ¿Puedo usar la versión de escritorio sin la aplicación para Android?
Actualmente no, Kontalk es principalmente un cliente de mensajería móvil. Sin embargo, la federación con otros servidores XMPP está prevista para el futuro, lo que significa que podrá chatear desde un cliente XMPP/Jabber estándar con el usuario de Kontalk.  
De todas formas, estamos trabajando para facilitar la transferencia de claves entre los clientes ...

## ¿Qué pasa con la seguridad?
Por defecto, todos los mensajes se envían cifrados y firmados (RSA 2048). Esto se puede establecer en base 'al receptor'.

Pero hay que tener en cuenta que la clave privada y los mensajes se guardan sin cifrar en su ordenador! Otras aplicaciones pueden leerlos, así que tenga en cuenta el malware.

Otro riesgo potencial es el servidor al que se está conectando, ya que el cliente recibe claves públicas de él. Hay que asegurarse de que se puede confiar en él.

## Alguien me envió un mensaje, ¿qué cliente lo recibirá?
Eso depende de qué cliente esté en línea:
 - Cuando ambos (Android / Desktop) están en línea, lo recibirán los dos
 - De lo contrario el primer cliente que se conecte lo recibirá

Sabemos que esto puede ser mejorado ...

## He encontrado un error, ¿qué hago?
Por favor comprueba los hilos [issues](https://github.com/kontalk/desktopclient-java/issues) y crear un nuevo "issue" si es necesario. Adjuntar un archivo de registro siempre es útil. Se encuentra aquí:
  - Windows: {directorio de usuario}/Kontalk/debug.log
  - Linux: {directorio de usuario}/.kontalk/debug.log

**Nota: El archivo de registro puede contener información privada/personal.** Borra esta información o envíela directamente a mí (bikaejkb@mailbox.tu-berlin.de, PGP).

## ¿Dónde están almacenados mis datos (configuración, mensajes, etc.)?
En el directorio:
  - Windows: {directorio de usuario}/Kontalk
  - Linux: {directorio de usuario}/.kontalk