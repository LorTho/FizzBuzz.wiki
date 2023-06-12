# HTTP-JSON-Postman

## HTTP (Hypertext Transfer Protocol)

HTTP ist ein protokollbasiertes Kommunikationsprotokoll, das zur Übertragung von Daten über das Internet verwendet wird. Es bildet die Grundlage für den Austausch von Informationen zwischen Webbrowsern und Webservern.

### Funktionsweise

HTTP basiert auf dem Client-Server-Modell, bei dem der Webbrowser (Client) eine Anfrage an den Webserver sendet, und der Webserver antwortet mit den angeforderten Daten. Die Kommunikation zwischen Client und Server erfolgt über Textnachrichten, die in einem bestimmten Format strukturiert sind.

### Anfragen und Antworten

HTTP verwendet zwei Haupttypen von Nachrichten: Anfragen (requests) und Antworten (responses). Eine HTTP-Anfrage besteht aus einer Anfragezeile, optionalen Header-Feldern und einem Nachrichtenrumpf (Body), der bei einigen Anfragen wie POST enthalten sein kann. Eine HTTP-Antwort besteht aus einer Statuszeile, optionalen Header-Feldern und einem Nachrichtenrumpf, der die angeforderten Daten enthält.

Beispiel einer HTTP-Anfrage:

```http
GET /index.html HTTP/1.1
Host: www.example.com
```

Beispiel einer HTTP-Antwort:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<!DOCTYPE html>
<html>
<head>
  <title>neue Fische</title>
</head>
<body>
  <h1>Hier könnte Ihr Inhalt stehen!</h1>
