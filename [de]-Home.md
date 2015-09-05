### **Willkommen beim Kontalk Desktop Wiki!**

Für Fragen zum Kontalk-Netzwerk und zur Android App schauen Sie bitte [[hier...|https://github.com/kontalk/androidclient/wiki/[de] Home]]

# FAQ

### Wie kann ich den Desktop-Client benutzen?
A: Laden Sie die zip-Datei herunter, entpacken Sie sie in einen Ordner Ihrer Wahl und starten Sie die *KontalkDesktopApp.jar* (Es wird Java 8 benötigt, Sie erhalten es [hier](https://java.com/download)).    
**ODER für Windows:** Herunterladen und `KontalkInstaller` exe-Datei ausführen.

Nun noch [[den Schlüssel aus der Android App exportieren|https://github.com/kontalk/androidclient/wiki/[de]-Persönlichen-Schlüssel-zu-einem-anderen-Gerät-exportieren]], zum Computer übertragen (z.B. mit einer USB-Verbindung) und mit Hilfe des Import Wizards importieren. Fertig!

### Kann ich die Desktop-Version ohne die Android App benutzen?
A: Momentan nicht, Kontalk ist vor allem ein Mobil-Messenger. Aber eine Verbindung zu anderen XMPP Servern ist für die Zukunft geplant. Das bedeutet, es wird möglich sein über andere XMPP/Jabber Clients mit Kontalk-Nutzern zu chatten.

Außerdem arbeiten wir daran den Schlüsseltransfer zu vereinfachen...

### Wie steht es mit der Sicherheit?
A: In der Standardeinstellung werden alle Nachrichten verschlüsselt und signiert (RSA 2048). Das kann für jeden Empfänger einzeln eingestellt werden.

Aber beachten Sie, das der private Schlüssel unverschlüsselt auf dem Computer gespeichert wird! Andere Anwendungen könnten ihn auslesen, also achten Sie auf Malware.

Ein anders potentielles Risiko ist der Server mit dem Sie sich verbinden, da der Client die öffentlichen Schlüssel von diesem empfängt. Stellen Sie sicher, das dieser vertrauenswürdig ist.

### Jemand sendet mir eine Nachricht, welcher Client wird sie empfangen?
A: Das hängt davon ab, welcher Client online ist:
 - wenn beide (Android/Desktop) online sind, wird sie von beiden empfangen
 - andernfalls wird die Nachricht von dem Client empfangen welcher zuerst online geht

Wir wissen, dass dies verbessert werden kann...

### Ich habe einen Fehler gefunden, was soll ich tun?
A: Bitte prüfen Sie die aktuellen [issues](https://github.com/kontalk/desktopclient-java/issues) und wenn nötig, erstellen Sie ein neues. Eine angefügte Log-Datei ist immer hilfreich. Sie finden sie hier:
  - Windows: {Benutzerordner}/Kontalk/debug.log
  - Linux: {Benutzerordner}/.kontalk/debug.log

**Bitte beachten: Die Log-Datei kann private/persönliche Informationen enthalten.** Entfernen Sie diese Informationen oder senden sie direkt an mich (bikaejkb@mailbox.tu-berlin.de, PGP wird unterstützt).

### Wo werden all meine Daten (Einstellungen, Nachrichten, etc.) gespeichert?
A: In dem Ordner:
  - Windows: {Benutzerordner}/Kontalk
  - Linux: {Benutzerordner}/.kontalk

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
A: Großartig! Sie können sich auf https://translate.kontalk.org anmelden um sofort damit zu beginnen.
