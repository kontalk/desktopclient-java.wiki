### **Willkommen beim Kontalk Desktop Wiki!**

Für Fragen zum Kontalk-Netzwerk und zur Android App schauen Sie bitte [[hier...|https://github.com/kontalk/androidclient/wiki/[de] Home]]

## Entwicklung

### Wie kann ich den Code kompilieren?
A: Es ist ein einfaches Java/Gradle Project. (Java Development Kit 8 is wird benötigt).
Zuerst, updaten Sie das git submodule:

    $ git submodule update --init

Nun kompilieren und starten mit

    $ ./gradlew run
(Windows: ```gradlew.bat run```)


<!-- removed: use the zip or Windows installer instead, see above

### How can I install Kontalk-desktopclient?
A: It's nearly the same like only compiling the code:

- clone repo or download zip
- compile and install with

    ```$ ./gradlew installDist```                   
(Windows: ```gradlew.bat installDist```)

- run KontalkDesktopApp.jar under \desktopclient-java\dist\
-->

### Welche Softwareabhängigkeiten werden benötigt?
A: Sie sind alle im Repository enthalten!

* als GIT submodule:
  *  Kontalk-common-java classes (https://github.com/kontalk/client-common-java)

* als Maven Abhängikkeiten:
  * Smack (https://igniterealtime.org/projects/smack/index.jsp)
  * WebLaF (http://weblookandfeel.com)
  * Bouncy Castle (provider and PGP) (https://www.bouncycastle.org/java.html)
  * Apache Commons (configuration, lang and logging) (http://commons.apache.org) 
  * SQLite JDBC (https://bitbucket.org/xerial/sqlite-jdbc)
  * und mehr...

### Ich würde gerne bei der Übersetzung helfen, was kann ich tun?
A: Großartig! Sie können sich auf [weblate](https://translate.kontalk.org/projects/kontalk-desktopclient/app/) anmelden um sofort damit zu beginnen.
Wenn Sie sich auf dieser Seite nicht registrieren wollen, können Sie dort auch ohne Account Vorschläge machen. Diese werden dann zeitnah von registrierten Nutzern geprüft und vielleicht sehen Sie ihre Übersetzung schon in der nächsten Kontalkversion. :-)
