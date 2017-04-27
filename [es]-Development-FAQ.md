* [¿Cómo puedo compilar el código?](#c%C3%B3mo-puedo-compilar-el-c%C3%B3digo)
* [¿Qué dependencias de software se necesitan?](#qu%C3%A9-dependencias-de-software-se-necesitan)
* [Quiero ayudar con la traducción, ¿qué hago?](#quiero-ayudar-con-la-traducci%C3%B3n-qu%C3%A9-hago)

## ¿Cómo puedo compilar el código?
A: Es un simple proyecto basado en Java/Gradle (se necesita "Java Development Kit 8").
Primero, actualizar el submódulo git:

    $ git submodule update --init

Ahora, compilar y ejecutar con
    $ ./gradlew run
(Windows: ```gradlew.bat run```)

NOTA: Después de importar desde un IDE, probablemente se tenga que configurar manualmente la plataforma de construcción de proyectos en JDK 1.8.

<!-- removed: use the zip or Windows installer instead, see above

## ¿Cómo puedo instalar Kontalk-desktopclient?
A: Es muy parecido a compilar el código:

- Clonar repo o descargar zip
- Compilar e instalar con

    ```$ ./gradlew installDist```                   
(Windows: ```gradlew.bat installDist```)

- ejecutar KontalkDesktopApp.jar dentro de \desktopclient-java\dist\
-->

## ¿Qué dependencias de software se necesitan?
A: ¡Todas ellas están incluidas en el repositorio!

* Como submódulo GIT:
  *  Kontalk-common-java classes (https://github.com/kontalk/client-common-java)

* Como dependencias de Maven:
  * Smack (https://igniterealtime.org/projects/smack/index.jsp)
  * WebLaF (http://weblookandfeel.com)
  * Bouncy Castle (Proveedor y PGP) (https://www.bouncycastle.org/java.html)
  * Apache Commons (Configuración, lenguaje y registro) (http://commons.apache.org) 
  * SQLite JDBC (https://bitbucket.org/xerial/sqlite-jdbc)
  * y mas...

## Quiero ayudar con la traducción, ¿qué hago?
A: ¡Estupendo! Hay que registrarse en ht [weblate](https://translate.kontalk.org/projects/kontalk-desktopclient/app/) y empezar de inmediato.