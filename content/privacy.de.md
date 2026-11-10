---
title: "Datenschutzerklärung"
layout: "legal"
type: "page"
translationKey: "privacy"
updated: "Zuletzt aktualisiert: 10. November 2026"
tldr: "Ihre Chats werden auf Ihrem Gerät Ende-zu-Ende-verschlüsselt, bevor sie gespeichert werden. Wir können Ihre Nachrichten nicht lesen. Wir sammeln nur die minimal notwendigen Daten zur Bereitstellung des Dienstes."
---

## 1. Einleitung

Diese Datenschutzerklärung erklärt, wie chuk.chat ("wir", "uns" oder "unser") Ihre Informationen sammelt, verwendet und schützt, wenn Sie unsere KI-Chat-Anwendung und Dienste nutzen.

Wir nehmen Ihre Privatsphäre ernst und haben unseren Dienst mit Datenschutz als Kernprinzip entwickelt.

## 2. Verantwortlicher

Verantwortlich für die Datenverarbeitung im Sinne von Art. 4 Nr. 7 DSGVO ist:

<!-- TODO Inhaber: Rechtsform und Inhaber ergänzen, sobald geklärt. -->
Dietrich Munier, Chuk Development<br>
c/o MDC Management#5731<br>
Welserstraße 3<br>
87463 Dietmannsried<br>
E-Mail: [privacy@chuk.chat](mailto:privacy@chuk.chat)

Einen Datenschutzbeauftragten haben wir nicht benannt, da wir dazu nicht verpflichtet sind. <!-- TODO prüfen: Ist kein DSB nötig? -->

## 3. Besuch dieser Website, Hosting und Cloudflare

### 3.1 Hosting und Server-Logs

Diese Website (chuk.chat) liegt auf einem Server, den wir selbst mit dem Webserver nginx betreiben. <!-- TODO: Hosting-Anbieter und Standort des Servers ergänzen (z. B. Rechenzentrum, Land) und ggf. Auftragsverarbeitungsvertrag nennen. -->

Wenn Sie die Website aufrufen, verarbeitet der Webserver automatisch diese Daten in Protokolldateien (Server-Logs):

- IP-Adresse des anfragenden Geräts (bei Zugriff über Cloudflare die IP-Adresse des Cloudflare-Servers)
- Datum und Uhrzeit des Zugriffs
- aufgerufene Seite oder Datei und HTTP-Methode
- HTTP-Statuscode und übertragene Datenmenge
- Referrer (die zuvor besuchte Seite), soweit Ihr Browser ihn sendet
- Browser-Kennung (User-Agent)

**Zweck:** Auslieferung der Website, Sicherheit des Servers, Erkennen und Abwehren von Angriffen und Fehleranalyse.

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. f DSGVO. Unser berechtigtes Interesse ist ein sicherer und funktionsfähiger Betrieb der Website.

**Speicherdauer:** Wir löschen die Server-Logs, sobald sie für diese Zwecke nicht mehr gebraucht werden. Logs, die wir zur Aufklärung eines Sicherheitsvorfalls brauchen, bewahren wir bis zum Abschluss der Aufklärung auf. <!-- TODO: konkrete Speicherdauer der nginx-/Docker-Logs auf dem Server festlegen und hier eintragen. Im Repo (nginx.conf, docker-compose.yml) ist keine Rotation konfiguriert; nginx schreibt nach stdout, die Aufbewahrung hängt am Docker-Log-Treiber des Servers. -->

Die Website setzt keine Tracking- oder Analyse-Skripte ein.

### 3.2 Cloudflare

Wir nutzen für diese Website und für unsere Dienste das Content Delivery Network und die Sicherheitsdienste von Cloudflare, Inc., 101 Townsend St, San Francisco, CA 94107, USA ("Cloudflare"). Alle Anfragen an die Website laufen über Server von Cloudflare. Cloudflare verarbeitet dabei die Verbindungsdaten Ihres Aufrufs (insbesondere IP-Adresse, Zeitpunkt, aufgerufene Adresse, Browser-Kennung), um die Inhalte schnell auszuliefern, die Verbindung zu verschlüsseln und Angriffe (zum Beispiel DDoS-Angriffe) abzuwehren. Cloudflare verschleiert außerdem E-Mail-Adressen auf der Website vor automatisierten Spam-Sammlern; dafür wird ein kleines Skript von Cloudflare geladen.

