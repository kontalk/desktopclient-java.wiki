### **Bienvenido a la wiki de Kontalk Desktop!**

> Esta página tambien está traducida al: [[German|[de] Home]] [[Spanish|[es] Home]]

Para obtener información general y preguntas específicas sobre la apariencia de la aplicación para Android [aquí...](https://github.com/kontalk/androidclient/wiki)

# FAQ

### ¿Como puedo usarlo?
A: Descarga el archivo zip, se descomprime en un directorio y se ejecuta el archivo *KontalkDesktopApp.jar* (Es necesatio tener la versión 8 de java instalada, se puede obtener de aquí) [aquí](https://java.com/download).    
**O en  Windows:** Descargar y ejecutar el archivo exe `KontalkInstaller` .

Ahora, [[Exporta tu clave desde la aplicación para Android|https://github.com/kontalk/androidclient/wiki/%5Bes%5D-Exportar-clave-personal-a-otro-dispositivo]], envíala a tu pc (ejem. con una memoria usb) y selecciónalo en el asistente de importación. ¡Hecho!

### ¿Puedo usar la versión de escritorio sin la aplicación para Android?
A: Actualmente no, Kontalk es principalmente un cliente de mensajería móvil. Sin embargo, la federación con otros servidores XMPP está prevista para el futuro, lo que significa que podrá chatear desde un cliente XMPP/Jabber estándar con el usuario de Kontalk.  
De todas formas, estamos trabajando para facilitar la transferencia de claves entre los clientes ...

### ¿Qué pasa con la seguridad?
A: Por defecto, todos los mensajes se envían cifrados y firmados (RSA 2048). Esto se puede establecer en base 'al receptor'.

Pero hay que tener en cuenta que la clave privada y los mensajes se guardan sin cifrar en su ordenador! Otras aplicaciones pueden leerlos, así que tenga en cuenta el malware.

Otro riesgo potencial es el servidor al que se está conectando, ya que el cliente recibe claves públicas de él. Hay que asegurarse de que se puede confiar en él.

### Alguien me envió un mensaje, ¿qué cliente lo recibirá?
A: Eso depende de qué cliente esté en línea:
 - Cuando ambos (Android / Desktop) están en línea, lo recibirán los dos
 - De lo contrario el primer cliente que se conecte lo recibirá

Sabemos que esto puede ser mejorado ...

### He encontrado un error, ¿qué hago?
A: Por favor comprueba los hilos [issues](https://github.com/kontalk/desktopclient-java/issues) y crear un nuevo "issue" si es necesario. Adjuntar un archivo de registro siempre es útil. Se encuentra aquí:
  - Windows: {directorio de usuario}/Kontalk/debug.log
  - Linux: {directorio de usuario}/.kontalk/debug.log

**Nota: El archivo de registro puede contener información privada/personal.** Borra esta información o envíela directamente a mí (bikaejkb@mailbox.tu-berlin.de, PGP).

### ¿Dónde están almacenados mis datos (configuración, mensajes, etc.)?
A: En el directorio:
  - Windows: {directorio de usuario}/Kontalk
  - Linux: {directorio de usuario}/.kontalk

## Desarrollo

### ¿Cómo puedo compilar el código?
A: Es un simple proyecto basado en Java/Gradle (se necesita "Java Development Kit 8").
Primero, actualizar el submódulo git:

    $ git submodule update --init

Ahora, compilar y ejecutar con
    $ ./gradlew run
(Windows: ```gradlew.bat run```)

NOTA: Después de importar desde un IDE, probablemente se tenga que configurar manualmente la plataforma de construcción de proyectos en JDK 1.8.

<!-- removed: use the zip or Windows installer instead, see above

### ¿Cómo puedo instalar Kontalk-desktopclient?
A: Es muy parecido a compilar el código:

- Clonar repo o descargar zip
- Compilar e instalar con

    ```$ ./gradlew installDist```                   
(Windows: ```gradlew.bat installDist```)

- ejecutar KontalkDesktopApp.jar dentro de \desktopclient-java\dist\
-->

### ¿Qué dependencias de software se necesitan?
A: ¡Todas ellas están incluidas en el repositorio!

* Como submódulo GIT:
  *  Kontalk-common-java classes (https://github.com/kontalk/client-common-java)

* Como dependencias de Maven:
  * Smack (https://igniterealtime.org/projects/smack/index.jsp)
  * WebLaF (http://weblookandfeel.com)
  * Bouncy Castle (provider and PGP) (https://www.bouncycastle.org/java.html)
  * Apache Commons (configuration, lang and logging) (http://commons.apache.org) 
  * SQLite JDBC (https://bitbucket.org/xerial/sqlite-jdbc)
  * y mas...

### Quiero ayudar con la traducción, ¿qué hago?
A: ¡Estupendo! Hay que registrarse en https://translate.kontalk.org para empezar de inmediato.
