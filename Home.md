### **Welcome to the Kontalk Desktop wiki!**

> This page is also translated into: [[German|[de] Home]], [[Spanish|[es] Home]]

For general and questions specific to the Android App look [here...](https://github.com/kontalk/androidclient/wiki)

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
A: Great! You can register on [weblate](https://translate.kontalk.org/projects/kontalk-desktopclient/app/) to start right away.
If you don't like to register you can make suggestions without having a account there.
This suggestions will checked soon by registered users and maybe you will see your translation in the next Kontalk Version :-)