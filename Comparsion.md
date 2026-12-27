# Library Comparison

Geprüft am **29. November 2026**, ab **19:48 Uhr Europe/Berlin**. Referenz ist das veröffentlichte **Pololei 1.1.0**. Der zusätzlich gelesene Entwicklungsstand `c527547eef69c66d5ade8e6116170d02fff388ec` enthält laut Changelog danach eine Änderung an der Build-Infrastruktur; die Bibliotheks-API wird dadurch nicht erweitert.

Der Aufbau folgt Paniolos `Comparsion.md`: Besonderheiten, Detailvergleich, weitere Bibliotheken, Grenzen und Quellen. Eine filter- und durchsuchbare Fassung steht in [index.html](docs/library-comparison/index.html) ([Englisch](docs/library-comparison/feature-matrix.html)) und auf der [Website](https://www.nalukit.org/de/content/pololei/library-comparison.html). Alle **20 erfassten Alternativen** sind im [Inventar](docs/library-comparison/Bibliotheken.md) und in der [Featurematrix](docs/library-comparison/Feature-Matrix.md) aufgeführt. „Nicht belegt“ bedeutet fehlenden Nachweis in den geprüften Quellen. Daraus folgt nicht, dass eine eigene Integration unmöglich wäre.

## Was Pololei auszeichnet

Pololei verbindet IBAN/BIC-Verarbeitung mit einer gemeinsamen JVM-/GWT-Codebasis, strukturierten Fehlern und optionalen Modulen für Gläubigerkennungen und EPC-Payloads. **IBAN-Erzeugung, BBAN-Felder, unveränderliche Wertobjekte, nationale Prüfziffern und fehlende fremde Laufzeitabhängigkeiten sind jeweils auch in anderen Bibliotheken vorhanden.** Der Unterschied liegt in ihrer Kombination und im API-Vertrag. [S01](docs/library-comparison/Quellen-und-Methodik.md#s01)–[S06](docs/library-comparison/Quellen-und-Methodik.md#s06)

- **Prüfen mit abgestufter Aussage:** `parse`, `tryParse`, `isValid` und `validate`; Fehlercodes, Positionen und erwartete Längen/Zeichenklassen. Nationale Prüfungen melden `PASSED`, `FAILED`, `NOT_SUPPORTED` oder `NOT_PERFORMED`.
- **Konfiguration pro Validator:** unveränderliche `IbanValidator`-Instanzen mit `OFF`, `IF_SUPPORTED`, `REQUIRED` und eigenen Regeln. Eine Änderung wirkt auf diese Instanz; sie registriert keine globale Länderregel.
- **BBAN als fachliche Struktur:** Bank, Filiale, nationales Konto und weitere länderspezifische Felder sind gesondert zugänglich. `accountNumber()` und `field(ACCOUNT_NUMBER)` haben bewusst unterschiedliche Verträge.
- **JVM und Browser:** Kern, Creditor- und EPC-Modul können in GWT verwendet werden; GWT-RPC-Serializer sind enthalten. Für Pololei 1.1.0 wird daraus keine separate J2CL-Zusage abgeleitet.
- **Registry-Herkunft:** 89 Registry-Länder, SWIFT Release 103, erzeugte Java-Daten und ein am Hash der Quelldatei gebundener Generator.
- **Optionale Fachmodule:** EPC069-12-Payloads sowie SEPA Creditor Identifiers; kein fremdes Laufzeitpaket im Kern, Creditor- oder EPC-Modul. GWT benötigt die vom Anwender bereitgestellte GWT-Laufzeit.

Quelle: [README der geprüften Revision](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/README.md), [API 1.1.0](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/docs/api/1.1.0.md), [nationale Prüfungen](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/docs/national-checks.md).

## Pololei und die drei breitesten Kernalternativen

Die Alternativen haben verschiedene Schwerpunkte. Die Featureangaben beziehen sich auf die veröffentlichten Versionen; ergänzende Entwicklungshinweise sind ausdrücklich markiert.

| Bereich | Pololei 1.1.0 | iban4j 3.2.14-RELEASE | jbanking 4.3.0 | iban-commons 1.8.14 |
| --- | --- | --- | --- | --- |
| Java-Ziel | 21 | 11 | 8 | Kern 8; Bean-Validation-Modul 11 |
| IBAN prüfen | Land, Länge, BBAN-Maske, MOD 97 | Land, Länge, BBAN-Maske, MOD 97 | Land, BBAN-Struktur, MOD 97 | Land, Länge, BBAN-Struktur, MOD 97 |
| IBAN erzeugen | Komponenten, BBAN, Zufall, injizierbarer Zufall | Builder, BBAN-Komponenten, Zufall | Land + BBAN, `RandomIban` | Builder, `RandomIban` |
| BIC | Prüfen, Felder, Komponenten-Factory, Zufall | Prüfen und Felder | Prüfen, Felder und Zufall | Prüfen, Felder und Zufall |
| Nationale Prüfziffern | 16 Länderregeln; drei Modi | 15 registrierte Länderregeln, optional | Werden als Feld gelesen; keine nationale Rechenprüfung im geprüften IBAN-Pfad | Optionale NCD-Rechenregeln; zusätzlich Durchreichregeln, die nicht als materielle Prüfung zählen |
| Konfiguration | Pro unveränderlicher Validatorinstanz | Validatoroptionen; Länderregel-Registry global veränderbar | Wertobjekte und getrennte Dienstklassen | Globale `IbanConfig`, vor erster Verwendung festzulegen |
| Ergebnisdetails | Fehlercode, Position, Länge, erwarteter Typ, nationaler Status | Boolean, typisierte Exceptions und Formatverletzungen | Boolean bzw. fachliche Exceptions | Boolean, Optional und Fehler-Enums in Exceptions; Resultklassen sind intern |
| BBAN-Felder | Allgemeine und länderspezifische Felder | Länderabhängige Getter | Bank, Filiale, Konto, nationale Prüfziffer | Komponenten und Länder-Metadaten |
| Gläubigerkennung | Optionales Modul: prüfen, zerlegen, zusammensetzen | Nicht belegt | Prüfen, zerlegen und zusammensetzen | Nicht belegt |
| EPC/GiroCode | Optionaler Payload-Builder | `EpcQrCode`-Payload | Nicht belegt | Nicht belegt |
| GWT / GWT-RPC | Eigenes Modul und Serializer | Nicht belegt | Nicht belegt | Nicht belegt |
| Bankverzeichnis / IBAN → BIC | Nicht enthalten | Nicht enthalten | Nicht belegt | Optionales Bankdatenmodul |
| Deutsche Kontoprüfverfahren nach BLZ | Keine eingebaute DE-Regel | Keine eingebaute DE-Regel | Keine eingebaute DE-Regel | Separates `de-checkdigit`-Modul |
| Fremde Laufzeitabhängigkeiten | Keine in Kern/Creditor/EPC | Keine im Kern | Keine im Kern | Keine im Kern; Zusatzmodule separat beurteilen |
| Weitere Stärken | GWT, expliziter Unsupported-Status, Registry-Generator | Etablierte Builder-API, EPC-Payload im selben Artefakt | ISO-Länder/Währungen, Wirtschaftsräume, Geschäftskalender | Java 8/Android, Bankdaten und DE-Kontoprüfmodul |

Belege: [S01](docs/library-comparison/Quellen-und-Methodik.md#s01), [S02](docs/library-comparison/Quellen-und-Methodik.md#s02), [S03](docs/library-comparison/Quellen-und-Methodik.md#s03), [S04](docs/library-comparison/Quellen-und-Methodik.md#s04). Die Aussage „keine fremden Laufzeitabhängigkeiten“ bezieht sich auf das jeweilige Kernartefakt und umfasst weder Tests noch optionale Module oder eine komplette Anwendung.

### Praktische Unterschiede

**Gegenüber iban4j:** Internationale und nationale Prüfungen sowie EPC-Payloads sind gemeinsame Fähigkeiten. Pololei bietet zusätzlich das Creditor-Modul, GWT-RPC und den expliziten nationalen Unterstützungsstatus. iban4j erlaubt globale Registrierung eigener Länderregeln; Pololei bindet eigene Regeln an den einzelnen Validator. Eine bestehende iban4j-Integration kann mit Java 11 weiterarbeiten, während Pololei Java 21 verlangt. Vorhandene Migration ist kein Nachweis für unveränderte Feld- und Fehlersemantik. [S01](docs/library-comparison/Quellen-und-Methodik.md#s01), [S02](docs/library-comparison/Quellen-und-Methodik.md#s02)

**Gegenüber jbanking:** Gläubigerkennungen, IBAN/BIC-Wertobjekte und Zufallsgeneratoren sind gemeinsame Fähigkeiten. jbanking bietet darüber hinaus Währungen, Länderklassifikation und Geschäftskalender. Sein `getNationalCheckDigit()` liefert einen Ausschnitt; die IBAN-Validierung kontrolliert in den geprüften Releasequellen die Struktur und die internationale Prüfziffer, nicht den nationalen Algorithmus. [S03](docs/library-comparison/Quellen-und-Methodik.md#s03)

**Gegenüber iban-commons:** Bankdaten und deutsche Kontoprüfverfahren sind konkrete zusätzliche Angebote. Die Releasequelle nutzt eine globale Konfiguration; verschiedene nationale Prüfmodi innerhalb desselben Prozesses sind damit anders organisiert als bei Pololei. Die README-Angabe zu „43“ NCD-Ländercodes ist kein direkt vergleichbares Maß geprüfter Algorithmen: Die Releasequelle enthält auch elf Durchreichzuordnungen. Entwicklungshinweise für 1.8.15 betreffen unter anderem nationale Algorithmen und Generatoren; diese Korrekturen werden hier nicht dem veröffentlichten 1.8.14 zugeschrieben. [S04](docs/library-comparison/Quellen-und-Methodik.md#s04)

Eine bloße Länderanzahl ist kein Qualitätsranking. Pololeis 89 Registry-Einträge stehen anderen Zählweisen mit abhängigen Gebieten, alternativen Präfixen oder experimentellen Formaten gegenüber. Der tatsächliche Länder- und Regelbedarf ist entscheidend.

## Weitere Bibliotheken und Werkzeuge

| Projekt | Überschneidung | Zusätzlicher Nutzen oder Grenze |
| --- | --- | --- |
| java-iban | IBAN-Werttyp, MOD 97, Komposition, Bank-/Filialauszug | Java 8/Android; prüft laut Design ausdrücklich keine nationale BBAN-Zeichenmaske und keine nationalen Prüfziffern. [S05](docs/library-comparison/Quellen-und-Methodik.md#s05) |
| iban4g | IBAN/BIC, Builder, Zufall, GWT/J2CL | Vorgänger von Pololei; bestehende GWT-/J2CL-Integration. README empfiehlt Pololei für neue Projekte. [S06](docs/library-comparison/Quellen-und-Methodik.md#s06) |
| Prowide Core | IBAN/BIC, BBAN-Konfiguration, strukturierte Validierungsresultate | SWIFT-FIN-Nachrichten als deutlich größerer Schwerpunkt; Konstruktion eines IBAN-Objekts allein ersetzt dessen Validierung nicht. [S07](docs/library-comparison/Quellen-und-Methodik.md#s07) |
| Apache Commons Validator | IBAN-Länge, Länderregex, MOD 97; Prüfzifferberechnung separat | Geeignet für Stringvalidierung; kein vollständiges Banking-Wertmodell. [S08](docs/library-comparison/Quellen-und-Methodik.md#s08) |
| Hibernate Validator | `@IBAN` in Bean Validation | Geprüfter Release prüft Land/Länge und MOD 97; keine länderspezifische BBAN-Maske. [S09](docs/library-comparison/Quellen-und-Methodik.md#s09) |
| bank-account-validator | IBAN/BIC-Annotationen | Prüfmodi und Bankdienste für DACH; Bankbekanntheit ist keine Prüfung der Kontenexistenz. [S10](docs/library-comparison/Quellen-und-Methodik.md#s10) |
| easyKonto Lokal | IBAN und nationale Kontoprüfungen | Kommerzielle lokale Java-Bibliothek mit Bankdaten und BIC-Auflösung; Herstellerangaben, kein eigener Binärtest. [S11](docs/library-comparison/Quellen-und-Methodik.md#s11) |
| HBCI4Java | IBAN-Hilfen, Bankdaten, deutsche Kontoprüfung | FinTS, TAN und Zahlungsaufträge; größerer Integrationsumfang. [S12](docs/library-comparison/Quellen-und-Methodik.md#s12) |
| bank4j | IBAN/BIC-Validierung | Baut auf iban4j auf und erzeugt ISO-20022-`pain.001`-Überweisungen. [S13](docs/library-comparison/Quellen-und-Methodik.md#s13) |
| jSEPA | IBAN-Validierung im Zahlungsmodell | SEPA-Überweisungs- und Lastschrift-XML; nutzt Commons Validator. [S14](docs/library-comparison/Quellen-und-Methodik.md#s14) |
| epc-qr | EPC/GiroCode | Erzeugt auch Bilder über ZXing; ersetzt kein umfassendes IBAN/BIC-Modell. [S15](docs/library-comparison/Quellen-und-Methodik.md#s15) |
| qrsct | EPC/GiroCode-Payload | Kleiner Payload-Spezialist; Beispiel rendert mit externer QR-Bibliothek, letzter geprüfter Commit 2018. [S16](docs/library-comparison/Quellen-und-Methodik.md#s16) |
| Swiss QR Bill | Zahlungs-QR und IBAN-Prüfung im Rechnungskontext | Schweizer QR-Rechnung mit PDF/SVG/PNG und Decoder; anderer Standard als EPC069-12. [S17](docs/library-comparison/Quellen-und-Methodik.md#s17) |
| jDTAUS ISO-13616 | IBAN-Parsing, Prüfziffern, Formate, BBAN-Komposition | Öffentliches Release mit Registry-Stand 78 von 2017; Datenstand vor Einsatz aktualisieren. [S18](docs/library-comparison/Quellen-und-Methodik.md#s18) |
| iban-validator | Kleiner IBAN-Validator mit SPI | Standardkonfiguration ist nur eine grundlegende Formatprüfung; weitergehende Prüfungen explizit konfigurieren. [S19](docs/library-comparison/Quellen-und-Methodik.md#s19) |
| iban-api-java | IBAN-Erzeugung/-Prüfung, historische deutsche Bankregeln | Dokumentierte Bankdaten von Juni 2014; kein aktueller Ersatz ohne Datenpflege. [S20](docs/library-comparison/Quellen-und-Methodik.md#s20) |
| iban5j | Fork mit IBAN/BIC und Builder | Letzter geprüfter Commit 2019; kein aktueller Funktionsvorsprung gegenüber upstream belegt. [S21](docs/library-comparison/Quellen-und-Methodik.md#s21) |

## Grenzen von Pololei, die für die Auswahl zählen

- **Java 21** und bei GWT die dokumentierte GWT-2.13-Basis; ältere JVMs benötigen eine andere Bibliothek oder eine getrennte Laufzeit.
- **Keine Bankverzeichnisse:** Ein formal gültiger IBAN/BIC weist weder eine aktive Bank noch ein existierendes Konto oder dessen Inhaber nach.
- **Keine allgemeine deutsche Kontoprüfung:** Es gibt keine eingebaute Auswahl der Bundesbank-Verfahren anhand der BLZ. Eigene `NationalCheck`-Regeln müssen selbst entwickelt und gepflegt werden.
- **Begrenzte nationale Regeln:** 16 eingebaute Länder, keine pauschale niederländische Elfproef; Sonderfälle können ausdrücklich `NOT_SUPPORTED` liefern.
- **Begrenzte Creditor-Nationalformate:** Allgemeine Struktur und MOD 97 für SEPA-Länder; spezielle nationale Längenprüfung ist für Deutschland dokumentiert. Formale Erzeugung ist keine behördliche Vergabe.
- **EPC-Payload statt QR-Bild:** Für PNG/SVG/PDF ist eine externe QR-/Ausgabebibliothek erforderlich. Schweizer QR-Rechnungen sind nicht enthalten.
- **Kein Zahlungsverkehrs-Framework:** Keine `pain.001`-/`pain.008`-Erzeugung, keine FinTS-/EBICS-Anbindung, keine Geschäftskalender oder Kontoinhaberprüfung.
- **Keine fertigen Bean-Validation-Annotationen** im dokumentierten Modulangebot. Eine eigene Adapterintegration ist möglich.

Belege: [S01](docs/library-comparison/Quellen-und-Methodik.md#s01). Das Vorhandensein einer Möglichkeit zur Erweiterung wird nicht mit einer bereits enthaltenen Funktion gleichgesetzt.

## Auswahl nach Einsatzfall

| Bedarf | Passende Vorauswahl |
| --- | --- |
| Gemeinsame Java-/GWT-Logik, Creditor und EPC | Pololei; bestehende iban4g-Projekte anhand des Migrationsleitfadens beurteilen. |
| Bestehende Java-11-Anwendung mit iban4j-Buildern | iban4j weiter prüfen; Java- und API-Migration zu Pololei gesondert kalkulieren. |
| Java 8/Android und Bankdaten bzw. deutsche Kontoprüfung | iban-commons mit den benötigten Zusatzmodulen; Release- und Konfigurationsgrenzen beachten. |
| Geschäftskalender, Währungen und Gläubigerkennungen | jbanking. |
| Kleiner IBAN-Domänentyp ohne nationale Maskenprüfung | java-iban. |
| Einfache IBAN-Formularprüfung in bestehendem Framework | Commons Validator, Hibernate Validator oder bank-account-validator, je nach benötigter Prüftiefe. |
| SWIFT-FIN-Nachrichten | Prowide Core. |
| Bankdaten und nationale Kontoprüfung mit kommerzieller Pflege | easyKonto Lokal; konkreten Lizenz- und Datenumfang prüfen. |
| SEPA-Zahlungsdateien | bank4j bzw. jSEPA; bei direktem FinTS-Zugriff HBCI4Java. |
| EPC mit Bildausgabe | epc-qr; für reine Payloads auch Pololei, iban4j oder qrsct. |
| Schweizer QR-Rechnungen | Swiss QR Bill. |

Dies ist eine quellenbasierte Auswahlhilfe. Geschwindigkeit, Speicherverbrauch, vollständige Länder-Konformität und Verfügbarkeit realer Konten wurden in diesem Vergleich nicht gemessen.

## Quellen und Prüfung

Die [vollständige Quellenliste](docs/library-comparison/Quellen-und-Methodik.md) enthält feste GitHub-Revisionen und direkte Links auf veröffentlichte Maven-Artefakte. Für die maßgeblichen Kernbibliotheken wurden zusätzlich die Release-Quellarchive gelesen. Entwicklungs-POMs werden nicht als Nachweis eines Releases verwendet.

Vorhandene Pololei-Funktionsprüfungen vom selben Tag gehören zu einem anderen Auftrag und einer anderen Ausgangsrevision. Ihre Messzahlen werden hier nicht wiederholt. Ein fairer neuer Lauf müsste identische Eingaben, Normalisierung, Länderlisten, nationale Prüfmodi und Generatorbedingungen festlegen.