**Rechtsgrundlage:** Art. 6 Abs. 1 lit. f DSGVO. Unser berechtigtes Interesse ist eine schnelle, sichere und gegen Angriffe geschützte Bereitstellung unserer Website und Dienste.

Cloudflare ist nach dem EU-US Data Privacy Framework (DPF) zertifiziert. Die Übermittlung in die USA stützt sich auf den Angemessenheitsbeschluss der EU-Kommission (Art. 45 DSGVO). Mehr dazu in der [Datenschutzerklärung von Cloudflare](https://www.cloudflare.com/privacypolicy/).

## 4. Informationen, die wir sammeln

### 4.1 Kontoinformationen

Wenn Sie ein Konto erstellen, sammeln wir:

- E-Mail-Adresse (in Klartext in der Supabase-Datenbank gespeichert)
- Anzeigename (optional, in Klartext gespeichert)
- Passwort (als sicherer Hash gespeichert, niemals in Klartext)

**Wichtig:** Ihre E-Mail und Ihr Benutzername werden im Standarddatenbankformat (nicht verschlüsselt) gespeichert, da dies für die Authentifizierung und E-Mail-Kommunikation erforderlich ist. Nur Ihre Chat-Nachrichten werden verschlüsselt.

### 4.2 Chat-Daten

Alle Ihre Chat-Nachrichten und Konversationen werden auf Ihrem Gerät mit AES-256-GCM-Verschlüsselung Ende-zu-Ende-verschlüsselt, bevor sie an Supabase gesendet werden. Das bedeutet:

- Ihr Verschlüsselungsschlüssel wird von Ihrem Passwort abgeleitet und verlässt niemals Ihr Gerät
- Wir speichern nur verschlüsselte Daten und können Ihre Nachrichten nicht entschlüsseln
- Nur Sie können Ihren Chat-Verlauf lesen

### 4.3 Nutzungsinformationen

Wir sammeln die folgenden Nutzungsdaten für Abrechnungs- und Dienstbetriebszwecke:

- Abonnementstatus und Zahlungsinformationen (sicher über Stripe verarbeitet)
- **Token-Nutzungsdaten:** Für jede KI-Nachricht protokollieren wir:
  - Eingabe-Tokens (Prompt-Länge)
  - Ausgabe-Tokens (Antwortlänge)
  - Verwendeter Modellname (z.B. "deepseek-r1-0528", "qwen3-235b-a22b")
  - Anbietername (z.B. "DeepSeek", "Qwen")
  - Zeitstempel

Diese Daten werden in Supabase gespeichert, um Ihre Nutzung und Abrechnung zu berechnen. Wir speichern NICHT den tatsächlichen Nachrichteninhalt in diesen Protokollen - nur die Token-Anzahl und Metadaten.

**Betriebsmetriken (PostHog):** Um den Dienst stabil zu betreiben, senden wir pseudonyme technische Ereignisse an PostHog: verwendetes Modell und Anbieter, Token-Anzahl, Latenz, Kosten, HTTP-Status, Fehlertyp, API-Endpunkt und App-Version. Ihr Konto wird dabei durch einen verschlüsselten Hash (HMAC) ersetzt, den PostHog nicht auf Sie zurückführen kann. Diese Ereignisse enthalten nie Ihre Prompts, KI-Antworten, E-Mail-Adresse, Ihren Namen, Ihre IP-Adresse oder Zahlungskennungen.

**Wir sammeln NICHT:** Werbe-IDs, Geräte-Fingerprints oder den Inhalt Ihrer Nachrichten zu Analysezwecken. Diese Website enthält kein Tracking-Skript und die Apps kein Analyse-SDK.

### 4.4 Drittanbieter-KI-Dienste

Wenn Sie KI-Funktionen verwenden, werden Ihre Daten von spezialisierten Drittanbieterdiensten verarbeitet:

- **Textgenerierung (LLMs):** Nachrichten werden entweder an OpenRouter gesendet, das sie nur an Anbieter von open-weight KI-Modellen weiterleitet, oder direkt an einen dieser Inferenz-Anbieter: Fireworks AI, RunAnywhere oder DeepInfra. Über OpenRouter können auch weitere Inferenz-Anbieter eine Anfrage verarbeiten. **Wir unterstützen nur open-weight Modelle** (z.B. Llama, Mistral, Qwen, DeepSeek). Geschlossene/proprietäre Modelle (Claude, GPT-4, Gemini) sind nicht verfügbar. **Modelltraining ist deaktiviert**.
- **Sprach-zu-Text:** Audio wird von Whisper auf der Groq-Infrastruktur zur Transkription verarbeitet.
- **Bildgenerierung:** Bild-Prompts und bei der Bildbearbeitung das Ausgangsbild werden von Replicate verarbeitet. Die erzeugten Bilder werden an Sie ausgeliefert.
- **Websuche:** Wenn die KI im Web sucht, wird die Suchanfrage an die Brave-Search-API gesendet. Ihre Kontodaten werden dabei nicht übermittelt.
- **Embeddings:** Text, der nach Bedeutung durchsuchbar sein soll, wird von DeepInfra oder Fireworks AI in Vektoren umgewandelt.
- **Webseiten lesen:** Wenn die KI eine Webseite öffnet und unser eigener Abruf sie nicht laden kann, wird die Seitenadresse an Firecrawl gesendet, das die Seite für uns lädt.
- **Text-zu-Sprache:** Text wird mit Inworld TTS in Sprache umgewandelt.
- **Sprach- und Videomodi (Demnächst):** Echtzeit-Sprach- und Videokommunikation wird über die LiveKit-Infrastruktur verarbeitet.

**Zero Data Retention (ZDR):** Wir bieten nur KI-Modell-Anbieter an, die Ihre Prompts und KI-Antworten nicht speichern:

- **Über OpenRouter:** Wir bieten ein Modell nur bei einem Anbieter an, den OpenRouter als Zero-Data-Retention-Endpunkt führt, und jede Anfrage trägt OpenRouters Zero-Data-Retention-Vorgabe, sodass OpenRouter sie nur an solche Endpunkte weiterleitet. Siehe [ZDR-Richtlinie von OpenRouter](https://openrouter.ai/docs/guides/features/zdr).
- **Direkte Anbieter:** Fireworks AI, RunAnywhere und DeepInfra erklären jeweils in ihrer eigenen Richtlinie, dass sie Prompts und Antworten nur für die Dauer der Anfrage im Arbeitsspeicher verarbeiten, sie nicht speichern und nicht zum Training verwenden. Sie behalten nur Metadaten wie Token-Zahlen für die Abrechnung. Wir nutzen sie nur für open-weight Modelle, die diese Richtlinien abdecken.

Die Links zur ZDR-Richtlinie jedes Anbieters stehen in Abschnitt 11.

## 5. Wie wir Ihre Informationen verwenden

Wir verwenden gesammelte Informationen, um:

- Den Dienst bereitzustellen und aufrechtzuerhalten
- Die Nutzung zu berechnen und Abrechnung basierend auf Token-Verbrauch zu generieren
- Ihr Abonnement und Ihre Zahlungen zu verarbeiten
- Wichtige Dienstupdates und Sicherheitsbenachrichtigungen zu senden
- Kundensupport bereitzustellen
- Betrug oder Missbrauch zu erkennen und zu verhindern

**Wir verkaufen Ihre persönlichen Informationen nicht an Dritte.**

## 6. Rechtsgrundlage der Verarbeitung (DSGVO Art. 6)

Wir verarbeiten Ihre personenbezogenen Daten auf folgenden Rechtsgrundlagen:

- **Vertragserfüllung (Art. 6 Abs. 1 lit. b DSGVO):** Die Verarbeitung von Kontodaten, Chat-Daten, Zahlungsinformationen und Nutzungsdaten ist zur Erbringung unseres Dienstes und zur Erfüllung unserer vertraglichen Verpflichtungen erforderlich.
- **Berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO):** Wir verarbeiten Daten zur Betrugserkennung, für Sicherheitsmaßnahmen und zur Dienstverbesserung. Dazu gehören auch die pseudonymen Betriebsmetriken an PostHog. Unser berechtigtes Interesse ist die Aufrechterhaltung eines sicheren und funktionsfähigen Dienstes.
- **Rechtliche Verpflichtung (Art. 6 Abs. 1 lit. c DSGVO):** Wir können Daten verarbeiten, um gesetzliche Anforderungen wie Steuervorschriften und Anfragen von Strafverfolgungsbehörden zu erfüllen.
- **Einwilligung (Art. 6 Abs. 1 lit. a DSGVO):** Wo erforderlich, holen wir Ihre ausdrückliche Einwilligung vor der Verarbeitung ein. Sie können Ihre Einwilligung jederzeit mit Wirkung für die Zukunft widerrufen.

**Pflicht zur Bereitstellung (Art. 13 Abs. 2 lit. e DSGVO):** Sie sind gesetzlich nicht verpflichtet, uns Daten bereitzustellen. Für den Vertrag brauchen wir aber Ihre E-Mail-Adresse und ein Passwort, für ein Abo zusätzlich die Zahlungsdaten bei Stripe. Ohne diese Daten können wir kein Konto anlegen und den Dienst nicht erbringen. Der Anzeigename ist freiwillig. Beim Besuch der Website ist die Verarbeitung der Verbindungsdaten (Abschnitt 3) technisch nötig, damit die Seite angezeigt werden kann.

## 7. Datensicherheit

Wir implementieren branchenübliche Sicherheitsmaßnahmen zum Schutz Ihrer Daten:

- **Ende-zu-Ende-Verschlüsselung:** Alle Chat-Daten werden mit AES-256-GCM vor der Speicherung verschlüsselt
- **Sichere Authentifizierung:** Passwörter werden mit bcrypt mit starken Arbeitsfaktoren gehasht
- **HTTPS/TLS:** Alle Datenübertragungen werden mit TLS 1.3 verschlüsselt
- **Sichere Infrastruktur:** Gehostet auf Supabase mit SOC 2 Type II-Konformität

## 8. Datenspeicherung

- **Kontodaten:** Gespeichert, bis Sie Ihr Konto löschen
- **Chat-Daten:** Verschlüsselt gespeichert, bis Sie einzelne Chats oder Ihr Konto löschen
- **Token-Nutzungsprotokolle:** Für Abrechnungszwecke gespeichert und gelöscht, wenn Ihr Konto gelöscht wird
- **Zahlungs- und Rechnungsdaten:** Zahlungsdaten speichert Stripe. Rechnungen und Buchungsbelege bewahren wir so lange auf, wie es die steuer- und handelsrechtlichen Aufbewahrungspflichten verlangen (in der Regel bis zu zehn Jahre, § 147 AO, § 257 HGB).
- **Betriebsmetriken (PostHog):** Die pseudonymen Ereignisse liegen bei PostHog, solange sie für den Betrieb und die Fehleranalyse nötig sind. Sie enthalten keine direkt identifizierenden Daten. <!-- TODO: Aufbewahrungsdauer im PostHog-Projekt prüfen und konkret eintragen. Im api_server ist keine Retention konfiguriert (services/analytics.py setzt nur den Host). -->
- **Server-Logs der Website:** siehe Abschnitt 3.1
- **E-Mails an den Support:** Wir löschen sie, wenn Ihr Anliegen erledigt ist und keine gesetzliche Aufbewahrungspflicht besteht.

## 9. Ihre Rechte

Sie haben gegenüber uns folgende Rechte hinsichtlich Ihrer personenbezogenen Daten:

- **Auskunft (Art. 15 DSGVO):** Sie können Auskunft darüber verlangen, ob und welche Daten wir über Sie verarbeiten, und eine Kopie erhalten.
- **Berichtigung (Art. 16 DSGVO):** Sie können verlangen, dass wir falsche Daten berichtigen und unvollständige Daten ergänzen.
- **Löschung (Art. 17 DSGVO):** Sie können die Löschung Ihrer Daten verlangen. Ihr Konto und alle zugehörigen Daten können Sie auch selbst in der App löschen. Daten, die wir aufgrund gesetzlicher Pflichten aufbewahren müssen, sperren wir statt sie zu löschen.
- **Einschränkung der Verarbeitung (Art. 18 DSGVO):** Sie können verlangen, dass wir Ihre Daten nur noch eingeschränkt verarbeiten, zum Beispiel solange die Richtigkeit der Daten geprüft wird.
- **Datenübertragbarkeit (Art. 20 DSGVO):** Sie können verlangen, dass wir Ihnen die Daten, die Sie uns bereitgestellt haben, in einem strukturierten, gängigen und maschinenlesbaren Format übergeben oder an einen anderen Verantwortlichen übermitteln. Ihre Chats können Sie außerdem selbst in der App exportieren.
- **Widerspruch (Art. 21 DSGVO):** siehe den Hinweis unten.
- **Widerruf einer Einwilligung (Art. 7 Abs. 3 DSGVO):** Eine erteilte Einwilligung können Sie jederzeit mit Wirkung für die Zukunft widerrufen. Die Rechtmäßigkeit der Verarbeitung bis zum Widerruf bleibt davon unberührt.

Um diese Rechte auszuüben, schreiben Sie uns an [privacy@chuk.chat](mailto:privacy@chuk.chat) oder nutzen Sie die Kontoeinstellungen in der App.

<div class="legal-box">

**Widerspruchsrecht nach Art. 21 DSGVO**

Soweit wir Ihre Daten auf Grundlage von Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse) verarbeiten, haben Sie das Recht, aus Gründen, die sich aus Ihrer besonderen Situation ergeben, jederzeit gegen diese Verarbeitung Widerspruch einzulegen. Das betrifft insbesondere die Server-Logs und Cloudflare (Abschnitt 3), die Betriebsmetriken an PostHog sowie Maßnahmen zur Sicherheit und Missbrauchserkennung. Nach einem Widerspruch verarbeiten wir die Daten nicht mehr, es sei denn, wir können zwingende schutzwürdige Gründe nachweisen, die Ihre Interessen, Rechte und Freiheiten überwiegen, oder die Verarbeitung dient der Geltendmachung, Ausübung oder Verteidigung von Rechtsansprüchen.

