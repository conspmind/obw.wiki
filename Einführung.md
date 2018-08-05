# Einführung

osTicket ist ein weit verbreitetes Open Source Support Ticket System. 
Es integriert Anfragen, die über E-Mail, Telefon und webbasierte Formulare erstellt wurden, nahtlos in eine einfache, benutzerfreundliche Weboberfläche. Verwaltet, organisiert und archiviert alle Supportanfragen und Antworten an einem Ort.

osTicket wird mit einem eigenen webbasierten Installer ausgeliefert, der durch den Installationsprozess führt. Während das Installationsprogramm eine Schritt-für-Schritt-Anleitung während des Installationsprozesses bietet, ist es wichtig und hilfreich, allgemeine Kenntnisse über ** Webserver, PHP und MySQL** zu haben.

## Voraussetzungen

Um osTicket zu installieren, muss auf dem Webserver PHP 5.6 (oder besser) und MySQL 5.0 (oder besser) installiert sein.
Es wird eine MySQL-Datenbank mit gültigem Benutzer, Passwort und Hostnamen benötigt. MySQL-Benutzer müssen FULL-Privilegien auf der Datenbank haben. 

## Erste Schritte

Hier verwendete neueste Version von osTicket 10.0.5. Dateien entpacke, dann die Dateien und Verzeichnisse des Upload-Ordner in ein Verzeichnis der Wahl auf dem Server. Zum Beispiel /osticket/, /helpdesk/ oder /support/ je nach Wunsch. Grundkenntnisse im Umgang mit FTP sind in dieser Phase von Vorteil.

osTicket Installer muss in der Lage sein, ost-config.php im Include-Verzeichnis zu schreiben und zu ändern. 

Sobald alle oben genannten Schritte abgeschlossen sind, kann die Installation und Grundeinrichtung auf einem Webbrowser durchgeführt werden. Der Installer wird einfach über die osTicket-URL aufrufen, z.B. http://www.yourdomain.com/osticket. 

Das Installationsskript von osTicket versucht, Pfade und Berechtigungsprobleme automatisch zu erkennen. 

* Wenn das Skript Konfigurationsfehler entdeckt, kann nicht weitertergemacht werden, bis die Fehler behoben sind.
* Bei gültigen Daten erstellt und füllt das Skript die Datenbank und schreibt eine Konfigurationsdatei.

Der Installer muss die Grundkonfiguration durchführt, die erforderlich ist, um osTicket zum Laufen zu bringen. Nach der Installation ist eine weitere Konfiguration erforderlich, um das System voll funktionsfähig zu machen.

## Fertigstellung

Wenn das Setup-Skript fehlerfrei ausgeführt wurde, dann ist osTicket nun installiert. Mit dem Benutzernamen und Passwort einloggen, die während der Installation erstellt werden. Nachdem die Installation korrekt abgeschlossen wurde, sollte das Support-Ticket-System vollständig für die Verwendung konfiguriert werden.

* Ändern der Berechtigung von include/ost-config.php, um den Schreibzugriff zu entfernen.
* Setup-Verzeichnis löschen
* Aktivieren des Systems

## Selbsthilfe-Fehlerbehebung

Wenn keine einfache Lösung für ein Problem zu finden ist, können die "Show Errors"-Flags in /bootstrap.php (oder /main.inc.php in älteren Versionen) aktiviert werden:

*  Don't Display Errors

ini_set('display_errors',0);

ini_set('display_startup_errors',0);

Ändern in:

ini_set('display_errors',1);

ini_set('display_startup_errors',1);

Dann sollten Fehler entweder im Webbrowser oder in der error.log-Datei des Servers angezeigt werden.

