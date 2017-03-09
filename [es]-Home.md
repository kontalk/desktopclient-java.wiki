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

### Somebody sent me a message, which client will receive it?
A: That depends on which client is online:
 - when both (Android/Desktop) are online, both receive it
 - otherwise the first client that connects will get it

We know this can be improved...

### I found a bug, what to do?
A: Please check the current [issues](https://github.com/kontalk/desktopclient-java/issues) and create a new issue if necessary. An attached log file is always helpful. You find it here:
  - Windows: {user dir}/Kontalk/debug.log
  - Linux: {user dir}/.kontalk/debug.log

**Note: the log file can contain private/personal information.** Remove these information or send it directly to me (bikaejkb@mailbox.tu-berlin.de, PGP supported).

### Where is all my data (configuration,messages,etc.) stored?
A: In one folder:
  - Windows: {user dir}/Kontalk
  - Linux: {user dir}/.kontalk

## Development

### How can I compile the code?
A: It's a simple Java/Gradle project (Java Development Kit 8 is needed).
First, update the git submodule:

    $ git submodule update --init

Now, compile and run with
    $ ./gradlew run
(Windows: ```gradlew.bat run```)

NOTE: after importing from an IDE you probably have to manually set the projects build platform to JDK 1.8.

<!-- removed: use the zip or Windows installer instead, see above

### How can I install Kontalk-desktopclient?
A: It's nearly the same like only compiling the code:

- clone repo or download zip
- compile and install with

    ```$ ./gradlew installDist```                   
(Windows: ```gradlew.bat installDist```)

- run KontalkDesktopApp.jar under \desktopclient-java\dist\
-->

### What software dependencies are needed?
A: They are all included in the repository!

* as GIT submodule:
  *  Kontalk-common-java classes (https://github.com/kontalk/client-common-java)

* as Maven dependencies:
  * Smack (https://igniterealtime.org/projects/smack/index.jsp)
  * WebLaF (http://weblookandfeel.com)
  * Bouncy Castle (provider and PGP) (https://www.bouncycastle.org/java.html)
  * Apache Commons (configuration, lang and logging) (http://commons.apache.org) 
  * SQLite JDBC (https://bitbucket.org/xerial/sqlite-jdbc)
  * and more...

### I want to help with translation, what to do?
A: Great! You can register on https://translate.kontalk.org to start right away.