Verarbeiten wir Ihre Daten für Direktwerbung, können Sie dem jederzeit ohne Angabe von Gründen widersprechen. Derzeit verarbeiten wir Ihre Daten nicht für Direktwerbung.

Der Widerspruch ist formfrei. Eine E-Mail an [privacy@chuk.chat](mailto:privacy@chuk.chat) genügt.

</div>

**Beschwerde (Art. 77 DSGVO):** Sie haben das Recht, sich bei einer Aufsichtsbehörde zu beschweren. Die für uns zuständige Aufsichtsbehörde ist:<br>
Unabhängiges Landeszentrum für Datenschutz Schleswig-Holstein (ULD)<br>
Holstenstraße 98, 24103 Kiel<br>
https://www.datenschutzzentrum.de<br>
E-Mail: mail@datenschutzzentrum.de

Automatisierte Entscheidungen im Einzelfall einschließlich Profiling nach Art. 22 DSGVO finden nicht statt.

## 10. Cookies und Tracking

Unsere Website verwendet minimale Cookies für wesentliche Funktionen:

- **Authentifizierungs-Cookies:** Um Sie eingeloggt zu halten
- **Präferenz-Cookies:** Um Ihr Theme und Ihre Einstellungen zu speichern

Wir verwenden keine Werbe-Cookies oder Tracking-Skripte von Drittanbietern. Cloudflare kann zum Schutz vor Angriffen technisch notwendige Cookies setzen (siehe Abschnitt 3.2). Rechtsgrundlage für technisch notwendige Cookies ist § 25 Abs. 2 Nr. 2 TDDDG; eine Einwilligung ist dafür nicht nötig.

