* [Wie kann ich den Desktop-Client benutzen?](#wie-kann-ich-den-desktop-client-benutzen)
* [Kann ich die Desktop-Version ohne die Android App benutzen?](#kann-ich-die-desktop-version-ohne-die-android-app-benutzen)
* [Kann ich mit normalen XMPP/Jabber Kontakten chatten?](#kann-ich-mit-normalen-xmppjabber-kontakten-chatten)
* [Wie steht es mit der Sicherheit?](#wie-steht-es-mit-der-sicherheit)
* [Jemand sendet mir eine Nachricht, welcher Client wird sie empfangen?](#jemand-sendet-mir-eine-nachricht-welcher-client-wird-sie-empfangen)
* [Ich habe einen Fehler gefunden, was soll ich tun?](#ich-habe-einen-fehler-gefunden-was-soll-ich-tun)
* [Wo werden all meine Daten (Einstellungen, Nachrichten, etc.) gespeichert?](#wo-werden-all-meine-daten-einstellungen-nachrichten-etc-gespeichert)

## Wie kann ich den Desktop-Client benutzen?
Laden Sie die zip-Datei herunter, entpacken Sie sie in einen Ordner Ihrer Wahl und starten Sie die *KontalkDesktopApp.jar* (Es wird Java 8 benötigt, Sie erhalten es [hier](https://java.com/download)).    
**ODER für Windows:** Herunterladen und `KontalkInstaller` exe-Datei ausführen.

Nun noch [[den Schlüssel aus der Android App exportieren|https://github.com/kontalk/androidclient/wiki/[de]-Persönlichen-Schlüssel-zu-einem-anderen-Gerät-exportieren]], zum Computer übertragen (z.B. mit einer USB-Verbindung) und mit Hilfe des Import Wizards importieren. Fertig!

## Kann ich die Desktop-Version ohne die Android App benutzen?
Momentan nicht, Kontalk ist vor allem ein Mobil-Messenger. Aber eine Verbindung zu anderen XMPP Servern ist für die Zukunft geplant. Das bedeutet, es wird möglich sein über andere XMPP/Jabber Clients mit Kontalk-Nutzern zu chatten.

Außerdem arbeiten wir daran den Schlüsseltransfer zu vereinfachen...

## Kann ich mit normalen XMPP/Jabber Kontakten chatten?
Ja. Sie können jeden XMPP Kontakt im Desktopclient hinzufügen indem Sie einfach einen neuen Kontakt anlegen und die JID im entsprechenden Feld angeben. Danach können Sie sofort mit dem Chat beginnen. Nach der Synchronisation der Kontaktliste wird dieser Kontakt auch in der Androidapp verfügbar sein.

## Wie steht es mit der Sicherheit?
In der Standardeinstellung werden alle Nachrichten verschlüsselt und signiert (RSA 2048). Das kann für jeden Empfänger einzeln eingestellt werden.

Aber beachten Sie, das der private Schlüssel unverschlüsselt auf dem Computer gespeichert wird! Andere Anwendungen könnten ihn auslesen, also achten Sie auf Malware.

Ein anders potentielles Risiko ist der Server mit dem Sie sich verbinden, da der Client die öffentlichen Schlüssel von diesem empfängt. Stellen Sie sicher, das dieser vertrauenswürdig ist.

## Jemand sendet mir eine Nachricht, welcher Client wird sie empfangen?
Das hängt davon ab, welcher Client online ist:
 - wenn beide (Android/Desktop) online sind, wird sie von beiden empfangen
 - andernfalls wird die Nachricht von dem Client empfangen welcher zuerst online geht

Wir wissen, dass dies verbessert werden kann...

## Ich habe einen Fehler gefunden, was soll ich tun?
Bitte prüfen Sie die aktuellen [issues](https://github.com/kontalk/desktopclient-java/issues) und wenn nötig, erstellen Sie ein neues. Eine angefügte Log-Datei ist immer hilfreich. Sie finden sie hier:
  - Windows: {Benutzerordner}/Kontalk/debug.log
  - Linux: {Benutzerordner}/.kontalk/debug.log

**Bitte beachten: Die Log-Datei kann private/persönliche Informationen enthalten.** Entfernen Sie diese Informationen oder senden sie direkt an mich (bikaejkb@mailbox.tu-berlin.de, PGP wird unterstützt).

## Wo werden all meine Daten (Einstellungen, Nachrichten, etc.) gespeichert?
In dem Ordner:
  - Windows: {Benutzerordner}/Kontalk
  - Linux: {Benutzerordner}/.kontalk