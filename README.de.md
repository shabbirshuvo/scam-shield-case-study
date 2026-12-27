# Scam Shield: Ist diese Nachricht Betrug?

**Nachricht einfügen, jeden Grund sehen.** Scam Shield prüft Nachrichten, Shops, Wohnungs- und Jobangebote auf Anzeichen von Betrug. Die App zeigt das Ergebnis, jeden Grund, mit Zitat oder Quelle, wo es eine gibt, und was Sie jetzt tun können. Es gibt sie auf Deutsch und Englisch.

[▶ Fertiges Beispiel ansehen](https://scamshield.shabbir.pro/example) (ohne Konto) · [Mit kostenlosem Konto ausprobieren](https://scamshield.shabbir.pro) · [English version](README.md)

[![Startseite von Scam Shield: eine Paket-SMS, deren verdächtige Stellen markiert sind, eingestuft als sehr wahrscheinlich Betrug](screenshots/01-start-de.png)](https://scamshield.shabbir.pro/example)

> Dieses Repository ist die Fallstudie: was das Produkt tut und wie gut es funktioniert. Der Quellcode ist nicht öffentlich; **ein Code-Einblick ist im Vorstellungsgespräch möglich.** Die Paket-Nachricht auf den Bildern ist ein erfundenes Beispiel.

---

## Das Problem

Falsche Paketgebühren, Bankwarnungen, Wohnungs- und Jobangebote sehen echt aus, und man muss unter Zeitdruck entscheiden. Ein bloßes „Betrug“ oder „kein Betrug“ hilft wenig, wenn niemand sagt, warum. Und ein Werkzeug, das sicher klingt, ohne es zu sein, kann schaden.

Scam Shield zeigt seine Gründe und sagt „nicht sicher“, wenn die Belege nicht reichen.

## Was Sie tun können

1. **Eine Nachricht, einen Shop, ein Wohnungs- oder Jobangebot einfügen** und ein Ergebnis mit allen Gründen erhalten, mit Zitat oder Quelle, wo es eine gibt.
2. **Sehen, was jetzt zu tun ist,** auch wenn Sie schon geklickt oder gezahlt haben.
3. **Eine Rückfrage beantworten,** wenn etwas unklar ist; danach läuft die Prüfung weiter.
4. **Frühere Prüfungen ansehen** und ein Ergebnis per Link teilen. Den Link können Sie zurückziehen.
5. **So nutzen, wie es Ihnen passt:** auf Deutsch oder Englisch, hell oder dunkel, am Handy oder Computer.

Das fertige Beispiel können Sie ohne Konto öffnen. Für eigene Nachrichten ist ein kostenloses Konto nötig.

| | |
|---|---|
| ![Das Ergebnis mit den nächsten Schritten](screenshots/02-result-de.png) | ![Die Gründe: was für Betrug spricht und was dagegen](screenshots/03-reasons-de.png) |
| ![Dasselbe Ergebnis im dunklen Design](screenshots/04-result-dark-de.png) | <img src="screenshots/05-phone-de.png" alt="Das Ergebnis auf dem Handy" width="260"> |

## Ergebnisse

Getestet am 26. Dezember 2026 mit 181 echten Nachrichten aus öffentlichen Sammlungen, die für die App neu waren: 86 Betrugsnachrichten und 95 echte Nachrichten.

| | Ergebnis |
|---|---|
| Betrug erkannt | **76 von 86** (88 %) |
| Betrug nicht erkannt | 10 von 86, alle mit „nicht sicher“ eingestuft; keine bekam „keine Warnzeichen“ |
| Echte Nachrichten fälschlich gemeldet | **7 von 95** (7 %), alles Konto- oder Bestellmails |
| Echte Nachrichten mit „nicht sicher“ | 50 von 95 |
| Zeit pro Nachricht | rund 2 Sekunden (Median), ohne Live-Prüfung von Websites |

**So sind die Zahlen zu lesen**

- Bei einem Test dieser Größe können die wahren Werte bei etwa 80 bis 94 % für erkannten Betrug und 4 bis 14 % für Fehlalarme liegen.
- Ein zweiter Lauf mit denselben Nachrichten einen Tag später, nach kleinen Änderungen an der App, erkannte 77 von 86 Betrugsnachrichten und meldete 11 von 95 echten Nachrichten fälschlich. Auch die Antworten der KI schwanken leicht von Lauf zu Lauf.
- Die Live-Prüfung von Websites war in beiden Läufen ausgeschaltet. In der App ist sie eingeschaltet, deshalb kann die Prüfung einer Nachricht mit Link länger dauern.

**Schwachstellen**

- Etwa die Hälfte der echten Nachrichten bekam „nicht sicher“ statt einer klaren Antwort.
- Englische SMS waren schwieriger (23 von 30 erkannt) als deutsche Phishing-Mails (37 von 37).
- Kein Prüfer findet jeden Betrug. Ungewöhnlicher Betrug ohne bekannte Merkmale kann durchrutschen.

## Sicherheit und Datenschutz

- **Feste Regeln bestimmen das Ergebnis, nicht die KI.** Die App verspricht nie, dass eine Nachricht harmlos ist.
- **Persönliche Angaben werden vor dem Speichern entfernt:** Telefonnummern, Kontonummern und E-Mail-Namen.
- **Ihre Prüfungen gehören Ihnen.** Andere Nutzer sehen eine Prüfung nur, wenn Sie einen Link teilen, und Sie können Ihr Konto löschen.

## Technik (Überblick)

Eine Web-App mit Next.js, TypeScript, Python, FastAPI und PostgreSQL. Sie läuft in Docker-Containern und wird vor einer Veröffentlichung automatisch getestet.

## Was wir gelernt haben

- **Mehr KI ist nicht automatisch besser.** Wir haben auch einfachere Varianten gemessen. Die zusätzlichen KI-Schritte verbesserten vor allem die Erklärungen, nicht die Erkennung.
- **„Nicht sicher“ ist eine ehrliche Antwort, aber zu viele davon machen ein Werkzeug weniger nützlich.** Das verbessern wir als Nächstes.

---

Entwickelt von [Shabbir](https://shabbir.pro). Code-Einblick im Vorstellungsgespräch möglich.
