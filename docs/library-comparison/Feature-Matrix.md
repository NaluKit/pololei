# Featurematrix: Pololei und 20 Java-Alternativen

Stand: **29.11.2026**. Referenz: **Pololei 1.1.0**. Versionen, Lizenz und Java-Basis stehen im [Inventar](Bibliotheken.md), Belege hinter den Quellenkennungen.

**Legende:** **J** = im geprüften Umfang vorhanden; **T** = teilweise, eingeschränkt oder über eine Fremdbibliothek; **O** = separates optionales Modul; **NB** = anhand der geprüften Quellen nicht hinreichend belegt; **—** = außerhalb des dokumentierten Angebots. Ein J belegt eine Funktion, keine vollständige Fehlerfreiheit oder Normkonformität. Auch ein umfangreicheres Framework ist kein austauschbarer Ersatz für jede Pololei-API.

## 1. Kernfunktionen

„IBAN prüfen“ steht für mehr als eine allgemeine Zeichenregex; Einschränkungen sind gekennzeichnet. „Erzeugen“ meint fachliche Komposition aus Land/BBAN oder Komponenten, nicht das bloße Anlegen eines Objekts aus einem fertigen String. „Felder“ kann bei T nur einen Teil der BBAN-Bestandteile bedeuten.

| Bibliothek / Quelle | IBAN prüfen | Nationale BBAN-Maske | IBAN erzeugen | Zufalls-IBAN | BIC prüfen / Felder | BBAN-Felder |
| --- | --- | --- | --- | --- | --- | --- |
| Pololei [S01](Quellen-und-Methodik.md#s01) | J | J | J | J | J | J |
| iban4j [S02](Quellen-und-Methodik.md#s02) | J | J | J | J | J | J |
| jbanking [S03](Quellen-und-Methodik.md#s03) | J | J | J | J | J | J |
| iban-commons [S04](Quellen-und-Methodik.md#s04) | J | J | J | J | J | J |
| java-iban [S05](Quellen-und-Methodik.md#s05) | J: Länge/MOD 97 | —: bewusst nicht geprüft | J: Land + BBAN | — | — | T: Bank/Filiale |
| iban4g [S06](Quellen-und-Methodik.md#s06) | J | J | J | J | J | J |
| Prowide Core [S07](Quellen-und-Methodik.md#s07) | J: Validierung aufrufen | J: BBAN-Konfiguration | NB | NB | J | T: generische IBAN-/BBAN-Teile |
| Commons Validator [S08](Quellen-und-Methodik.md#s08) | J | J: Länderregex | T: Prüfziffer berechenbar | — | — | — |
| Hibernate Validator [S09](Quellen-und-Methodik.md#s09) | J: Länge/MOD 97 | — | — | — | — | — |
| bank-account-validator [S10](Quellen-und-Methodik.md#s10) | J: modusabhängig | T: Länge/Bankkennung | — | — | J | T: intern für Bankprüfung |
| easyKonto Lokal [S11](Quellen-und-Methodik.md#s11) | J laut Hersteller | J laut Hersteller | T: deutsche Konten | NB | T: BIC-Auflösung | T: Bank/Kontoprüfung |
| HBCI4Java [S12](Quellen-und-Methodik.md#s12) | T: IBAN-Prüfsummenhilfe | NB: keine vollständige Registry-Prüfung nachgewiesen | NB | — | T: Bank-/Kontomodell | T |
| bank4j [S13](Quellen-und-Methodik.md#s13) | T: über iban4j | T: über iban4j | —: erzeugt Zahlungs-XML | — | T: über iban4j | — |
| jSEPA [S14](Quellen-und-Methodik.md#s14) | T: über Commons Validator | T: über Commons Validator | —: erzeugt Zahlungs-XML | — | NB: BIC-Feld allein reicht nicht | — |
| epc-qr [S15](Quellen-und-Methodik.md#s15) | NB: keine allgemeine IBAN-Prüfung belegt | NB | — | — | NB | — |
| qrsct [S16](Quellen-und-Methodik.md#s16) | NB: Payload-Feld allein reicht nicht | NB | — | — | NB | — |
| Swiss QR Bill [S17](Quellen-und-Methodik.md#s17) | T: QR-Rechnungskontext | T: CH/LI und QR-IBAN-Kontext | — | — | — | T: QR-IID-Kontext |
| jDTAUS ISO-13616 [S18](Quellen-und-Methodik.md#s18) | J: alter Registry-Stand | J: historische Strukturen | J: Land + BBAN | — | — | T: Bank/Filiale |
| iban-validator [S19](Quellen-und-Methodik.md#s19) | T: Basisformat; weitere Checks per SPI | NB | — | — | — | T: IBAN-Teile |
| iban-api-java [S20](Quellen-und-Methodik.md#s20) | J: historischer Stand | T: historische Länderformate | J | NB | T: deutsche BIC-Ableitung | T |
| iban5j [S21](Quellen-und-Methodik.md#s21) | J: historischer Fork | J: historische Strukturen | J | J | J | T |

Die Tabellen bewerten die freigelegte API, nicht jede intern verwendete Information. Beispielsweise erhält jSEPA kein J für „Gläubigerkennung validieren“, nur weil ein `identification`-String in ein XML geschrieben werden kann.

## 2. Erweiterte Fachfunktionen und Integration

„National“ meint eine algorithmische Kontoprüfung zusätzlich zu internationalen IBAN-Prüfziffern. Bekannte Bankkennung, BBAN-Zeichenmaske und bloßes Auslesen einer nationalen Prüfziffer zählen nicht als nationale Rechenprüfung.

| Bibliothek / Quelle | National prüfen | SEPA-CI prüfen / erzeugen | EPC069-12-Payload | QR-Bild / PDF | GWT-Angebot | Bankdaten / BIC-Auflösung |
| --- | --- | --- | --- | --- | --- | --- |
| Pololei S01 | J: 16 Regeln | O: beides | O | — | J inkl. RPC | — |
| iban4j S02 | J: 15 Regeln | NB | J | — | NB | — |
| jbanking S03 | —: nur NCD-Feld auslesen | J: beides | NB | — | NB | NB |
| iban-commons S04 | J mit unten genannten Grenzen; O für DE | NB | NB | — | NB | O |
| java-iban S05 | —: ausdrücklich ausgeschlossen | — | — | — | NB | — |
| iban4g S06 | NB: nicht vom heutigen iban4j ableiten | NB | NB | — | J; auch J2CL dokumentiert | NB |
| Prowide Core S07 | NB | NB | NB | — | NB | NB: BIC-Modell ist kein Bankverzeichnis |
| Commons Validator S08 | — | — | — | — | NB | — |
| Hibernate Validator S09 | — | — | — | — | NB | — |
| bank-account-validator S10 | —: Bankbekanntheit separat | NB | — | — | NB | J: DACH-Dienste |
| easyKonto Lokal S11 | J laut Hersteller | NB | NB | NB | NB | J laut Hersteller |
| HBCI4Java S12 | J: deutsche Kontoprüfverfahren | T: CI im SEPA-Auftrag; eigene Prüfung NB | NB | NB | NB | J |
| bank4j S13 | NB: keine eigene nationale Zusage | NB | — | — | NB | — |
| jSEPA S14 | — | T: CI-Feld im Lastschriftmodell; eigene Prüfung NB | — | — | NB | — |
| epc-qr S15 | — | — | J | J: ZXing-Ausgabe | NB | — |
| qrsct S16 | — | — | J | T: externer Encoder im Beispiel | NB | — |
| Swiss QR Bill S17 | —: kein generischer nationaler IBAN-Prüfer | —: Zahlungsreferenz ist keine CI | —: Schweizer Standard | J: PDF/SVG/PNG | NB | — |
| jDTAUS ISO-13616 S18 | NB | — | — | — | NB | — |
| iban-validator S19 | T: über eigene SPI-Regeln denkbar; keine fertige Ländersuite belegt | — | — | — | NB | — |
| iban-api-java S20 | T: historische DE-Regeln | — | — | — | NB | T: Daten 2014 |
| iban5j S21 | NB | NB | NB | — | NB | NB |

Quellenkennungen entsprechen den Links in Tabelle 1. NB und — sind unterschiedliche Aussagen: Bei NB bleibt der Funktionsnachweis offen; — bezeichnet den dokumentierten Projektumfang bzw. eine ausdrücklich ausgeschlossene Fähigkeit.

## 3. Nationale Länderregeln im Detail

**Dies ist ein Abgleich des registrierten Angebots, kein Test der mathematischen Korrektheit.** Verglichen wurden Pololeis dokumentierte Built-ins, die `CountryRulesRegistry` von iban4j und die veröffentlichte `NationalCheckDigitCalculators`-Factory von iban-commons 1.8.14.

| Land / Bereich | Pololei 1.1.0 | iban4j 3.2.14 | iban-commons 1.8.14 |
| --- | --- | --- | --- |
| BA, BE, ES, FI, FR, IT, ME, MK, NO, PT, RS, SI, TN | Rechenregel | Rechenregel | Rechenregel |
| MC, SM | Rechenregel | Keine eingebaute Regel in Registry | Rechenregel |
| SK | Rechenregel | Rechenregel | Keine Zuordnung in geprüfter NCD-Factory |
| NL | Bewusst keine allgemeine Elfproef | NL-Regel | Keine Zuordnung in geprüfter NCD-Factory |
| AL, AO, EE, HU, MZ, TL, XK | Keine eingebaute Regel | Keine eingebaute Regel | Rechenregel |
| DJ, BF, BJ, CF, CM, GQ, KM, SN | Keine eingebaute Regel | Keine eingebaute Regel | FR-basierte Rechenregel |
| CG, CI, FO, GW, MG, ML, MR, NE, SE, TD, TR | Keine eingebaute Regel | Keine eingebaute Regel | Durchreichregel; keine materielle NCD-Prüfung |
| DE mit BLZ-abhängigem Verfahren | Keine eingebaute Regel | Keine eingebaute Regel | Separates `iban-commons-de-checkdigit` |

Die ersten 13 Länder ergeben zusammen mit MC/SM und SK **16** Pololei-Regeln; bei iban4j ergeben die 13 plus SK und NL **15**. Gemeinsamer Ländername bedeutet nicht denselben Algorithmus oder dieselbe Sonderfallbehandlung.

In der gelesenen iban-commons-Factory sind **30 Ländercodes Rechenregeln und elf Codes Durchreichregeln zugeordnet**. Aliase und die übrige Registry-Zählung sind darin nicht nochmals gezählt. Die README nennt **43** NCD-Ländercodes; diese Angabe wird weder als Zahl unabhängiger Algorithmen noch als Zahl vollständig geprüfter SWIFT-Länder übernommen. `NoOpNcdCalculator` übernimmt den vorhandenen Wert, wodurch der nationale Teilcheck für strukturell passende Eingaben stets erfolgreich ist.

Zu beachten:

- **Pololei:** `OFF` prüft nicht national; `IF_SUPPORTED` kann ein international gültiges Ergebnis mit `NOT_SUPPORTED` liefern; `REQUIRED` lehnt fehlende Regeln ab. Für MK sind alphanumerische Fälle ausdrücklich eingeschränkt. Keine eingebaute DE-/NL-Allgemeinregel.
- **iban4j:** Nationale Prüfungen sind optional. Eigene Registrierungen verändern eine globale Registry; sie gehören nicht allein einer Validatorinstanz.
- **iban-commons:** Nationale Prüfung und im Release 1.8.14 auch nationale Berechnung werden über globale Konfiguration gesteuert. Entwicklungsnotizen für 1.8.15 beschreiben Korrekturen für AO/EE/HU/IT/SM, NO und die Generatoren. Hieraus wird keine bereits veröffentlichte Korrektur und ohne Ausführung auch keine neue eigene Fehlreproduktion abgeleitet.
- **jbanking:** `getNationalCheckDigit()` ist ein Getter. Die gelesene Release-Validierung führt diese nationale Berechnung nicht aus.
- **Bankverzeichnis:** Dass eine BLZ oder ein BIC im Verzeichnis vorkommt, prüft nicht den Kontoprüfzifferalgorithmus und bestätigt keine reale Kontoverbindung.

Belege: [Pololei-Regeln](Quellen-und-Methodik.md#s01), [iban4j-Registry](Quellen-und-Methodik.md#s02), [iban-commons-Releasequellen und Entwicklungsabgrenzung](Quellen-und-Methodik.md#s04), [jbanking-Releasequellen](Quellen-und-Methodik.md#s03).

## 4. API und Betrieb: direkte Kernalternativen

| Aspekt | Pololei | iban4j | jbanking | iban-commons | java-iban | iban4g |
| --- | --- | --- | --- | --- | --- | --- |
| Wertobjekte | Unveränderlich | IBAN-/BIC-Objekte und Builder | Unveränderlich | Unveränderlich | Unveränderlich | IBAN-/BIC-Objekte und Builder |
| Boolean-Validierung | J | J | J | J | Prüfzifferhilfe; primär Parsing | J |
| Optional-Parsing | J | NB | NB | J | NB | NB |
| Strukturierter Fehler ohne Exception | J | Primär Boolean/Exception | Primär Boolean/Exception | Primär Boolean/Optional/Exception; Resultklassen intern | Primär Exception | Primär Boolean/Exception |
| Eigenständiger nationaler Unsupported-Status | J | Kein gleichwertiger Vertrag nachgewiesen | Keine nationale Prüfung | Kein gleichwertiger Vier-Status-Vertrag nachgewiesen | Keine nationale Prüfung | NB |
| Konfiguration verschiedener nationaler Regeln pro Validator | J | Globales Register berücksichtigen | Keine nationale Prüfung | Globale Konfiguration berücksichtigen | Keine nationale Prüfung | NB |
| Integrierte Bean-Validation-Annotationen | NB | NB | NB | Optionales Validation-Modul | NB | NB |
| Kern ohne fremde Laufzeitabhängigkeiten | J | J | J | J | J | JVM-Kern; GWT/J2CL-Abhängigkeiten separat |
| Browser-/GWT-Vertrag | GWT 2.13 + RPC | NB | NB | NB; Android ist keine GWT-Zusage | Android ist keine GWT-Zusage | GWT/J2CL laut Projekt |
| Mindest-Java-Basis | 21 | 11 | 8 | 8; optionales Validation-Modul 11 | 8 | 11 |

Diese Merkmale sind Integrationsunterschiede. Aus „keine Abhängigkeiten“, Unveränderlichkeit oder einem fehlerfreien Beispiel ergibt sich keine pauschale Sicherheits- oder Geschwindigkeitsüberlegenheit.

