---
sidebar_label: Details
---

# Guthaben-System

:::info
Das Guthaben-System ist ein digitales Kontoblatt, in dem für jedes Mitglied alle Bestellungen, Guthaben-Aufladungen und der Pfand berücksichtigt sind. Zu jedem Zeitpunkt kann eingesehen werden, wie hoch der jeweilige Guthaben-Stand ist und auch, wie er sich zusammensetzt.
:::

## Es gibt zwei verschiedene Einstellungen

* [Guthaben-System mit automatischem Kontoabgleich - **empfohlen**](/guthaben/automatischer-kontoabgleich)
* [Guthaben-System mit selbstständiger Aufladung - **nicht empfohlen**](/guthaben/selbststaendige-aufladung)

## QR-Code für Überweisungen {#qr-code}
:::tip[Neu in v4.4 (Herbst 2027)]
In der Guthaben-Übersicht wird neben den Bankdaten ein QR-Code angezeigt. Dieser kann mit den meisten Banking-Apps gescannt werden, Empfänger, IBAN, Betrag und Verwendungszweck sind dann bereits ausgefüllt.

Für den QR-Code gibt es unter "Homepage-Verwaltung / Einstellungen / Guthaben und Zahlungen" die folgenden Felder:

* **Kontoinhaber:** Name des Kontoinhabers für die Guthaben-Einzahlungen. Ohne Kontoinhaber wird kein QR-Code angezeigt.
* **IBAN:** Ohne IBAN wird kein QR-Code angezeigt.
* **BIC:** optional

Das bisherige Feld "Zusätzliche Infos für die Guthaben-Einzahlungen" (früher "Bankverbindung") wird weiterhin bei den Bankdaten angezeigt, z.B. für Hinweise zum Verwendungszweck.

Beim Update werden Kontoinhaber, IBAN und BIC automatisch aus den bisherigen Bankdaten vorbefüllt. Die bisherigen Bankdaten bleiben dabei unverändert.

* Übernommen werden nur eine IBAN mit gültiger Prüfsumme und ein gültiger BIC.
* Wird kein Kontoinhaber gefunden (z.B. wenn nur der Name der Bank angegeben war), wird der Name der Foodcoop eingetragen.

Bitte nach dem Update die drei Felder kontrollieren - vor allem den Kontoinhaber: Gehört das Konto nicht der Foodcoop selbst (sondern z.B. einem Verein oder einer Privatperson), muss er korrigiert werden.
:::


## Superadmin-Funktionen

Superadmins können auch Guthaben-Aufladungen und Rückzahlungen (z.B. wenn das Mitglied aus dem Verein ausscheidet und noch über Guthaben verfügt) für andere Mitglieder tätigen, sowie bereits getätigte Einzahlungen aus fremden Guthaben-Konten löschen. Dazu in der Mitglieder-Liste auf den jeweiligen Kontostand des Mitglieds klicken.

## Guthaben-Erinnerungs-Mail

Einmal pro Woche wird automatisch eine Erinnerungs-Mail an jene Mitglieder versendet, deren Kontostand das eingestellte Limit unterschreitet. Die Erinnerungs-Mail kann vom Mitglied in seinem Profil auch abbestellt werden.

## Bestellen sperren ab bestimmtem Guthaben-Stand
In den Einstellungen kann ein Bestell-Limit angegeben werden, bis zu welchem bestellt werden kann (z.B. -100,00 €).

Das eingestellte Guthaben-Limit kann nun beim normalen Bestellen nicht mehr unterschritten werden. Bei Sofort-Bestellungen und Preis- bzw. Gewichtsanpassungen ist dies aber weiterhin möglich.

Den Guthaben-Saldo aller Mitglieder sieht man im Admin-Bereich unter "Homepage-Verwaltung / Finanzberichte / Tab Guthaben-Übersicht".
