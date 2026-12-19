# Claude Code ohne Abo: Wie es offiziell funktioniert, was ein API-Key im Monat kostet und wann sich Pro doch lohnt (Konfiguration Schritt für Schritt)

Ja, Claude Code läuft ohne Claude-Abo. Das CLI selbst ist kostenlos, und Anthropic dokumentiert den Weg offiziell: Ein API-Key als Umgebungsvariable hat Vorrang vor jeder angemeldeten Subscription. Das Help Center schreibt wörtlich: *"Claude Code prioritizes environment variable API keys over authenticated subscriptions."* Du startest das Terminal-Tool also mit einem Key, der pro Token abrechnet, und zahlst nur, wenn du wirklich eine Aufgabe laufen lässt. Gratis ist das trotzdem nicht: Jede echte Nutzung ist ein Modellaufruf, und der kostet Token. Eine typische Coding-Aufgabe mit 20 Agentenschritten auf Claude Sonnet liegt zu Anthropics Listenpreisen bei rund $1.24. Ohne Grundgebühr einsteigen kannst du zum Beispiel über ppq.ai, ein Pay-per-Prompt-Gateway, das Guthaben ab $0.10 verkauft.

> Wer Claude Code gelegentlich oder in Schüben nutzt, fährt mit einem Token-Key am besten: keine monatliche Gebühr, in ruhigen Monaten null Kosten. Wer fast täglich arbeitet und in den Pro-Limits bleibt, ist mit dem Pro-Abo für $20 im Monat besser bedient.
>
> 👉 [ppq.ai öffnen und Guthaben ab $0.10 aufladen](https://ppq.ai/invite/febae3ed)

## Wie Claude Code ohne Abo offiziell funktioniert

Die Authentifizierungs-Doku von Anthropic nennt drei Wege, die ohne Pro, Max oder Ultra laufen. Alle drei enden an derselben Stelle: Claude Code holt sich seine Zugangsdaten nicht aus einem Abo-Login, sondern aus der Umgebung, in der du es startest.

| Weg | Anmeldung | Abrechnung | Passt für |
| --- | --- | --- | --- |
| Anthropic Console | Console-Login oder `ANTHROPIC_API_KEY` | Pay-as-you-go über vorausgekaufte Credits | Direkte Abrechnung bei Anthropic, Playground inklusive |
| Cloud-Anbieter (Bedrock, Google Cloud, Foundry) | Cloud-Anmeldedaten | Cloud-Rechnung | Organisationen mit bestehendem Cloud-Vertrag |
| LLM-Gateway (z. B. ppq.ai) | `ANTHROPIC_BASE_URL` + `ANTHROPIC_AUTH_TOKEN` | Gateway-Guthaben | Nutzungsbasiert, mehrere Anbieter über einen Key |

Über die Console kaufst du Nutzungsguthaben im Voraus. Diese Credits gelten ein Jahr, abgerechnet wird nur für erfolgreiche Aufrufe, wobei eine mitten im Vorgang abgebrochene Anfrage trotzdem berechnet wird. Ein Auto-Reload lässt sich einschalten. Bezahlt wird per Kredit- oder Debitkarte; PayPal und Venmo nimmt Anthropic nicht an, Rechnungen gibt es nur nach Absprache mit dem Vertrieb. Praktisch: Ab Claude Code v2.1.242 kannst du dich mit einem Console-Konto direkt anmelden, ohne überhaupt einen API-Key zu erzeugen. Neue Console-Nutzer bekommen laut Help Center "a small amount of free credits", einen konkreten Betrag nennt Anthropic nicht.

Zwei Sachen, die in den Anleitungen selten auftauchen: Mit `/status` siehst du jederzeit, welche Authentifizierung gerade greift. Und Claude Code on the Web, die gehostete Browser-Version, akzeptiert keine API-Keys, sie läuft ausschließlich mit Subscription-Zugangsdaten. Terminal und IDE gehen ohne Abo, die Web-Variante nicht.

## Was Claude-Modelle pro Token kosten

Die offiziellen Preise, Stand 24. Oktober 2026, in USD pro Million Tokens:

| Modell | Input | Output | Cache lesen | 100K in + 20K out |
| --- | --- | --- | --- | --- |
| Claude Haiku 5.5 | ab $0.10 | ab $0.50 | $0.01 | $0.02 |
| Claude Sonnet 5.5 | $2 | $10 | $0.10 | $0.40 |
| Claude Opus 5.5 | $4 | $20 | $0.20 | $0.80 |
| Claude Fable 5.1 | $10 | $50 | $0.25 | $2.00 |

Die Cache-Spalte ist mehr als eine Fußnote. Agent-Schleifen lesen denselben Kontext immer wieder neu ein, und Cache-Lesezugriffe kosten ein Zehntel des normalen Inputs. Wer lange Sitzungen fährt, zahlt dadurch deutlich weniger als die reine Input-Output-Rechnung vermuten lässt.

Zum Vergleich die Abo-Seite, Stand 22. November 2026 laut Anthropics Preisseite, alle Angaben ohne Steuern: Pro kostet $20 im Monat oder $17 pro Monat bei Jahreszahlung ($200 im Voraus), Max $100, Ultra $200. Am 30. Oktober 2026 hat Anthropic Max 5x in Max und Max 20x in Ultra umbenannt, die Preise blieben gleich; verifizierte Ultra-Konten haben kein 5-Stunden-Sitzungslimit. Wichtig zu wissen: Chat und Claude Code teilen sich dieselben Sitzungs- und Wochenlimits, feste Kontingente veröffentlicht Anthropic nicht. Und die monatlichen API-Credits, die Max und Ultra mitbringen, decken die interaktive Claude-Code-Nutzung im Terminal, in der IDE, in der Desktop-App und im Web nicht ab.

## ppq.ai: Claude-Modelle ohne Abo, ohne Konto, ab $0.10

ppq.ai (PayPerQ) ist ein Pay-per-Prompt-Gateway: kein Abo, keine Grundgebühr, keinekonto-Pflicht. Ein Guthaben ab $0.10 reicht als Einstieg, aufgeladen wird mit allen gängigen Kryptowährungen oder mit Karte. Laut Eigendarstellung gibt ein durchschnittlicher Chat-Nutzer rund $4 im Monat aus. Der API-Key funktioniert in Claude Code und Cursor, und hinter einem Key liegen Modelle mehrerer Anbieter, darunter Anthropics Claude-Reihe, OpenAI-Modelle, Kimi und DeepSeek. Kontingente setzt ppq auf Account-Ebene keine; einzelne Modelle können trotzdem HTTP-429-Fehler liefern.

Die Claude-Preise bei ppq, abgelesen von der aktuellen Preisseite (Dezember 2026), erste Preisstufe in USD pro Million Tokens:

| Modell | Input | Output | Cache lesen | Start |
| --- | --- | --- | --- | --- |
| Claude Haiku 5.5 | $0.1055 | $0.5275 | $0.01055 | [ Key holen](https://ppq.ai/invite/febae3ed) |
| Claude Sonnet 5.5 | $2.11 | $10.55 | $0.1055 | [ Key holen](https://ppq.ai/invite/febae3ed) |
| Claude Opus 5.5 | $4.22 | $21.10 | $0.211 | [ Key holen](https://ppq.ai/invite/febae3ed) |
| Claude Fable 5.2 | $8.44 | $42.20 | $0.211 | [ Key holen](https://ppq.ai/invite/febae3ed) |

Ehrlich gerechnet liegt ppq damit rund 5 % über Anthropics Liste (Sonnet: $2.11 statt $2.00). Wer ausschließlich den Token-Preis maximiert, findet Gateways, die weiter darunter liegen; Kunavo wirbt damit, 30 % unter Liste zu rechnen, und die Mindestaufladungen der Konkurrenz starten bei $5 (QCode) und $10 (Kunavo). Dafür bietet ppq Dinge, die diese drei nicht in der Kombination haben. Es gibt schlicht kein Konto: Eine Credit-ID ist dein Zugang, sie funktioniert wie Bargeld, und verlierst du sie, holt sie dir niemand zurück. Ein Passkey oder ein E-Mail-, Google- oder GitHub-Login sichert die Wiederherstellung. Bezahlst du mit Krypto, hinterlässt du weder Namen noch E-Mail. Textanfragen aus Web-App und API laufen in einer AWS-Nitro-Enclave, einem abgeschotteten System, in das weder ppq-Mitarbeiter noch AWS einloggen können; der Modellanbieter sieht den Prompt zwar auf den meisten Modellen, aber ohne deine Identität. Bei den E2EE-Modellen kann ihn der Anbieter gar nicht lesen. Grenzen gibt es auch hier: Bilder, Video und Audio gehen nicht durch die Enclave, deine IP ist am Netzrand sichtbar wie auf jeder Website, und ppq speichert Abrechnungs-Metadaten wie Credit-ID, Modell und Tokenzahlen. Auf der Preisseite steht pro Modell eine zweite, rund 56 % höhere Preisstufe für die besonders abgesicherte E2EE-Ausführung; welche Stufe in welchem Modus greift, ist dort dokumentiert. Im Web-Chat gibt es zusätzlich kostenfrei nutzbare Modelle.

## Claude Code mit ppq.ai verbinden

Die Installation ist eine Zeile, ohne Node.js und ohne Admin-Rechte: unter macOS, Linux und WSL `curl -fsSL https://claude.ai/install.sh | bash`, unter Windows in der PowerShell `irm https://claude.ai/install.ps1 | iex`. Voraussetzungen laut Anthropic: macOS 13.0+, Windows 10 ab Build 1809 nativ (WSL ist eine Option, keine Pflicht), Ubuntu 20.04+, Debian 10+ oder Alpine 3.19+, mindestens 4 GB RAM. Deutschland, Österreich und die Schweiz gehören zu den unterstützten Ländern. Lass im Startmenü den Eintrag "Windows PowerShell (x86)" links liegen, der 32-Bit-Prozess bricht mit der Meldung `does not support 32-bit Windows` ab.

Danach folgen fünf Umgebungsvariablen, die den Unterschied zwischen "läuft" und "läuft zum richtigen Preis" ausmachen:

| Variable | Wert | Warum sie zählt |
| --- | --- | --- |
| `ANTHROPIC_BASE_URL` | `https://api.ppq.ai` | Kein `/v1` am Ende. Claude Code hängt `/v1/messages` selbst an; mit `/v1` landet die Anfrage auf `/v1/v1/messages` und stirbt mit 404. |
| `ANTHROPIC_AUTH_TOKEN` | dein ppq-Key | Geht als Bearer-Header mit und hat sofort Vorrang. Wer stattdessen `ANTHROPIC_API_KEY` setzt, muss den Key im interaktiven Modus einmal bestätigen; lehnst du ab, wird er ignoriert, ohne nochmal zu fragen (Reaktivierung unter `/config` → *Use custom API key*). |
| `ANTHROPIC_MODEL` | z. B. `claude-sonnet-5-5` | Legt das Startmodell fest. Ohne sie startet die Sitzung auf dem aktuellen API-Standard, und das ist derzeit Opus 5.5, pro Token doppelt so teuer wie Sonnet. |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `claude-opus-5-5` | Ziel von `/model opus`; braucht Claude Code ab Version 2.1.280. |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `claude-haiku-5-5` | Modell der Hintergrundfunktionen; ab 2.1.293 zeigt der Alias auf Haiku 5.5, davor auf eine datierte Haiku-4.5-ID, die viele Gateways nicht kennen (404). |


export ANTHROPIC_BASE_URL="https://api.ppq.ai"
export ANTHROPIC_AUTH_TOKEN="dein-ppq-key"
export ANTHROPIC_MODEL="claude-sonnet-5-5"
export ANTHROPIC_DEFAULT_SONNET_MODEL="claude-sonnet-5-5"
export ANTHROPIC_DEFAULT_OPUS_MODEL="claude-opus-5-5"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="claude-haiku-5-5"
claude


Welche genauen Modell-IDs ppq über den Anthropic-Endpunkt annimmt, zeigt dessen Modellseite; bei einem 404 lohnt ein Blick auf die Schreibweise. Alte Installationen bringst du mit `claude update` auf den nötigen Stand. Nach dem Start beantwortet `/status` die Frage, welche Abrechnung gerade greift, und das ist wichtiger, als es klingt: Steht in deiner Shell ein `ANTHROPIC_API_KEY`, benutzt Claude Code diesen Key stillschweigend statt eines angemeldeten Abos. Dann fallen API-Gebühren an, und das Abo-Kontingent bleibt unberührt. In geteilten Skripten oder CI solltest du die Variable deshalb nicht blind löschen, sondern gezielt mit `unset ANTHROPIC_API_KEY` für die Sitzung entfernen.

Wer die Enclave-Verifizierung zusätzlich auf dem eigenen Rechner erzwingen will, setzt `PPQ_API_KEY`, startet `npx ppq-private-mode` und zeigt Claude Code auf `http://127.0.0.1:8787`. Die enclave-seitige Prüfung läuft bei der Web-App automatisch, dort wird vor dem Senden die AWS-signierte Attestation gegen den veröffentlichten Build-Fingerprint verglichen.

👉 [ppq.ai-Key erstellen und Claude Code verbinden](https://ppq.ai/invite/febae3ed)

## Was das ohne Abo im Monat kostet

Alle Preise: Stand 13. Dezember 2026, zusammengerechnet aus dem Anthropic-Katalog vom 24. Oktober 2026 und der aktuellen ppq-Preisseite; vor dem Kauf auf der jeweiligen Seite prüfen, Tokenpreise ändern sich öfter als Abopreise. Die Rechnung nimmt Sonnet und ein Arbeitsmuster an, das Gateway-Anbieter für Claude Code veröffentlicht haben: ein Agentenschritt mit rund 25.000 Input- und 1.200 Output-Tokens, ohne Caching.

| Szenario | Anthropic-Liste | ppq.ai |
| --- | --- | --- |
| Ein Agentenschritt | $0.062 | $0.065 |
| Aufgabe mit 20 Schritten | $1.24 | $1.31 |
| 10 Aufgaben im Monat | $12.40 | $13.10 |
| 5 Aufgaben pro Tag, 20 Arbeitstage | $124 | $131 |

Drei Korrekturen an dieser Tabelle in beide Richtungen: Echtes Caching drückt die Kosten, weil wiederholt eingelesener Kontext nur ein Zehntel kostet. Aufgaben auf Opus 5.5 oder Fable verdoppeln bis verfünffachen sie. Und manche Gateways rechnen bis zu 30 % unter Liste, ppq 5 % darüber.

Die Schwelle zum Abo liegt damit ungefähr bei 15 Aufgaben à 20 Schritten pro Monat: $20 Pro kaufen zu Listenpreisen rund 16 solche Aufgaben, bei ppq etwa 15. Darunter ist der Token-Key günstiger oder gleichauf, darüber holt das Abo mehr heraus, solange du in den Pro-Limits bleibst. Der zweite Faktor ist die Regelmäßigkeit. Der Key kostet in Monaten ohne Nutzung exakt nichts, das Abo nicht. Wer Claude Code drei Wochen nicht anfasst und dann einen Sprint von zwei Tagen fährt, kommt mit dem Key fast immer billiger weg.

👉 [bei ppq.ai ab $0.10 starten und die Rechnung selbst nachziehen](https://ppq.ai/invite/febae3ed)

## Kostenlos testen: Gastpass, Open-Source-Programm, Lehrkräfte, Ollama

Bevor du irgendetwas kaufst, lohnt ein Blick auf diese Wege, Stand 9. November 2026:

- **Gastpass.** Einladende mit mindestens 31 Tagen Pro oder Max (die Help-Seite nennt auch Ultra, die Guest-Pass-Terms vom 5. November 2026 nur Pro und Max) verschicken Links für 7 Tage Claude Pro, Claude Code ab Tag eins inklusive. Die Bedingungen: Du hast noch nie für irgendein Claude-Produkt bezahlt oder es getestet, Team und Enterprise eingeschlossen, und du musst eine Karte hinterlegen. Nach 7 Tagen wandelt sich der Pass automatisch in ein Pro-Abo für $20 im Monat um, wenn du nicht vorher kündigst. Die Pässe findest Einladende über den Befehl `/passes` oder in den Einstellungen.
- **Claude for Open Source.** Sechs Monate Ultra gratis, Listenwert $1.200. Eine von fünf Schwellen genügt: 200.000 monatliche Downloads (oder 500 abhängige Repos, oder 100 abhängige Pakete), Committer-Status in einem anerkannten Projekt, 100 gemergte Pull Requests in fremden Repos innerhalb von 12 Monaten, ein Repo mit 20 oder mehr externen Mitwirkenden, oder ein OpenSSF-Criticality-Score ab 0.4. Wer knapp drunter liegt, kann sich trotzdem bewerben. Nach den 6 Monaten fällt ein kostenloses Konto auf den Free-Plan zurück.
- **Claude for Teachers.** Verifizierte US-K-12-Lehrkräfte bekommen ein Jahr Premium-Claude mit Claude Code und Cowork, Anmeldung bis 30. Juni 2027.
- **Ollama.** Claude Code lässt sich über eine Anthropic-kompatible API mit offenen Modellen wie Qwen 3.5 betreiben, komplett ohne Tokenkosten. Das klingt verlockend, antwortet aber kein Claude, und für größere Repositories empfiehlt Ollama ein Kontextfenster ab 64K Tokens.

Was es nicht gibt: Der kostenlose Claude-Plan enthält Claude Code nicht, an der Kasse gibt es keine Testphase, und geleakte oder "freigeschaltete" Builds bringen nichts, weil das CLI ohnehin gratis ist; sie tauschen höchstens das Modell aus, und jemand zahlt die Aufrufe. Anthropic signiert seine Programmdateien für macOS und Windows und veröffentlicht ein Prüfmanifest, diese Kette fehlt bei fremden Builds.

## Wann Token, wann Abo? Die Entscheidung

Nach all den Zahlen bleibt eine kurze Liste:

- **Gelegentliche oder schubweise Nutzung**, unter etwa 15 Aufgaben à 20 Schritten pro Monat: Token-Key ohne Abo. Bei ppq reichen $0.10 für den Anfang, und in Monaten ohne Nutzung zahlst du nichts.
- **Fast täglich, innerhalb der Pro-Limits:** Pro für $20 im Monat. Bei Jahreszahlung sinkt der Preis auf $17 pro Monat, das spart $40 pro Jahr. Das Kontingent teilt sich mit dem Chat, feste Quoten nennt Anthropic nicht.
- **Lange, harte Sitzungen ohne 5-Stunden-Unterbrechung:** Ultra für $200, sofern dein Konto verifiziert ist. Die mitgelieferten API-Credits decken die interaktive Code-Nutzung trotzdem nicht ab.
- **Organisation mit Cloud-Vertrag:** Bedrock, Google Cloud oder Foundry, die Abrechnung läuft über die Cloud-Rechnung.
- **Open-Source-Maintainer oder US-Lehrkraft:** erst das jeweilige Gratis-Programm prüfen, dann überhaupt bezahlen.

Drei Dinge vor dem ersten Lauf: Prüfe mit `/status`, welche Abrechnung gerade aktiv ist, denn ein in der Shell liegender Key übersteuert ein Abo unbemerkt. Setze die Modell-Variablen, sonst sitzt du auf Opus 5.5 und zahlst das Doppelte. Und sichere deine ppq-Credit-ID mit einem Passkey, denn ohne Konto gibt es auch keinen klassischen Support-Weg zurück ins Guthaben.

👉 [ppq.ai öffnen und mit $0.10 Guthaben loslegen](https://ppq.ai/invite/febae3ed)