</body>
</html>
```

### Statuswerte

Bei jedem Response wir ebenfalls ein Status-Code mitgegeben. 

`200` : ok.                  -> Seite hat ohne Probleme geantwortet.

`405` : Method not allowed.  -> z.B der Server bearbeitet keine POST-Request.

[Informational responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses) (100 – 199)

[Successful responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#successful_responses) (200 – 299)

[Redirection messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages) (300 – 399)

[Client error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#client_error_responses) (400 – 499)

[Server error responses](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses) (500 – 599)

Nachschlagewerk: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses

mit Katzen:      https://http.cat

### Zustandslosigkeit

HTTP ist zustandslos, was bedeutet, dass jede Anfrage und Antwort unabhängig voneinander ist und keine Informationen über vorherige Anfragen oder Zustände enthält. Um dennoch Zustände zu verwalten, können Mechanismen wie Cookies verwendet werden, um Daten zwischen Client und Server zu speichern.

### Verwendung

HTTP wird hauptsächlich für den Abruf von Webseiten, das Hochladen von Dateien, den Aufruf von Web-APIs und den Austausch von Daten zwischen Client und Server verwendet. Es bildet die Grundlage für das World Wide Web und ermöglicht die Darstellung von Hypertextdokumenten über Webbrowser.

### Vorteile

- Einfache Handhabung von Anfragen und Antworten im Textformat.
- Weit verbreitet und gut unterstützt in verschiedenen Programmiersprachen und Frameworks.
- Plattformunabhängigkeit: HTTP kann über verschiedene Betriebssysteme und Geräte hinweg eingesetzt werden.
- Unterstützung von verschlüsselten Verbindungen mit HTTPS für sichere Kommunikation.

### Einschränkungen

- HTTP bietet keine integrierte Verschlüsselung oder Sicherheit für übertragene Daten.
- Zustandslosigkeit kann zusätzliche Mechanismen erfordern, um Zustände zu verwalten.
- HTTP kann ineffizient sein, wenn viele separate Anfragen für Ressourcen erforderlich sind.

Insgesamt ist HTTP ein grundlegendes Protokoll für den Datenaustausch im Internet. Es ermöglicht die Kommunikation zwischen Webbrowsern und Webservern und bildet die Grundlage für das World Wide Web. Mit der Einführung von HTTPS und anderen Erweiterungen hat sich HTTP weiterentwickelt, um sicherere und leistungsfähigere Kommunikation zu ermöglichen.




Um Daten zu transportieren verwenden wir:

## JSON (JavaScript Object Notation)

JSON ist ein textbasiertes Datenformat, das häufig für den Austausch von strukturierten Informationen zwischen einer Datenquelle und einem Empfänger verwendet wird. Es wurde ursprünglich als Teil der JavaScript-Sprache entwickelt, ist aber mittlerweile in vielen anderen Programmiersprachen weit verbreitet.

### Struktur

JSON basiert auf einem einfachen und leicht verständlichen Format. Es besteht aus einer Kombination von Schlüssel-Wert-Paaren, die in geschweiften Klammern `{}` gruppiert sind. Jeder Schlüssel wird durch einen Doppelpunkt `:` vom dazugehörigen Wert getrennt. Die einzelnen Schlüssel-Wert-Paare werden durch Kommas `,` voneinander abgegrenzt.

Beispiele:

```json
{
  "productId": "1234"
  "name": "Banana"
}
```

```json
{
  "id": "OrderFromTim",
  "orderProducts": [
       {
          "id": "1",
          "name": "Banana"
       },
       {
          "id": "2",
          "name": "Apple"
        }
        ]
}
```
### Wertetypen

Die Werte in einem JSON-String können verschiedene Typen haben, darunter:

- Strings: Textuelle Daten, die in Anführungszeichen `"..."` eingeschlossen sind.
- Zahlen: Ganzzahlen oder Fließkommazahlen.
- Booleans: Entweder `true` oder `false`.
- Arrays: Eine geordnete Sammlung von Werten, die in eckigen Klammern `[]` eingeschlossen sind und durch Kommas getrennt werden.
- Objekte: Eine Sammlung von Schlüssel-Wert-Paaren, die in geschweiften Klammern `{}` eingeschlossen sind.

### Verwendung

JSON wird in vielen Bereichen eingesetzt, insbesondere in der Webentwicklung. Es wird häufig verwendet, um Daten zwischen einem Webserver und einem Webbrowser auszutauschen. JSON eignet sich auch gut für die Speicherung und Übertragung von Konfigurationsdaten, API-Antworten, Datenbankinhalten und vielem mehr.

### Vorteile

- Einfache Lesbarkeit und Schreibbarkeit für Menschen.
- Plattformunabhängigkeit: JSON wird von den meisten modernen Programmiersprachen unterstützt.
- Gute Unterstützung für komplexe Datenstrukturen wie verschachtelte Objekte und Arrays.
- Kompaktheit: JSON-Dokumente sind oft kleiner als ihre XML-Äquivalente.

### Einschränkungen

- JSON unterstützt keine Kommentare.
- Es können keine Funktionen oder speziellen Datentypen definiert werden.
- JSON ist ein textbasiertes Format, was zu einer gewissen Dateigrößenzunahme im Vergleich zu binären Formaten führen kann.

Insgesamt ist JSON eine weit verbreitete und nützliche Möglichkeit, Daten zwischen verschiedenen Systemen auszutauschen und zu speichern. Es ist einfach zu verwenden und gut lesbar, was zu seiner Beliebtheit beigetragen hat.


## Postman

Postman ist eine beliebte API-Entwicklungsumgebung und ein Kollaborationstool, das Entwicklern dabei hilft, APIs zu testen, zu dokumentieren und zu verwalten. Es bietet eine benutzerfreundliche Oberfläche, mit der HTTP-Anfragen gesendet und die entsprechenden Antworten empfangen werden können.

### Hauptfunktionen

- **Senden von HTTP-Anfragen**: Postman ermöglicht das Erstellen und Senden von HTTP-Anfragen wie GET, POST, PUT, DELETE und andere. Entwickler können Parameter, Header, Authentifizierungsinformationen und Anfragekörper bequem konfigurieren.

- **API-Dokumentation**: Mit Postman können Entwickler ihre APIs dokumentieren, indem sie Anfragen, Antworten, Parameter, Beispiele und andere relevante Informationen erfassen. Dies erleichtert anderen Entwicklern das Verständnis und die Nutzung der API.

- **Tests und Automatisierung**: Postman bietet eine integrierte Testfunktionalität, mit der Entwickler automatisierte Tests für ihre APIs erstellen können. Tests können verwendet werden, um die Funktionalität, Leistung und Sicherheit der API zu überprüfen.

- **Arbeitsbereiche und Zusammenarbeit**: Postman ermöglicht die Zusammenarbeit in Teams, indem es Arbeitsbereiche bereitstellt, in denen mehrere Entwickler gleichzeitig an APIs arbeiten können. Teammitglieder können Anfragen, Tests, Dokumentation und andere Ressourcen teilen und synchronisieren.

- **Monitoring und Analysen**: Postman bietet Funktionen zur Überwachung und Analyse von APIs, einschließlich der Erfassung von Metriken wie Antwortzeit, Fehlerquoten und Durchsatz. Diese Informationen helfen Entwicklern dabei, die Leistung und Verfügbarkeit ihrer APIs zu überwachen.

### Verwendung

Postman wird von Entwicklern auf der ganzen Welt eingesetzt, um den Entwicklungsprozess von APIs zu vereinfachen. Es eignet sich für die Entwicklung von RESTful APIs, Webdiensten, Microservices und anderen HTTP-basierten Schnittstellen. Postman unterstützt verschiedene Authentifizierungsmethoden, wie z. B. OAuth 2.0, und ermöglicht auch die Integration mit Versionskontrollsystemen wie Git.

### Vorteile

- Benutzerfreundliche Oberfläche und einfache Konfiguration von HTTP-Anfragen.
- Unterstützung für verschiedene Anfragemethoden, Authentifizierungsschemata und Datenformate (z. B. JSON, XML).
- Einfache Erstellung und Verwaltung von API-Dokumentation.
- Integrierte Testfunktionalität und Automatisierungsmöglichkeiten.
- Teamarbeit und Zusammenarbeit durch gemeinsame Arbeitsbereiche.
- Überwachung und Analysen zur Leistungsüberwachung.

### Einschränkungen

- Postman ist hauptsächlich auf die Interaktion mit HTTP-basierten APIs ausgerichtet und bietet möglicherweise weniger Unterstützung für andere Protokolle.
- Einige fortgeschrittene Funktionen erfordern möglicherweise eine kostenpflichtige Version von Postman.

Insgesamt ist Postman ein leistungsstarkes Werkzeug für Entwickler, das den Prozess des Testens, Dokumentierens und Verwaltens von APIs erleichtert.

## Beispiel
![Screenshot 2023-06-12 at 13 56 13](https://github.com/LorTho/FizzBuzz/assets/134836725/eb793f6f-7eb4-4467-8b65-b4b69f5a9184)

