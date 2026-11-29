# Quellen und Methodik

Prüftag: **29.11.2026**, Quellenabrufe und Auswertung ab **19:48 Uhr Europe/Berlin**. Dateien und Metadaten sind eine datierte Momentaufnahme. Referenzprodukt: Pololei 1.1.0; ergänzende Entwicklungssicht: `c527547eef69c66d5ade8e6116170d02fff388ec`.

## Umfang und Vollständigkeitsgrenze

Gesucht wurden öffentliche Java-Bibliotheken für IBAN/BIC, BBAN, nationale Prüfziffern, SEPA Creditor Identifiers und EPC069-12. Für einen Platz im Vergleich genügt eine fachlich relevante Überschneidung; reine Stringübungen, Endanwendungen und fremdsprachige Implementierungen sind keine gleichwertigen Java-Bibliotheken.

Das Ergebnis umfasst **20 Alternativen**. „Alle“ bedeutet hier alle im dokumentierten Such- und Quellenumfang identifizierten relevanten Projekte. Ein Nachweis sämtlicher privater, unindexierter, herstellerspezifischer oder nicht mehr öffentlicher Bibliotheken ist damit nicht verbunden.

Öffentliche GitHub-Suchen und Websuchen wurden kombiniert; technische Funktionsurteile wurden anhand von Primärquellen getroffen. Suchergebnisse von Drittverzeichnissen wurden zur Entdeckung, nicht als alleiniger Featurebeleg genutzt.

### Suchwege

- GitHub: `IBAN language:Java` (erste 60 Treffer), `iban validation language:Java library` (erste 40 Treffer), `iban creditor language:Java`, `jdtaus ISO-13616`, `sepa4j`.
- Web: Java IBAN/BIC libraries; iban4j, iban4g, jbanking, Garvelink, jDTAUS; SEPA Creditor Identifier; Java EPC/GiroCode; kommerzielle Java-IBAN-Prüfung; HBCI4Java und bank-account-validator.
- Querverweise der Projekt-READMEs und die Alternativenliste von jbanking.
- Direkte Maven-Central-Metadaten statt aus Suchsnippets abgeleiteter Versionsnummern.
- Vergleichsvorlage: Paniolos `Comparsion.md`, geprüfte Dokumentversion vom 26.11.2026; deren fachliche Rechnungsmerkmale und Testergebnisse wurden nicht auf Pololei übertragen.

Die GitHub-Suche ist rang- und indexabhängig und hier nicht vollständig paginiert. Sie liefert auch Fehlzuordnungen und unveränderte Forks. Deshalb bedeutet eine leere Suche zu einem Namen nicht „Projekt existiert nicht“: jDTAUS wurde etwa anschließend über das Central-Verzeichnis gefunden. `readefries/IBAN-Helper` beschreibt sich trotz Suchtreffer als Swift-Helfer; es wurde nicht als Java-Bibliothek gezählt.

## Welche Nachweise wurden tatsächlich geprüft?

1. Pololeis lokale README, Changelog, API-Referenz und Fachleitfäden mit dem öffentlichen aktuellen Quellstand abgeglichen.
2. GitHub-Revisionen ermittelt und README/POM sowie ausgewählte Implementierungen unter diesen festen Revisionen gelesen.
3. Öffentliche Maven-Versionslisten, veröffentlichte POMs und für die wichtigsten Kern-/Validatorprojekte Quellarchive abgerufen. Metadaten und Quellarchive sind gespeichert.
4. Quellpfade für nationale Prüfungen, Konfiguration, Getter, Ergebnisobjekte und EPC-Builder gezielt gelesen. Ein Getter ist keine Prüfung, ein Objektkonstruktor nicht automatisch ein Validierungsaufruf, eine dokumentierte Erweiterung nicht automatisch ein mitgeliefertes Feature.
5. Java-Zielversionen aus der jeweiligen POM/Builddatei bzw. eindeutiger Projektdokumentation übernommen. Test-, provided- und optionale Abhängigkeiten von der Aussage über den Kern getrennt.

