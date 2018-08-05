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