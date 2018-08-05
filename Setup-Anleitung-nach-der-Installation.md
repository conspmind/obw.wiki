# Setup-Anleitung nach der Installation

Sobald osTicket installiert ist, muss es über das Admin-Panel weiter konfiguriert werden, bevor es vollständig nutzbar ist. Nur Mitarbeiter mit Admin-Rechten können auf das Admin-Panel zugreifen. 

## E-Mail-Einrichtung

Mit osTicket kann eine unbegrenzte Anzahl von E-Mail-Adressen einrichtet werden, um alle E-Mail-Konten des Unternehmens zu verwalten. Eingehende E-Mails werden in Support-Tickets umgewandelt, so dass alle per E-Mail versendeten Supportanfragen an einem Ort verwaltet, organisiert und archiviert werden können.

## E-Mail-Einstellungen

osTicket wird mit generischen E-Mail-Vorlagen ausgeliefert, die für automatische Antworten, Warnungen, Benachrichtigungen und Antworten verwendet werden.

## E-Mail-Vorlagen

osTicket stützt sich beim Versand von automatischen Antworten, Mitteilungen und Warnungen auf vordefinierte Vorlagen. Jede Vorlage hat einen Satz von variablen Platzhaltern, wie unten gezeigt.

### Variablen
BASE VARIABLE

* %{ticket.id} 	           Ticket ID (internal ID)
* %{ticket.number} 	   Ticket Nummer (external ID)
* %{ticket.email} 	   Email Adresse
* %{ticket.name} 	   Voller Name
* %{ticket.subject} 	   Subject
* %{ticket.phone} 	   Telefonnummer | ext
* %{ticket.status} 	   Status
* %{ticket.priority} 	   Priorität
* %{ticket.assigned} 	   Assigned staff and/or team
* %{ticket.create_date}    Erstellungsdatum
* %{ticket.due_date} 	   Due date
* %{ticket.close_date} 	   Datum geschlossen
* %{ticket.auth_token} 	   Auth. token used for auto-login
* %{ticket.client_link}    Client's ticket view link
* %{ticket.staff_link} 	   Staff's ticket view link

ERWEITERBARE VARIABLEN

* %{ticket.topic} 	Hilfethema
* %{ticket.dept} 	Abteilung
* %{ticket.staff} 	Eingesetztes Personal
* %{ticket.team} 	Zugeordnetes Team

WEITERE VARIABLEN

* %{message} 	Eingehende Nachricht
* %{response} 	Ausgehende Antwort
* %{comments} 	Kommentare zuweisen/übernehmen
* %{note} 	Internal note (expandable)
* %{assignee} 	Beauftragter Mitarbeiter/Team
* %{assigner} 	Der Mitarbeiter, der die Ticket ausstellt
* %{signature} 	Unterschrift des Personals (Auswahl)
* %{url} 	osTicket-Basisurl (FQDN)

Es können nur bekannte (unterstützte) Variablen ersetzt werden. Nicht-Basis-Variablen hängen vom Kontext des verwendeten Template-Typs ab.

1. **Neue automatische Ticket-Antwort:** 
Autoresponse an Benutzer/Client auf neues Ticket gesendet, falls aktiviert. Soll dem Benutzer die Ticket-ID geben, mit der der Status des Tickets überprüft werden kann.
2. **Neue Nachricht Automatische Antwort:** 
Bestätigung an den Benutzer, wenn eine neue Nachricht an ein bestehendes Ticket angehängt wird. Dies kann per E-Mail oder webbasiert erfolgen.
3.** Über-Grenzwert-Benachrichtigung:** 
Ticket verweigert Kündigung. Dies ist eine einmalige Benachrichtigung, wenn der Benutzer die in der Präferenzsektion definierten maximal zulässigen offenen Tickets erreicht hat. Angemessene Begrenzung hilft bei der Kontrolle von Spam und möglichen E-Mail-Flut-Schleifen.
4. **Ticketantwort/Antwort:** 
Nachrichtenvorlage, die verwendet wird, wenn auf ein Ticket geantwortet wird oder der Benutzer einfach nur über eine Antwort/Antwortverfügbarkeit informiert wird.
5.** Neuer Ticket-Alarm:** 
Benachrichtigung der Mitarbeiter über neue Tickets.
6.** New Message Alert:** 
Alarm an die Mitarbeiter, wenn der Benutzer auf ein vorhandenes Ticket antwortet.
7. **New Internal Note Alert:** 
Alarm an ausgewählte Mitarbeiter (falls aktiviert), wenn eine interne Notiz an ein Ticket angehängt wird.
8. **Zugewiesener Ticket-Alarm:** 
Alarm an das Personal bei der Ticketzuweisung.
9.**Overdue/Stale Alert: **
Benachrichtigung des Personals bei veralteten oder überfälligen Tickets.