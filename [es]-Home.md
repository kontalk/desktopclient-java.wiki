### **Bienvenido a la wiki de Kontalk Desktop!**

> Esta página tambien está traducida al: [[German|[de] Home]] [[Spanish|[es] Home]]

Para obtener información general y preguntas específicas sobre la apariencia de la aplicación para Android [aquí...](https://github.com/kontalk/androidclient/wiki)

# FAQ

### ¿Como puedo usarlo?
A: Descarga el archivo zip, se descomprime en un directorio y se ejecuta el archivo *KontalkDesktopApp.jar* (Es necesatio tener la versión 8 de java instalada, se puede obtener de aquí) [aquí](https://java.com/download)).    
**O en  Windows:** Descargar y ejecutar el archivo exe `KontalkInstaller` .

Ahora, [[Exporta tu clave desde la aplicación para Android|https://github.com/kontalk/androidclient/wiki/%5Bes%5D-Exportar-clave-personal-a-otro-dispositivo]], envíala a tu pc (ejem. con un usb USB-Connection) y selecciónelo en el asistente de importación. ¡Hecho!

### Can I use the Desktop version without the Android App
A: Currently not, Kontalk is primarily a mobile messenger. But linking-up with other XMPP-servers is planned for the future, which means you will be able to chat from a standard XMPP/Jabber client with Kontalk user.  
However, we're working on making the key-transfer between the clients easier...

### What about security?
A: By default all messages are send encrypted and signed (RSA 2048). This can be set on 'per receiver' basis.

But note that private key and messages are saved unencrypted on your computer! Other applications can read them, so be aware of malware.

Another potential risk is the server you are connecting to, as the client receives public keys from it. Make sure it can be trusted.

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
