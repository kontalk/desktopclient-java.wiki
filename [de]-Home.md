### **Willkommen bei dem Kontalk Desktop Wiki!**

Für Fragen zum Netzwerk und zur Android App schauen Sie bitte ([[hier...|https://github.com/kontalk/androidclient/wiki/[de] Home]])

# FAQ

### Wie kann ich es benutzen?
A: Laden Sie die zip-Datei herunter, entpacken Sie sie in einen Ordner Ihrer Wahl und starten Sie die *KontalkDesktopApp.jar* (Es wird Java 8 benötigt, Sie erhalten es [hier](https://java.com/download)).    
**ODER für Windows:** Herunterladen und `KontalkInstaller` exe Datei ausführen .

Now, export your key from the Android App, transfer it to your computer (e.g. with a USB-Connection) and select it in the import wizard. Done!
Nun noch den Schlüssel aus der Android App exportieren und zum Computer übertragen (z.B. mit einer USB-Verbindung) und dann mit Hilfe des Import Wizards importieren. Erledigt!

### Kann ich die Desktopversion ohne die Androidapp benutzen?
A: Momentan nicht, Kontalk ist vor allem ein Mobilmessenger. Aber eine Verbindung zu anderen XMPP Servern ist für die Zukunft geplant, was bedeutet es wird möglich sein über andere XMPP/Jabber Clients mit Konalknutzern zu chatten.
Wie auch immer, wir arbeiten daran den Schlüsseltranfer zu vereinfachen...

### Wie steht es mit der Sicherheit?
A: In der Standardeinstellung werde alle Nachrichten verschlüsselt und signiert (RSA 2048). Das kann auf 'pro Empfänger' Basis eingestellt werden.

Aber beachten Sie, das der private Schlüssel unverschlüsselt auf dem Computer gespeichert wird! Andere Anwendungen könnten ihn auslesen, also achten Sie auf Malware.

Ein anders potentielles Risiko ist der Server mit dem Sie verbunden sind und der Client die öffentlichen Schlüssel empfängt. Seien Sie sicher das sie ihm vertrauen können.

### Jemand sendet mir eine Nachricht, welcher Client wird sie empfangen?
A: Das hängt davon ab, welcher Client online ist:
 - wenn beide (Android/Desktop) online sind, beide empfangen sie
 - anderenfalls wird die Nachricht von dem Client empfange welcher zuerst online geht

Wir wissen, dass dieses Verhalten verbessert werden kann...

### Ich habe einen Fehler gefunden, was soll ich tun?
A: Bitte prüfen Sie die aktuellen [issues](https://github.com/kontalk/desktopclient-java/issues) und wenn nötig, erstellen Sie ein neues. Eine angefügte Logdatei ist immer hilfreich. Sie finden es hier:
  - Windows: {user dir}/Kontalk/debug.log
  - Linux: {user dir}/.kontalk/debug.log

**Bitte beachten: Die Logdatei kann private/persönliche informationen enthaltenn.** Entfernen Sie diese Informationen oder senden es direkt an mich  (bikaejkb@mailbox.tu-berlin.de, PGP wird unterstützt)

### Wo werden all meine Daten (Einstellungen, Nachrichten, etc.) gespeichert?
A: In einem Ordner:
  - Windows: {user dir}/Kontalk
  - Linux: {user dir}/.kontalk

### Wie kann ich den Code compilieren?
A: Es ist ein einfaches Java/Gradle Project. Zuerst, updaten sie das git submodule:

    $ git submodule update --init

Nun compilieren und starte mit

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