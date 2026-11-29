# Inventar vergleichbarer Java-Bibliotheken

Stand: **29.11.2026, ab 19:48 Uhr Europe/Berlin**. **20 Alternativen und Pololei als Referenz.** „Verfügbar“ bedeutet: öffentlich auffindbares Maven-Artefakt, öffentlicher Quellcode oder ein dokumentiertes kommerzielles Java-Angebot. Es bedeutet keine Zusage aktiver Wartung.

Releaseversionen stammen aus den gesicherten Maven-Metadaten. Ein Entwicklungs-POM mit `SNAPSHOT` überschreibt diese Angabe nicht. Java-Angaben sind deklarierte Ziel-/Mindestversionen; transitive Abhängigkeiten und die konkrete Anwendung sind zusätzlich zu berücksichtigen. Lizenzen sind die Projekt-/Artefaktangaben, keine vollständige Bewertung aller Daten- und Transitivlizenzen.

## Referenz

| Bibliothek | Release / Koordinaten | Java / Lizenz | Umfang und Nachweis |
| --- | --- | --- | --- |
| Pololei | `1.1.0`; `io.github.nalukit:pololei`, `pololei-gwt`, `pololei-creditor`, `pololei-epc` | 21; Apache-2.0 | IBAN/BIC, BBAN-Felder, 16 nationale Regeln, GWT, CI und EPC-Payloads. [S01](Quellen-und-Methodik.md#s01) |

## Nahe Alternativen: sechs Projekte

| Nr. | Bibliothek | Veröffentlicht / Bezug | Java / Lizenz | Überschneidung und zusätzlicher Schwerpunkt |
| --- | --- | --- | --- | --- |
| 1 | iban4j | `3.2.14-RELEASE`; `org.iban4j:iban4j` | 11; Apache-2.0 | IBAN/BIC, Builder, Zufall, Felder, optionale nationale Regeln, EPC. Release und master haben trotz gleicher POM-Versionsnummer unterschiedliche Quellen. [S02](Quellen-und-Methodik.md#s02) |
| 2 | jbanking | `4.3.0`; `fr.marcwrobel:jbanking` | 8; Apache-2.0 | IBAN/BIC/CI, BBAN-Felder, Zufall; zusätzlich Geschäftskalender, Länder und Währungen. Nationale Prüfziffer als Feld vorhanden, keine entsprechende Rechenprüfung. [S03](Quellen-und-Methodik.md#s03) |
| 3 | iban-commons | `1.8.14`; `de.speedbanking:iban-commons` | Kern 8; Apache-2.0 | IBAN/BIC, Builder/Zufall, BBAN-Komponenten, NCD, Fehler-Enums in Exceptions. Zusatzmodule `iban-commons-bankdata`, `iban-commons-de-checkdigit`, `iban-commons-validation` ebenfalls 1.8.14; Validation-Modul Java 11. [S04](Quellen-und-Methodik.md#s04) |
| 4 | java-iban / Garvelink | `1.17.0`; `nl.garvelink.oss:iban` | 8; Apache-2.0 | Unveränderlicher IBAN-Werttyp, Länge/MOD 97, Komposition und Bank-/Filialauszug; nationale BBAN-Maske bewusst nicht geprüft. README bezeichnet das Projekt als Maintenance Mode. [S05](Quellen-und-Methodik.md#s05) |
| 5 | iban4g | `3.0.0`; `io.github.nalukit:iban4g` | 11; Apache-2.0 | IBAN/BIC, Builder, Zufall, GWT/J2CL. Pololei-Vorgänger. Alter Namensraum `com.github.nalukit:iban4g` endet bei 2.3.0 und ist kein zweites aktuelles Projekt. [S06](Quellen-und-Methodik.md#s06) |
| 6 | Prowide Core | `SRU2025-10.3.20`; `com.prowidesoftware:pw-swift-core` | Projektbuild zielt auf 11; Apache-2.0 | IBAN/BIC-Wertklassen, Validierung und konfigurierbare BBAN-Strukturen; Hauptzweck SWIFT-FIN-Nachrichten. Das offene Core-Angebot wird von kommerziellen Prowide-Produkten getrennt. [S07](Quellen-und-Methodik.md#s07) |

## Validatoren und Frameworkintegration: drei Projekte

| Nr. | Bibliothek | Veröffentlicht / Bezug | Java / Lizenz | Einordnung |
| --- | --- | --- | --- | --- |
| 7 | Apache Commons Validator | `1.11.0`; `commons-validator:commons-validator` | 8; Apache-2.0 | IBAN-Länderregex und MOD 97; `IBANCheckDigit` zur Berechnung. Breite allgemeine Validierungsbibliothek mit weiteren Laufzeitabhängigkeiten. [S08](Quellen-und-Methodik.md#s08) |
| 8 | Hibernate Validator | `9.2.0.Final`; `org.hibernate.validator:hibernate-validator` | 17 für die geprüfte aktuelle Projektlinie; Apache-2.0 | `org.hibernate.validator.constraints.IBAN`; Länder-/Längenprüfung und MOD 97, keine detaillierte nationale BBAN-Maske. `null` erfüllt `@IBAN`; Pflichtfeld separat mit `@NotNull` absichern. [S09](Quellen-und-Methodik.md#s09) |
| 9 | bank-account-validator | `0.9.0`; `de.schegge:bank-account-validator` | 21; Apache-2.0 | Jakarta-IBAN/BIC-Annotationen; lenient/pragmatic/strict, DACH-Bankdaten und ServiceLoader-Erweiterung. Die ältere 0.5.0-Linie ohne Jakarta erhält laut README keine Bankdatenpflege. [S10](Quellen-und-Methodik.md#s10) |

## Spezialisten und angrenzende Bibliotheken: sieben Projekte

| Nr. | Bibliothek | Veröffentlicht / Bezug | Java / Lizenz | Einordnung |
| --- | --- | --- | --- | --- |
| 10 | easyKonto Lokal | Herstellerrepository; `de.easykonto:api` + `de.easykonto:lib`, dokumentierte Linie 3.x; kein öffentlich verifizierter exakter Release | 11; kommerziell | Lokale IBAN-/Kontoprüfung und Bankdaten; Lizenzschlüssel erforderlich. Herstellerangebot geprüft, kein kostenpflichtiger Zugang eingerichtet. [S11](Quellen-und-Methodik.md#s11) |
| 11 | HBCI4Java | `4.1.17`; `com.github.hbci4j:hbci4j-core` | geprüfter Projektbuild 17; LGPL-2.1 | FinTS-/TAN-/SEPA-Framework, IBAN-Hilfen, Bankdaten und deutsche Kontoprüfverfahren. Die Funktionen gehen deutlich über einen kleinen Validator hinaus. [S12](Quellen-und-Methodik.md#s12) |
| 12 | bank4j | `4.1.0`; `io.inisos.bank4j:bank4j` | 11; MIT | `pain.001`-Überweisungsdateien, IBAN/BIC-Annotationen; Validierung auf Basis von iban4j. [S13](Quellen-und-Methodik.md#s13) |
| 13 | jSEPA | `1.0.1`; `org.openknowledgehub:jsepa` | 17; MIT | SEPA-Lastschrift-/Überweisungs-XML, IBAN-Validierung über Commons Validator. Creditor-ID im Zahlungsmodell ist kein Nachweis vollständiger CI-Validierung. [S14](Quellen-und-Methodik.md#s14) |
| 14 | epc-qr | `1.1.3`; `de.muehlencord.epcqr:epc-qr` | 17; Apache-2.0 | EPC/GiroCode-Builder und Bildausgabe mit ZXing; kein allgemeiner Ersatz für Pololeis Kern. [S15](Quellen-und-Methodik.md#s15) |
| 15 | qrsct | `1.1.5`; `de.deltatree.tools:qrsct` | Mindestlaufzeit hier nicht abschließend belegt; Apache-2.0 | EPC/SCT-Payload, externe Bildausgabe im Beispiel. Geprüfter letzter Commit 03.06.2018. [S16](Quellen-und-Methodik.md#s16) |
| 16 | Swiss QR Bill | `3.4.0`; `net.codecrete.qrbill:qrbill-generator` | 8 laut Release-POM; MIT | Schweizer QR-Rechnungen, Parsing, Validierung, PDF/SVG/PNG. Schweizer Zahlungsreferenzen und QR-IBAN sind nicht SEPA Creditor Identifier bzw. EPC-GiroCode. [S17](Quellen-und-Methodik.md#s17) |

## Ältere und eingeschränkte Alternativen: vier Projekte

| Nr. | Bibliothek | Bezug / letzter nachgewiesener Stand | Java / Lizenz | Einschränkung |
| --- | --- | --- | --- | --- |
| 17 | jDTAUS ISO-13616 | `2007.78`; `org.jdtaus:ISO-13616`; Maven-Metadaten aktualisiert am 03.09.2017 | Ziel 5 laut POM; ISC laut Quellarchiv | IBAN-Klasse, Formate, Prüfziffern, Bank-/Filialfelder und Komposition. Release dokumentiert Registry 78 vom August 2017. Originalwebsite war beim Abruf nicht erreichbar; Maven-Quellartefakt verfügbar. [S18](Quellen-und-Methodik.md#s18) |
| 18 | iban-validator / jakaarl | `1.0.0`; `io.github.jakaarl:iban-validator`; letzter geprüfter Commit 15.06.2017 | 6; LGPL, genaue Variante anhand des Lizenztexts prüfen | Nur Basisformat standardmäßig; zusätzliche Checks per SPI. Vorgänger `fi.kapsi.killnine:iban-validator:0.1.1` ist derselben Projektfamilie zugeordnet. [S19](Quellen-und-Methodik.md#s19) |
| 19 | iban-api-java | öffentlicher Quellstand `e291377`; POM `1.0.6-RELEASE`; kein Central-Release hier bestätigt | README nennt Java-6-Kompatibilität; Apache-Lizenztext in README | Historische deutsche IBAN-Regeln und BIC-Ableitung; Bankdaten Juni 2014. Quellverfügbarkeit wird nicht mit aktueller Datenpflege gleichgesetzt. [S20](Quellen-und-Methodik.md#s20) |
| 20 | iban5j | öffentlicher Fork `8536aa9`; README nennt JitPack `iban5j-1.0.0`; kein Central-Release hier bestätigt | Mindestlaufzeit nicht abschließend geprüft; Apache-2.0 | Letzter geprüfter Commit 23.04.2019. README behauptet ruhendes iban4j seit 2018; diese historische Aussage ist durch dessen aktuelle Commits überholt. [S21](Quellen-und-Methodik.md#s21) |

## Nicht als eigenständige vergleichbare Java-Bibliotheken gezählt

- **Reine Forks und Umverpackungen:** nicht jeder unveränderte iban4j-Fork ist ein eigenes Produkt. iban4g und der öffentlich als iban5j angebotene Fork sind wegen ihres abweichenden Einsatz-/Distributionsprofils ausdrücklich enthalten.
- **Andere Sprachen:** IBANtools/ibankit-js sind JavaScript/TypeScript; schwifty und python-stdnum Python; sepa_king/sepa_rator Ruby. Ein JavaScript-Paket unter einer Maven-`org.mvnpm`-Koordinate wird dadurch keine native Java-Bibliothek.
- **Kotlin-Spezialisten:** Kiban ist JVM-verwandt, aber keine in diesem Inventar untersuchte Java-API; keine Funktionalitätsgleichheit aus der JVM-Lauffähigkeit abgeleitet.
- **Allgemeine Generatoren:** Faker-/Datafaker-Angebote und generische QR-Encoder bilden Teilfunktionen ab; sie sind kein vollständiger Ersatz für die hier untersuchte Prüfung und Datenmodellierung.
- **Remote-API-Clients, Anwendungen und Übungen:** Open-Banking-SDKs, einzelne Prüfsnippets und Bank-Demoanwendungen erfüllen den gewählten Bibliotheksumfang nicht.
- **SIX IBAN-Tool:** Java-JAR als spezialisiertes Schweizer Werkzeug ist ein Recherchehinweis; keine geprüfte austauschbare Bibliotheks-API und daher kein zusätzlicher Matrixeintrag.

Der Abgleich bewertet den nachgewiesenen Umfang. Er ist weder eine Wartungszusage noch eine Rangliste nach Downloads, Sternen oder Marketingzahlen.

