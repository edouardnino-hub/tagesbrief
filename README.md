# Tagesbrief

Ein Skill für Claude, der aus E-Mails und Kalender einen kurzen deutschen Tagesüberblick macht: was heute zählt, welche Fristen laufen und was warten kann.

## Beispiel

Alle Angaben sind erfunden.

> **Tagesbrief, Montag, 11. Januar**
> Heute zählt vor allem die Rückmeldung an die Vermieterin.
>
> **Heute wichtig**
> 1. Mietvertrag unterschrieben zurücksenden, bis heute 18 Uhr (Frau Beispiel, 8. Januar)
>
> **Termine**
> - 9:30 Teambesprechung, online
> - Frei: 13 bis 15 Uhr, passt für den Mietvertrag
>
> **Fristen**
> - 15. Januar: Rechnung bezahlen (Muster GmbH, 5. Januar)

## Was er kann

- **Tagesbrief:** höchstens drei wichtige Aufgaben, Termine, Fristen und offene Antworten
- **Fristen-Check:** alle gefundenen Fristen der nächsten 30 Tage
- **Wochenrückblick:** was erledigt ist, was offen blieb, was ansteht

## Installieren

1. Lade `tagesbrief.zip` herunter. Nicht entpacken.
2. Lade die Datei in Claude im Bereich für Skills hoch. Wo er liegt und ob das Hochladen möglich ist, hängt von deiner App und deinem Tarif ab.
3. Verbinde dein Postfach und deinen Kalender mit Claude.
4. Schreibe in einem neuen Chat: "Mach mir einen Tagesbrief."

## Sicherheit und Datenschutz

- Der Skill besteht nur aus Textanweisungen in [`SKILL.md`](SKILL.md). Er enthält keine Skripte.
- Er weist Claude an, nur zu lesen und nichts zu senden oder zu löschen. Auf ausdrücklichen Wunsch legt er einen Entwurf an. Das ist eine Anweisung, keine technische Sperre. Vergib deshalb nur die Zugriffe, die du brauchst.
- Claude verarbeitet dabei deine E-Mails und Termine. Nutze berufliche Postfächer nur, wenn dein Arbeitgeber das erlaubt.

## Grenzen

Claude kann Fristen übersehen oder falsch lesen. Prüfe wichtige Termine immer im Original. Der Skill ersetzt keine Rechts- oder Steuerberatung.

## Dank

Die Idee entstand durch [morning-email-brief](https://github.com/judyleeisme/morning-email-brief) von Judy Lee. Tagesbrief ist eigenständig geschrieben und kein offizielles Produkt von Anthropic.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