**Nicht ausgeführt:** neue Produkttests, neue Laufzeitproben der Fremdbibliotheken, Benchmarks, vollständiger Algorithmus-/Registry-Audit, kostenpflichtige Downloads oder API-Registrierungen. Die ausgewiesenen Eigenschaften sind ein Dokumentations-/Quellabgleich. Vorhandene Pololei-Prüfberichte vom 29.11.2026 betreffen separate Aufträge und werden nicht als aktuelle Vollprüfung dieser 21 Produkte ausgegeben.

## Release und Entwicklung getrennt halten

| Projekt | Öffentliches Release beim Abruf | Zusätzlich gelesene Entwicklungssicht |
| --- | --- | --- |
| Pololei | 1.1.0 | HEAD-SNAPSHOT; danach dokumentierte Änderung am OWASP-Updateworkflow |
| iban4j | 3.2.14-RELEASE | master nennt ebenfalls 3.2.14-RELEASE; Quellstand weicht vom veröffentlichten Archiv ab |
| jbanking | 4.3.0 | POM 4.4.0-SNAPSHOT |
| iban-commons | 1.8.14 | POM 1.8.15-SNAPSHOT; README beschreibt bereits 1.8.15 |
| java-iban | 1.17.0 | POM 1.17.1-SNAPSHOT |
| Commons Validator | 1.11.0 | POM 1.11.1-SNAPSHOT |
| Hibernate Validator | 9.2.0.Final | POM 10.0.0-SNAPSHOT |

Bei nicht als Release ausgeführten Fremdprojekten gelten Aussagen über README/Builddateien zunächst für die dokumentierte Revision. Wo ein publiziertes Quellarchiv zusätzlich gelesen wurde, ist das unten angegeben. Ein verfügbares Artefakt ist keine Bestätigung aller beworbenen Eigenschaften.

## Quellenkennungen

Die folgenden Revisionsangaben sind vollständig und können für spätere Nachprüfungen verwendet werden. Die Zeitangabe in `revisions.json` ist das **Commitdatum**, keine Release- oder Downloadzeit.

### S01

**Pololei.** Geprüfte Revision: `c527547eef69c66d5ade8e6116170d02fff388ec` vom 2026-11-29T13:32:34Z. [Projektbeschreibung](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/README.md). Release **1.1.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/io/github/nalukit/pololei/1.1.0/pololei-1.1.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/io/github/nalukit/pololei/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/io/github/nalukit/pololei/1.1.0/pololei-1.1.0-sources.jar). 