## 11. Drittanbieterdienste

Wir verwenden die folgenden Drittanbieterdienste:

- **OpenRouter:** KI-Modell-Routing. [Datenschutz](https://openrouter.ai/privacy) · [Zero Data Retention](https://openrouter.ai/docs/guides/features/zdr)
- **DeepInfra:** KI-Inferenz und Embeddings, direkt und über OpenRouter. [Datenschutz](https://deepinfra.com/privacy) · [Zero Data Retention](https://docs.deepinfra.com/account/data-privacy)
- **Fireworks AI:** KI-Inferenz und Embeddings. [Datenschutz](https://fireworks.ai/privacy-policy) · [Zero Data Retention](https://docs.fireworks.ai/guides/security_compliance/data_handling)
- **RunAnywhere:** KI-Inferenz. [Datenschutz](https://www.runanywhere.ai/legal/privacy) (enthält die Zero-Data-Retention-Zusage)
- **Replicate:** Bildgenerierung und -bearbeitung. [Datenschutz](https://replicate.com/privacy)
- **Brave Search:** Websuche für KI-Antworten. [Datenschutz](https://search.brave.com/help/privacy-policy)
- **Firecrawl:** Laden von Webseiten, die die KI öffnet, als Ausweichweg. [Datenschutz](https://www.firecrawl.dev/privacy-policy)
- **PostHog:** Pseudonyme Betriebsmetriken, siehe Abschnitt 4.3. [Datenschutz](https://posthog.com/privacy)
- **Groq:** Sprach-zu-Text. [Datenschutz](https://groq.com/privacy-policy/)
- **Inworld:** Text-zu-Sprache. [Datenschutz](https://www.inworld.ai/privacy-policy)
- **Cloudflare:** CDN, Schutz vor Angriffen und E-Mail-Verschleierung für die Website, siehe Abschnitt 3.2. Cloudflare, Inc., USA, DPF-zertifiziert. [Datenschutz](https://www.cloudflare.com/privacypolicy/)
- **Supabase:** Datenbank und Authentifizierung. [Datenschutz](https://supabase.com/privacy)
- **Stripe:** Zahlungsabwicklung. [Datenschutz](https://stripe.com/privacy)
- **Lexoffice:** Rechnungserstellung. [Datenschutz](https://www.lexoffice.de/datenschutz/)
- **Hetzner:** API-Server-Hosting. [Datenschutz](https://www.hetzner.com/legal/privacy-policy)

**Übermittlung in Drittländer:** Mehrere dieser Dienste (zum Beispiel OpenRouter, DeepInfra, Fireworks AI, Replicate, Groq, Firecrawl, PostHog und Cloudflare) haben ihren Sitz in den USA. Die Übermittlung an diese Anbieter erfolgt auf Grundlage des EU-US Data Privacy Framework, sofern der Anbieter zertifiziert ist, und andernfalls auf Grundlage der Standardvertragsklauseln der EU-Kommission (Art. 46 Abs. 2 lit. c DSGVO).

## 12. Datenschutz von Kindern

Unser Dienst ist nicht für Kinder unter 16 Jahren bestimmt. Wir sammeln wissentlich keine personenbezogenen Daten von Kindern unter 16 Jahren. Wenn Sie glauben, dass wir Informationen von einem Kind unter 16 Jahren gesammelt haben, kontaktieren Sie uns bitte umgehend.

Gemäß Art. 8 DSGVO müssen Nutzer in der Europäischen Union mindestens 16 Jahre alt sein, um unseren Dienst zu nutzen.

## 13. Änderungen dieser Datenschutzerklärung

Wir können diese Datenschutzerklärung von Zeit zu Zeit aktualisieren. Wir werden Sie über wesentliche Änderungen per E-Mail oder über die App informieren. Es gilt jeweils die aktuelle Fassung auf dieser Seite.

## 14. Kontakt

E-Mail: [privacy@chuk.chat](mailto:privacy@chuk.chat)
Support: [support@chuk.chat](mailto:support@chuk.chat)