[API 1.1.0](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/docs/api/1.1.0.md), [nationale Regeln](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/docs/national-checks.md), [BBAN-Felder](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/docs/bban-fields.md), [Changelog](https://github.com/NaluKit/pololei/blob/c527547eef69c66d5ade8e6116170d02fff388ec/CHANGELOG.md). Kern-, Creditor- und EPC-Releasequellen gesichert. Der nach 1.1.0 dokumentierte Entwicklungszusatz betrifft den OWASP-Updateworkflow; API-Erweiterungen werden daraus nicht behauptet.

### S02

**iban4j.** Geprüfte Revision: `f492609748cfcacfa743764f41cccc5021eea69a` vom 2026-11-22T07:16:27Z. [Projektbeschreibung](https://github.com/arturmkrtchyan/iban4j/blob/f492609748cfcacfa743764f41cccc5021eea69a/README.md). Release **3.2.14-RELEASE**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/org/iban4j/iban4j/3.2.14-RELEASE/iban4j-3.2.14-RELEASE.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/org/iban4j/iban4j/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/org/iban4j/iban4j/3.2.14-RELEASE/iban4j-3.2.14-RELEASE-sources.jar). 

[Länderregel-Registry](https://github.com/arturmkrtchyan/iban4j/blob/f492609748cfcacfa743764f41cccc5021eea69a/src/main/java/org/iban4j/countryrules/CountryRulesRegistry.java), [Validator](https://github.com/arturmkrtchyan/iban4j/blob/f492609748cfcacfa743764f41cccc5021eea69a/src/main/java/org/iban4j/IbanValidator.java), [EPC](https://github.com/arturmkrtchyan/iban4j/blob/f492609748cfcacfa743764f41cccc5021eea69a/src/main/java/org/iban4j/EpcQrCode.java). Dieselben Bereiche wurden zusätzlich aus dem veröffentlichten Quellarchiv gelesen. master und Release nennen dieselbe POM-Version, sind aber nicht derselbe Quellstand.

### S03

**jbanking.** Geprüfte Revision: `3b1d5a3ab82f5a5461d041e5786e69a63fe74607` vom 2026-06-20T09:12:43Z. [Projektbeschreibung](https://github.com/marcwrobel/jbanking/blob/3b1d5a3ab82f5a5461d041e5786e69a63fe74607/README.md). Release **4.3.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/fr/marcwrobel/jbanking/4.3.0/jbanking-4.3.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/fr/marcwrobel/jbanking/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/fr/marcwrobel/jbanking/4.3.0/jbanking-4.3.0-sources.jar). 

[Iban](https://github.com/marcwrobel/jbanking/blob/3b1d5a3ab82f5a5461d041e5786e69a63fe74607/src/main/java/fr/marcwrobel/jbanking/iban/Iban.java), [CreditorIdentifier](https://github.com/marcwrobel/jbanking/blob/3b1d5a3ab82f5a5461d041e5786e69a63fe74607/src/main/java/fr/marcwrobel/jbanking/creditor/CreditorIdentifier.java), [Lizenz](https://github.com/marcwrobel/jbanking/blob/3b1d5a3ab82f5a5461d041e5786e69a63fe74607/LICENSE). Auch Releasequellen geprüft: IBAN-Konstruktion/isValid kontrollieren Struktur und internationale Prüfziffer, der nationale Getter schneidet nur ein Feld aus. Entwicklungs-POM: 4.4.0-SNAPSHOT; Release: 4.3.0.

### S04

**iban-commons.** Geprüfte Revision: `1d209394187e754c0738742ae89f722f388eba01` vom 2026-11-29T18:46:08Z. [Projektbeschreibung](https://github.com/SpeedBankingDe/iban-commons/blob/1d209394187e754c0738742ae89f722f388eba01/README.md). Release **1.8.14**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/de/speedbanking/iban-commons/1.8.14/iban-commons-1.8.14.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/de/speedbanking/iban-commons/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/de/speedbanking/iban-commons/1.8.14/iban-commons-1.8.14-sources.jar). 

[Globale Konfiguration](https://github.com/SpeedBankingDe/iban-commons/blob/1d209394187e754c0738742ae89f722f388eba01/iban-commons/src/main/java/de/speedbanking/iban/IbanConfig.java), [NCD-Factory](https://github.com/SpeedBankingDe/iban-commons/blob/1d209394187e754c0738742ae89f722f388eba01/iban-commons/src/main/java/de/speedbanking/iban/NationalCheckDigitCalculators.java), [Bankdaten](https://github.com/SpeedBankingDe/iban-commons/blob/1d209394187e754c0738742ae89f722f388eba01/iban-commons-bankdata/README.md), [DE-Kontoprüfung](https://github.com/SpeedBankingDe/iban-commons/blob/1d209394187e754c0738742ae89f722f388eba01/iban-commons-de-checkdigit/README.md).
Die maßgeblichen Aussagen zum veröffentlichten Kern stammen aus dem 1.8.14-Quellarchiv: globale Konfiguration einschließlich `calculateNcd`, optionale NCD-Prüfung, Rechen- und Durchreichklassen. `IbanValidationResult`, `BicValidationResult` und die entsprechenden `validate`-Methoden sind package-private; öffentliche Fehlergründe sind über Exceptions zugänglich. Die Factory registriert 30 Rechenzuordnungen und elf NoOp-Zuordnungen. Die README nennt 43 NCD-Codes und beschreibt schon 1.8.15; das ist getrennt vom Release zu lesen. Die beschriebenen Korrekturen wurden hier nicht ausgeführt. Die Zusatzmodule bankdata, de-checkdigit und validation sind in Central ebenfalls als 1.8.14 verfügbar; deren veröffentlichte POMs wurden gesichert. Für bankdata wurde die dokumentierte Möglichkeit von Hintergrunddownloads erfasst; „offline möglich“ bedeutet dort nicht automatisch „keine Netzaktivität mit jeder Konfiguration“.

### S05

**java-iban.** Geprüfte Revision: `28741e184ca04897f7a912ef7f5d46392d81fa4c` vom 2026-07-08T14:22:35Z. [Projektbeschreibung](https://github.com/barend/java-iban/blob/28741e184ca04897f7a912ef7f5d46392d81fa4c/README.md). Release **1.17.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/nl/garvelink/oss/iban/1.17.0/iban-1.17.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/nl/garvelink/oss/iban/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/nl/garvelink/oss/iban/1.17.0/iban-1.17.0-sources.jar). 

Die README beschreibt Maintenance Mode und schließt nationale Formatmasken sowie nationale Prüfziffern ausdrücklich aus. `IBAN.compose`, `Modulo97` und `IBANFields` sind belegt; Releasequellen und Release-POM mit Java-8-Ziel gesichert. `README.md` ist im Repository ein symbolischer Verweis auf `docs/index.md`; beide wurden gesichert und ihre Git-Blob-IDs getrennt geprüft.

### S06

**iban4g.** Geprüfte Revision: `f3de48f42b881d02eb5a15d35f29a82ef03ea827` vom 2026-11-06T11:48:15Z. [Projektbeschreibung](https://github.com/NaluKit/iban4g/blob/f3de48f42b881d02eb5a15d35f29a82ef03ea827/README.md). Release **3.0.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/io/github/nalukit/iban4g/3.0.0/iban4g-3.0.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/io/github/nalukit/iban4g/maven-metadata.xml). 

README/POM belegen GWT/J2CL und den Pololei-Nachfolger. Die alten Koordinaten `com.github.nalukit:iban4g` wurden separat abgefragt: 2.3.0. Der Namensraumwechsel wird nicht als zusätzliche Bibliothek gezählt. Heutige iban4j-Funktionen werden nicht rückwirkend diesem Fork zugeschrieben.

### S07

**Prowide Core.** Geprüfte Revision: `34514beab84c9f9fa134c9f9b0e05e340e38de87` vom 2026-10-14T17:45:13Z. [Projektbeschreibung](https://github.com/prowide/prowide-core/blob/34514beab84c9f9fa134c9f9b0e05e340e38de87/README.md). Release **SRU2025-10.3.20**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/com/prowidesoftware/pw-swift-core/SRU2025-10.3.20/pw-swift-core-SRU2025-10.3.20.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/com/prowidesoftware/pw-swift-core/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/com/prowidesoftware/pw-swift-core/SRU2025-10.3.20/pw-swift-core-SRU2025-10.3.20-sources.jar). 

[Build mit Java-11-Toolchain](https://github.com/prowide/prowide-core/blob/34514beab84c9f9fa134c9f9b0e05e340e38de87/build.gradle), [IBAN](https://github.com/prowide/prowide-core/blob/34514beab84c9f9fa134c9f9b0e05e340e38de87/src/main/java/com/prowidesoftware/swift/model/IBAN.java), [BIC](https://github.com/prowide/prowide-core/blob/34514beab84c9f9fa134c9f9b0e05e340e38de87/src/main/java/com/prowidesoftware/swift/model/BIC.java). Releasequellen belegen BBAN-Konfiguration und Validierungsresultate; Konstruktoraufruf und Validierung sind getrennt. Das Bibliotheksangebot ist breiter als Pololei, insbesondere für SWIFT FIN.

### S08

**Apache Commons Validator.** Geprüfte Revision: `19df952e418f32e6c70776f11a60902cd7bb4056` vom 2026-11-28T13:53:01Z. [Projektbeschreibung](https://github.com/apache/commons-validator/blob/19df952e418f32e6c70776f11a60902cd7bb4056/README.md). Release **1.11.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/commons-validator/commons-validator/1.11.0/commons-validator-1.11.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/commons-validator/commons-validator/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/commons-validator/commons-validator/1.11.0/commons-validator-1.11.0-sources.jar). 

[IBANValidator](https://github.com/apache/commons-validator/blob/19df952e418f32e6c70776f11a60902cd7bb4056/src/main/java/org/apache/commons/validator/routines/IBANValidator.java), [IBANCheckDigit](https://github.com/apache/commons-validator/blob/19df952e418f32e6c70776f11a60902cd7bb4056/src/main/java/org/apache/commons/validator/routines/checkdigit/IBANCheckDigit.java). Releasequellen ebenfalls geprüft: Länderregex mit Struktur/Länge, MOD 97 und separate Prüfzifferberechnung. Länderstruktur ist keine nationale Kontoprüfziffer. Entwicklungs-POM 1.11.1-SNAPSHOT.

### S09

**Hibernate Validator.** Geprüfte Revision: `18d073d1a7e60c8de2f06ea81a8410141964c1f9` vom 2026-11-25T08:34:36Z. [Projektbeschreibung](https://github.com/hibernate/hibernate-validator/blob/18d073d1a7e60c8de2f06ea81a8410141964c1f9/README.md). Release **9.2.0.Final**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/org/hibernate/validator/hibernate-validator/9.2.0.Final/hibernate-validator-9.2.0.Final.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/org/hibernate/validator/hibernate-validator/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/org/hibernate/validator/hibernate-validator/9.2.0.Final/hibernate-validator-9.2.0.Final-sources.jar). 

[@IBAN](https://github.com/hibernate/hibernate-validator/blob/18d073d1a7e60c8de2f06ea81a8410141964c1f9/engine/src/main/java/org/hibernate/validator/constraints/IBAN.java), [Validator](https://github.com/hibernate/hibernate-validator/blob/18d073d1a7e60c8de2f06ea81a8410141964c1f9/engine/src/main/java/org/hibernate/validator/internal/constraintvalidators/hv/IBANValidator.java). Die Implementierung wurde auch im Release-Quellarchiv geprüft: Länder-Längentabelle, allgemeines alphanumerisches Muster, MOD 97, konfigurierbare Kleinschreibung und `null` als gültiger Wert. Eine detaillierte nationale BBAN-Maske ist dort nicht enthalten. Der Entwicklungs-POM lautet 10.0.0-SNAPSHOT und ist kein veröffentlichtes Release.

### S10

**bank-account-validator.** Release **0.9.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/de/schegge/bank-account-validator/0.9.0/bank-account-validator-0.9.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/de/schegge/bank-account-validator/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/de/schegge/bank-account-validator/0.9.0/bank-account-validator-0.9.0-sources.jar). 

[Projekt](https://gitlab.com/schegge-projects/bank-account-validator), [README](https://gitlab.com/schegge-projects/bank-account-validator/-/raw/main/README.adoc), [POM](https://gitlab.com/schegge-projects/bank-account-validator/-/raw/main/pom.xml). Die GitLab-Dateien sind als Abrufsnapshot gespeichert; keine unverifizierte Commit-ID angegeben. Zusätzlich Releasequellen gelesen: Jakarta-Annotationen, Prüfmodi, Land/Länge und internationale Prüfziffer. Die beschriebenen DACH-Bankdienste prüfen Bankbekanntheit, nicht die Existenz eines Kontos.

### S11

**easyKonto Lokal.** 

[Herstellerseite zur Java-Bibliothek](https://www.easykonto.de/java-bibliothek/). Dokumentiert werden Java 11, lokale JARs, nationales Prüfen, Bankdaten/BIC-Auflösung, Lizenzschlüssel und die 3.x-Koordinaten. Das HTML wurde gesichert. Kein exakter öffentlich nachgewiesener Release, kein Zugriff auf lizenzierte Artefakte, keine unabhängige Bestätigung des Funktionsumfangs durch Ausführung.

### S12

**HBCI4Java.** Geprüfte Revision: `9eddd2cb8554313124a6f7cd46cfdec4c55583a3` vom 2026-11-20T13:49:31Z. [Projektbeschreibung](https://github.com/hbci4j/hbci4java/blob/9eddd2cb8554313124a6f7cd46cfdec4c55583a3/readme.md). Release **4.1.17**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/com/github/hbci4j/hbci4j-core/4.1.17/hbci4j-core-4.1.17.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/com/github/hbci4j/hbci4j-core/maven-metadata.xml). 

[README](https://github.com/hbci4j/hbci4java/blob/9eddd2cb8554313124a6f7cd46cfdec4c55583a3/readme.md), [Build](https://github.com/hbci4j/hbci4java/blob/9eddd2cb8554313124a6f7cd46cfdec4c55583a3/build.gradle), [HBCIUtils](https://github.com/hbci4j/hbci4java/blob/9eddd2cb8554313124a6f7cd46cfdec4c55583a3/src/main/java/org/kapott/hbci/manager/HBCIUtils.java). `checkIBANCRC`, `checkAccountCRC` und Bankinformationen sind belegt. Eine Prüfsummenhilfe wird nicht ohne zusätzlichen Nachweis als umfassende weltweite Registry-Validierung klassifiziert. Aktueller Projektbuild: Java 17.

### S13

**bank4j.** Geprüfte Revision: `5ca91150e9183addcf55d50f787ad9b6633e3c67` vom 2026-06-13T14:27:53Z. [Projektbeschreibung](https://github.com/inisos/bank4j/blob/5ca91150e9183addcf55d50f787ad9b6633e3c67/README.md). Release **4.1.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/io/inisos/bank4j/bank4j/4.1.0/bank4j-4.1.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/io/inisos/bank4j/bank4j/maven-metadata.xml). 

README und POM belegen `pain.001`-Erzeugung, IBAN/BIC-Annotationen, Java 11 sowie die Abhängigkeit auf iban4j/JAXB. Ein Länderprüfalgorithmus der Abhängigkeit ist keine nachgewiesene automatisch aktivierte Funktion des Wrappers.

### S14

**jSEPA.** Geprüfte Revision: `607281c3590bfe8b31a861fc0835c28e6cb0baf3` vom 2026-04-05T19:02:15Z. [Projektbeschreibung](https://github.com/OpenKnowledgeHub/jSEPA/blob/607281c3590bfe8b31a861fc0835c28e6cb0baf3/README.md). Release **1.0.1**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/org/openknowledgehub/jsepa/1.0.1/jsepa-1.0.1.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/org/openknowledgehub/jsepa/maven-metadata.xml). 

README und POM belegen Überweisungen, Lastschriften, Java 17 sowie Commons Validator als Abhängigkeit. Ein Creditor-Identifikationsfeld belegt keine vollständige CI-Prüfung.

### S15

**epc-qr.** Geprüfte Revision: `98658f6408b3ceb2471489ae797bcbc3dc7ddf28` vom 2026-11-20T10:53:29Z. [Projektbeschreibung](https://github.com/jomu78/epc-qr/blob/98658f6408b3ceb2471489ae797bcbc3dc7ddf28/README.md). Release **1.1.3**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/de/muehlencord/epcqr/epc-qr/1.1.3/epc-qr-1.1.3.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/de/muehlencord/epcqr/epc-qr/maven-metadata.xml). 

README und Release-POM belegen EPC-Builder, Bildausgabe, ZXing und Java 17; zusätzlich [EpcBuilder](https://github.com/jomu78/epc-qr/blob/98658f6408b3ceb2471489ae797bcbc3dc7ddf28/src/main/java/de/muehlencord/epcqr/EpcBuilder.java) gelesen. EPC-Eingabevalidierung wird nicht als allgemeines Banking-Modell gewertet.

### S16

**qrsct.** Geprüfte Revision: `81a137f74d9eceb47d4225d6f1ff45569d359a19` vom 2018-06-03T01:40:15Z. [Projektbeschreibung](https://github.com/deltatree/qrsct/blob/81a137f74d9eceb47d4225d6f1ff45569d359a19/README.md). Release **1.1.5**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/de/deltatree/tools/qrsct/1.1.5/qrsct-1.1.5.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/de/deltatree/tools/qrsct/maven-metadata.xml). 

README belegt SCT-Payload und das QRGen-/ZXing-Beispiel. Der QR-Encoder ist im POM eine Testabhängigkeit, daher keine eingebaute allgemeine Bild-API behauptet. Letzter gelesener Commit 2018; Mindestlaufzeit nicht abschließend bestätigt.

### S17

**Swiss QR Bill.** Geprüfte Revision: `734cdd1fdcd568f2de12c4717161d6dba612415f` vom 2026-09-27T09:59:27Z. [Projektbeschreibung](https://github.com/manuelbl/SwissQRBill/blob/734cdd1fdcd568f2de12c4717161d6dba612415f/README.md). Release **3.4.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/net/codecrete/qrbill/qrbill-generator/3.4.0/qrbill-generator-3.4.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/net/codecrete/qrbill/qrbill-generator/maven-metadata.xml). 

README belegt Schweizer QR-Rechnung, Parsing und PDF/SVG/PNG. Das veröffentlichte POM setzt `maven.compiler.release=8` und benennt die MIT-Lizenz. Schweizer Referenzen/QR-IBAN und EPC-GiroCode/SEPA-CI werden getrennt behandelt.

### S18

**jDTAUS ISO-13616.** Release **2007.78**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/org/jdtaus/ISO-13616/2007.78/ISO-13616-2007.78.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/org/jdtaus/ISO-13616/maven-metadata.xml). [Veröffentlichtes Quellarchiv](https://repo.maven.apache.org/maven2/org/jdtaus/ISO-13616/2007.78/ISO-13616-2007.78-sources.jar). 

Originalwebsite [jDTAUS](https://www.jdtaus.org/ISO-13616/current/index.html) war nicht erreichbar. Das [offizielle Central-Verzeichnis](https://repo.maven.apache.org/maven2/org/jdtaus/) führte zum korrekten Artefakt. Releasequellen und POM belegen ISC, Java-5-Ziel, Parsing/Formatierung/Komposition sowie Registry Release 78 vom August 2017. Der frühe Probeabruf des falschen Namens `jdtaus-iso13616` lieferte 404; dieser wird nicht als fehlende Verfügbarkeit des korrekten Produkts interpretiert.

### S19

**iban-validator.** Geprüfte Revision: `a2e60145361c74b0857465760deb157f57511129` vom 2017-06-15T12:21:42Z. [Projektbeschreibung](https://github.com/jakaarl/iban-validator/blob/a2e60145361c74b0857465760deb157f57511129/README.md). Release **1.0.0**: [veröffentlichte POM](https://repo.maven.apache.org/maven2/io/github/jakaarl/iban-validator/1.0.0/iban-validator-1.0.0.pom), [Maven-Metadaten](https://repo.maven.apache.org/maven2/io/github/jakaarl/iban-validator/maven-metadata.xml). 

README/POM belegen Java 6, keine Laufzeitabhängigkeiten und zusätzliche Prüfungen über SPI; der Default ist nur die Basisformatprüfung. Historischer Vorgänger `fi.kapsi.killnine:iban-validator:0.1.1` separat über Metadaten bestätigt, aber nicht doppelt gezählt.

### S20

**iban-api-java.** Geprüfte Revision: `e291377da122b9fa25fcb1346e3e86dae94c717e` vom 2014-06-11T08:39:21Z. [Projektbeschreibung](https://github.com/maiksd/iban-api-java/blob/e291377da122b9fa25fcb1346e3e86dae94c717e/README.md). 

README/POM belegen den Quellstand 1.0.6-RELEASE, Java-6-Kompatibilität, historische deutsche Regeln und Bankdaten von Juni 2014. Kein aktuelles Central-Release verifiziert. Alte Repositorylinks der README sind keine Bestätigung heutiger Wartung.

### S21

**iban5j.** Geprüfte Revision: `8536aa93a15b3a2f61d072ec9cdabe34c330eeac` vom 2019-04-23T09:03:59Z. [Projektbeschreibung](https://github.com/goxr3plus/iban5j/blob/8536aa93a15b3a2f61d072ec9cdabe34c330eeac/README.md). 

README beschreibt einen über JitPack angebotenen iban4j-Fork; lokales POM enthält noch iban4j-Koordinaten/3.2.2-SNAPSHOT. Deshalb kein eigenständig verifiziertes Maven-Central-Release behauptet. Die README-Aussage über ruhendes upstream seit 2018 ist gegenüber aktuellen iban4j-Commits historisch überholt.

## Wiederholung

Die gesicherten Rohdaten dieses Laufs (README/POM-Kopien, Maven-Metadaten, Quellarchive, Prüfsummen) gehören nicht zum Repository. Eine Wiederholung braucht die oben genannten festen Revisionen und die veröffentlichten Maven-Artefakte; die Abrufe sind dadurch nachvollziehbar.
