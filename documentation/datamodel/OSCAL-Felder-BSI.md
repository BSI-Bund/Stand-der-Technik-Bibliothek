# OSCAL-Felder in BSI-Verwendung

Dieses Dokument ergänzt die Anleitungen für [Profile](Anleitung-OSCAL-Profile.md), [Komponentendefinitionen](Anleitung-OSCAL-Komponentendefinitionen.md) und [Mapping Collections](Anleitung-OSCAL-Mapping-Collections.md). Er beschreibt die Felder, die die Bibliothek in Katalogen, Profilen, Komponentendefinitionen und Mapping Collections verwendet.

Spalte **Pflicht**:

| Kürzel | Bedeutung |
|---|---|
| **O** | Von OSCAL verlangt |
| **B** | BSI-Vorgabe für Beiträge. Das Overlay prüft einen Teil dieser Vorgaben; die übrigen werden bei der Aufnahme geprüft. |
| **E** | Empfohlen |
| **–** | Optional |

## 1. Gemeinsame Bausteine

### 1.1 Datentypen

| Typ | Bedeutung |
|---|---|
| UUID | RFC 9562, Version 4 oder 5. Für `document-ids` von Komponentendefinitionen nur Version 4. Neu vergebene UUIDs sollten immer Version 4 sein. |
| Token | Beginnt mit Buchstabe oder `_`, danach nur Buchstaben, Ziffern, `.`, `-`, `_`. Keine Leerzeichen und keine Ziffer am Anfang. |
| OSCAL-`id` | Token. Zielbild für Anforderungen, Gruppen und Parameter: `_<uuid>`, mit eigener UUID je Element. Dieselbe UUID steht im Prop `alt-identifier`. Anforderungen und Gruppen tragen ihre lesbare Kennung im Prop `label`, bei Parametern ist das Feld `label` die Beschreibung des Werts. Bestand: überwiegend lesbare IDs wie `ASST.7.2`. |
| Zeitstempel | UTC, ganze Sekunden: `2026-11-04T12:00:00Z` |
| Markup-Zeile | Markdown innerhalb einer Zeile: Hervorhebung, Code, Links |
| Markup-Text | Markdown mit Absätzen, Listen, Tabellen, Überschriften und Codeblöcken, ohne HTML |
| Parameter-Platzhalter | `{{ insert: param, <param-id> }}` in `prose` |

### 1.2 Eigenschaft (`prop`)

| Feld | Pflicht | Definition |
|---|---|---|
| `name` | O | Name der Eigenschaft |
| `value` | O | Wert als Text |
| `ns` | B | Namespace. Fehlt er, gilt die Eigenschaft als OSCAL-Eigenschaft. Für alle BSI-Eigenschaften und alle Eigenschaften aus einem Vokabular Pflicht. |
| `class`, `uuid` | – | Weitere OSCAL-Felder, von uns nicht ausgewertet |
| `remarks` | – | Erläuterung |

### 1.3 Namespaces

Verwenden Sie beim Schreiben die unten angegebenen Namespace-URLs. Das BSI-Overlay 1.5.0 akzeptiert auch bekannte frühere Schreibweisen der BSI- und Vokabular-URLs.

| Namespace | Verwendung |
|---|---|
| keiner | OSCAL-Eigenschaften wie `label` und `alt-identifier` an Kataloggruppen. Für eigene Profilgruppen siehe [3.3](#33-merge). |
| `http://csrc.nist.gov/ns/rmf` | Nur `method` am Part `assessment-method` (siehe [2.7](#27-prüfthematik-im-control-layer)) |
| `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | BSI-Eigenschaften einschließlich `review-status`, `language` und `keywords` (siehe [Abschnitt 6](#6-bsi-eigenschaften-im-überblick)) |
| `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces/<datei>.csv` | Eigenschaften, deren Wert aus einem Vokabular stammt. `<datei>` ist der Name der CSV-Datei in [`documentation/namespaces/`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/documentation/namespaces/readme.md), z. B. `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces/tags.csv`. |

**Eigene und fremde Eigenschaften:** Die BSI-Eigenschaften aus [Abschnitt 6](#6-bsi-eigenschaften-im-überblick) und die Vokabular-Eigenschaften (z. B. `sec_level`, `tags`, `modal_verb`, `target_object_categories`, siehe [2.3](#23-controls) und [2.6](#26-eigenschaften-des-statements-satzschablone)) stehen immer in unseren Namespaces. Eigenschaften, die nicht zu uns gehören, etwa aus einem übernommenen fremden Katalog, dürfen ihren eigenen Namespace behalten.

**Altbestand:** Das Overlay akzeptiert auch `https://bsi.bund.de/ns/sdt` (bis Dezember 2026 der BSI-Namespace) und für Vokabulare `https://bsi.bund.de/ns/sdt/vocabulary/<datei>.csv`, außerdem `https://bsi.bund.de/custom` und `https://bsi.bund.de/ns/review` (für `review-status`). Verwenden Sie für neue Inhalte nur die Namespaces der Tabelle, den BSI-Namespace ohne abschließenden Schrägstrich.

Zu den weiteren vom Overlay akzeptierten Altformen zählen der frühere Platzhalter `https://bsi.bund.de/ns/sdt/custom-properties/placeholder` und GitHub-Varianten mit `Dokumentation`, `blob` oder einem abschließenden Schrägstrich am Basis-Namespace. Versionierte OSCAL-Namespaces wie `http://csrc.nist.gov/ns/oscal/1.0` werden abgewiesen.

### 1.4 `metadata`

Gilt für Katalog, Profil, Komponentendefinition und Mapping Collection.

| Feld | Pflicht | Definition |
|---|---|---|
| `title` | O | Titel des Dokuments (Markup-Zeile) |
| `last-modified` | O | Zeitpunkt der letzten inhaltlichen Änderung in UTC mit ganzen Sekunden und `Z`. Beim aufgelösten Katalog gilt der Zeitpunkt der Auflösung. |
| `published` | – | Zeitpunkt der Veröffentlichung |
| `version` | O | Version des Dokuments. Die Schreibweise zeigt, wie sie geführt wird: ein **Zeitstempel** (gleich `last-modified`), **`autosemver-MAJOR.MINOR.PATCH`** (bei jeder Veröffentlichung automatisch erhöht: neue oder entfernte Gruppen bzw. Komponenten bzw. Zuordnungen MAJOR, Anforderungen bzw. umgesetzte Anforderungen bzw. Zuordnungseinträge MINOR, sonst PATCH; vor der Veröffentlichung mit `-draft` am Ende) oder ein **frei gewählter** Wert, z. B. `1.0.0` oder `2026.1`. |
| `oscal-version` | O | `1.2.3` |
| `document-ids` | B | Genau ein Eintrag: stabile Kennung des Dokuments über alle Fassungen |
| `document-ids[].scheme` | B | `https://www.ietf.org/rfc/rfc9562` |
| `document-ids[].identifier` | O | Kennung des Dokuments; für die Bibliothek eine UUIDv4 |
| `props` | E | Eigenschaften je Dokumentart, siehe [Abschnitt 6](#6-bsi-eigenschaften-im-überblick) |
| `links` | – | Verweise, meist `rel: reference` auf `#<uuid>` in `back-matter` |
| `roles` | E | Rollen. Die BSI-Kriterien für OSCAL-Artefakte verwenden für die urhebende Organisation `creator`. Im Bestand kommen auch `author`, `prepared-by` und `publisher` vor. |
| `roles[].id`, `roles[].title` | O | Token der Rolle und ihr Name |
| `parties` | E | Beteiligte |
| `parties[].uuid` | O | Stabile UUID der Organisation, in allen Dokumenten gleich |
| `parties[].type` | O | `organization` |
| `parties[].name` | E | Name der Organisation. Englischer Name bei angegebener nicht-deutscher `language`, sofern vorhanden. Andernfalls der deutsche Name. |
| `parties[].email-addresses` | Bei Einreichung B | Freigegebenes externes Funktionspostfach der urhebenden Organisation. Die interne Adresse wird nie veröffentlicht. Ohne externe Adresse enthält der veröffentlichte Parteieintrag als Autorenangaben nur UUID und Organisationsname sowie den OSCAL-Pflichttyp `organization`. |
| `responsible-parties[].role-id` | O | Rolle, die in `roles` definiert ist |
| `responsible-parties[].party-uuids` | O | Parteien, die in `parties` definiert sind |
| `remarks` | E, bei Komponentendefinitionen B | Beschreibung von Inhalt und Geltungsbereich (Markup-Text) |

Ohne explizite Versionsangabe bestimmen Sie pro erzeugtem Dokument einmal den sekundengenauen UTC-Zeitstempel und verwenden ihn in `last-modified` und `version`. Beim aufgelösten Katalog ist das seine Auflösungszeit. Manuelle Versionen und automatische SemVer-Werte folgen ihrer jeweiligen Versionsregel.

### 1.5 `back-matter.resources[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Ziel von `#<uuid>`-Verweisen. Behalten Sie die UUID nach Möglichkeit bei, solange die Ressource dieselbe bleibt. Eine neue UUID ist zulässig, wenn alle Verweise im Dokument auf sie zeigen. |
| `title` | E | Titel der Quelle |
| `description` | – | Kurzbeschreibung |
| `document-ids` | E, für Kataloge und Profile als Quelle | `document-id` des referenzierten Dokuments. Darüber bleibt die Quelle auch nach einem Umzug oder einer neuen Fassung der Datei auffindbar. |
| `props` | – | Optional `catalog_uuid` oder `profile_uuid` mit der UUID auf oberster Ebene der konkret referenzierten Fassung. Maßgebliche Familienkennung bleibt `document-ids`. |
| `rlinks[].href` | B | Relativer Pfad oder URL. Eine Ressource muss einen Inhalt bereitstellen. |
| `rlinks[].media-type` | E | Für OSCAL-Dokumente `application/oscal.catalog+json` oder `application/oscal.profile+json` |
| `rlinks[].hashes[].algorithm` | – | `MD5` |
| `rlinks[].hashes[].value` | – | Hexwert der Prüfsumme der exakten Datei |
| `remarks` | – | Ergänzung |

### 1.6 `links[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `href` | O | `#<uuid>` einer Ressource, `#<id>` einer Anforderung oder eine URL |
| `rel` | E | `reference` nur für Quellen: `#<uuid>` einer Ressource in `back-matter` oder eine URL. Verweise auf Anforderungen (`#<id>`) tragen nie `reference`, sondern `related`, `required` oder `moved-to`. |
| `text` | – | Anzeigetext |

### 1.7 Kennungen über Fassungen hinweg

Jedes Dokument hat zwei Kennungen: die `document-id` (siehe [1.4](#14-metadata)) bleibt über alle Fassungen gleich, die `uuid` auf oberster Ebene benennt genau eine Fassung und ist bei **jeder** inhaltlichen Änderung neu zu vergeben (UUID Version 4).

Vergeben Sie auch bei Änderungen von Hand eine neue Root-UUID. Bewahren Sie `document-ids`, Element-IDs und `alt-identifier` für dieselbe Dokumentfamilie bzw. dasselbe Element. Die Empfehlung zu Ressourcen-UUIDs steht in [1.5](#15-back-matterresources).

## 2. Katalog

Kataloge entstehen beim BSI oder gemeinsam mit ihm. Der Abschnitt dient dem Verständnis der Felder, auf die sich Profile und Komponentendefinitionen beziehen. Er gilt auch für aufgelöste Kataloge.

### 2.1 `catalog`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Dokumentfassung, neu bei jeder inhaltlichen Änderung, verschieden von der `document-id` |
| `metadata` | O | Siehe [1.4](#14-metadata) |
| `groups` | E | Praktiken und Themen |
| `controls` | – | Anforderungen ohne Gruppe |
| `back-matter` | – | Siehe [1.5](#15-back-matterresources) |

### 2.2 `groups[]`

Gruppen bilden definierte Kapitel des Dokumenetes ab, verschachtelte Gruppen Themen innerhalb des Kapitels. Bei den Gruppen auf oberster Ebene kann es sich um Praktiken handeln, oder um eine eigens für den Katalog definierte Kapitelstruktur.

| Feld | Pflicht | Definition |
|---|---|---|
| `id` | E | OSCAL-`id` der Gruppe. Zielbild `_<uuid>`. Eine Praktik (oberste Gruppe, deren UUID in `practices.csv` steht) hat die `id` `_<UUID der Praktik>`. |
| `class` | – | Token zur Einordnung |
| `title` | O | Titel |
| `props` | E | Siehe unten |
| `parts` | – | Part `overview` mit der Definition der Gruppe (`name`, `prose`). Weitere Parts bleiben erhalten. |
| `links` | – | Verweise, siehe [1.6](#16-links) |
| `groups` | – | Untergruppen |
| `controls` | – | Anforderungen |

| Prop | Pflicht | Definition |
|---|---|---|
| `label` | E | Lesbare Kennung. Oberste Gruppe: Kürzel, z. B. `ASST`; bei einer Praktik das Kürzel aus `practices.csv` (Spalte `Kürzel`), verwenden Sie dieses Kürzel bei der Einreichung. Untergruppe: Kennung der übergeordneten Gruppe und laufende Nummer, z. B. `ASST.7`. |
| `alt-identifier` | E | Stabile UUID der Gruppe, gleich der UUID in der `id` |
| `sort-id` | – | Sortierschlüssel |

Weitere Props einer Gruppe bleiben erhalten.

Ein `alt-identifier` bezeichnet genau eine Gruppe. Dieselbe Gruppe kann mit derselben UUID in mehreren aufgelösten Katalogen erscheinen. Er wird nie für eine andere Gruppe wiederverwendet, auch nicht für eine gleichnamige Untergruppe unter einer anderen Praktik. Die Kennung bleibt über alle Fassungen derselben Gruppe stabil.

### 2.3 `controls[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `id` | O | OSCAL-`id`, Ziel aller Verweise. Zielbild `_<uuid>`. |
| `class` | E | Name des Herkunftskatalogs als Token, z. B. `BSI-Stand-der-Technik-Kernel` |
| `title` | O | Titel |
| `params` | – | Parameter |
| `props` | E | Siehe unten |
| `links` | – | Quellen und Beziehungen zu anderen Anforderungen |
| `parts` | E | Inhalt. Bei zurückgezogenen Anforderungen entfällt das Feld. |
| `controls` | – | Verbesserungen (Enhancements) |

| Prop | `ns` | Pflicht | Definition |
|---|---|---|---|
| `label` | keiner | E | Lesbare Kennung, z. B. `ASST.7.2`. Ändert sich je Profil. |
| `alt-identifier` | keiner | E | Stabile UUID der Anforderung, gleich der UUID in der `id` |
| `sec_level` | `security_level.csv` | E | Sicherheitsniveau: `normal-SdT` oder `erhöht` |
| `effort_level` | `effort_level.csv` | E | Umsetzungsaufwand laut Vokabular |
| `tags` | `tags.csv` | – | Schlagwörter aus dem Vokabular, kommagetrennt in einem Prop je Anforderung. |
| `status` | keiner | – | `withdrawn` bei zurückgezogenen Anforderungen |
| `confidentiality`, `integrity`, `availability`, `authenticity` | `security_targets.csv` | – | Beitrag zum Schutzziel. Bestand; beim Auflösen unverändert zu übernehmen. |
| `threats` | `basethreats.csv` | – | Elementare Gefährdungen, kommagetrennt, z. B. `G 0.18, G 0.19`. Ein Prop je Anforderung. Auch Threat-Mappings schreiben die Gefährdungen in dieser Form. Beim Auflösen unverändert zu übernehmen. |
| `threat_id` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | – | Altbestand: frühere Schreibweise der Gefährdungs-IDs aus Threat-Mappings. Wird noch gelesen, für neue Inhalte `threats` verwenden. |
| `Taxonomy-L1` bis `Taxonomy-L4` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | – | Einordnung in die Produkttaxonomie, meist per Profil ergänzt |

Die Spalte `ns` nennt bei Vokabularen nur den Dateinamen. Den vollständigen Namespace zeigt [1.3](#13-namespaces).

Jede Anforderung wird in genau einem Quellkatalog gepflegt. Aufgelöste Kataloge können dieselbe Anforderung übernehmen. Als Kopie in einem anderen Quellkatalog gilt eine Anforderung, deren UUID (aus `uuid`, `alt-identifier` oder einer `id` der Form `_<uuid>`) schon zu einem anderen Katalog gehört, oder deren Aussage wortgleich in einem anderen Katalog steht. Für den Vergleich zählt der `statement`-Part mit seinen `item`-Parts in ihrer Reihenfolge. Groß- und Kleinschreibung, überzähliger Leerraum und gleichwertige Unicode-Schreibweisen bleiben dabei unberücksichtigt. Übernehmen Sie bestehende Anforderungen mit einem Profil, statt sie in einen eigenen Katalog zu kopieren.

### 2.4 `controls[].params[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `id` | O | OSCAL-`id`, im Dokument eindeutig. Zielbild `_<uuid>` mit eigener UUID des Parameters, im Bestand z. B. `asst.7.2-prm1`. Ziel von `param-id`. |
| `class` | – | Einordnung |
| `props` | E | `alt-identifier`: stabile UUID des Parameters, gleich der UUID in der `id` |
| `label` | E | Beschreibung für Menschen, z. B. `eine bestimmte Frist` |
| `usage` | – | Verwendungshinweis |
| `constraints` | – | Einschränkungen des Werts |
| `guidelines[].prose` | – | Hinweise zur Wertwahl |
| `values` | – | Vorbelegte Werte |
| `select` | – | Auswahl: `how-many` (`one` oder `one-or-more`) und `choice` |
| `remarks` | – | Ergänzung |

`values` und `select` schließen sich aus.

### 2.5 `controls[].parts[]`

| `name` | `id` | Definition |
|---|---|---|
| `statement` | `<control-id>_smt` | Der Anforderungstext. `prose` ist Markup-Text. |
| `item` | hierarchisch unter dem Statement | Aufzählungspunkt innerhalb des Statements, mit Prop `label` |
| `guidance` | `<control-id>_gdn` | Hinweis zur Umsetzung, empfohlen 100 bis 3000 Zeichen |
| `assessment-objective` | `<control-id>_obj` | Prüfziel, siehe [2.7](#27-prüfthematik-im-control-layer). Der frühere Name `objective` ist seit OSCAL 1.0.1 veraltet. |

Das Muster gilt auch für IDs im Zielbild: Zu einer Anforderung mit der `id` `_<uuid>` gehört das Statement `_<uuid>_smt`. Die Endung `_smt` ist die Konvention für neue IDs. Im veröffentlichten Kernel steht z. B. `ASST.7.2_stm`. Verweisen Sie mit `statement-id` immer auf die ID, die im Bezugskatalog tatsächlich steht.

### 2.6 Eigenschaften des Statements (Satzschablone)

Diese Props stehen am Part `statement`. Sie gliedern den Satz nach der Satzschablone. Pflicht sind sie nur bei Anforderungen im Satzschablonenformat.

| Prop | `ns` | Pflicht | Definition |
|---|---|---|---|
| `modal_verb` | `modal_verbs.csv` | B | Verbindlichkeit: `MUSS`, `SOLLTE` oder `KANN` |
| `action_word` | `action_words.csv` | B | Tätigkeit im Infinitiv |
| `result` | `result.csv` | B | Ergebnis |
| `result_specification` | `result.csv` | – | Präzisierung des Ergebnisses |
| `target_object_categories` | `target_object_categories.csv` | – | Zielobjekte, kommagetrennt |
| `documentation` | `documentation_guidelines.csv` | – | Empfohlene Dokumentation |
| `practice` | `practices.csv` | – | Praktik. Im Bestand meist aus der Gruppe abgeleitet. |

### 2.7 Prüfthematik im Control Layer

Prüfziele, Prüfanweisungen und Prüfobjekte können als Parts einer Anforderung beschrieben werden. Die folgenden Namen sind Werte von `part.name`, keine eigenständigen JSON-Felder:

| Part-Name | Bedeutung | Leitfrage |
|---|---|---|
| `assessment-objective` | Prüfziel(e), bei Bedarf weiter untergliedert | Was soll hinsichtlich der Anforderung festgestellt werden? |
| `assessment-method` | Methodenbezogene Prüfanweisung | Wie und mit welcher Methode soll geprüft werden? |
| `assessment-objects` | Prüfobjekte unter der zugehörigen Prüfanweisung | Woran beziehungsweise mit wem soll geprüft werden? |

Empfohlenes Grundmuster im Katalog:

```text
control
└─ parts
   ├─ assessment-objective
   │  └─ assessment-objective              optionale Untergliederung
   └─ assessment-method
      ├─ props
      │  └─ method = EXAMINE / INTERVIEW / TEST
      ├─ prose                            Inhalt der Prüfanweisung
      └─ parts
         └─ assessment-objects
```

Die Part-Namen gehören zum OSCAL-Namespace `http://csrc.nist.gov/ns/oscal`. Die Property `method` steht am Part `assessment-method` und verwendet den Namespace `http://csrc.nist.gov/ns/rmf`. Ihre Werte sind `EXAMINE` (Untersuchen), `INTERVIEW` (Befragen) oder `TEST` (Testen). Die gemeinsame Zugehörigkeit zu einem Control legt keine automatische Eins-zu-eins-Zuordnung zwischen Prüfzielen und Prüfanweisungen fest.

Beispiel: Das Prüfziel ist festzustellen, ob eine Sicherheitsrichtlinie vollständig und freigegeben ist. Die Prüfanweisung beschreibt den Abgleich mit den geforderten Inhalten und dem Freigabenachweis und trägt `method=EXAMINE`. Ihr untergeordneter Part `assessment-objects` benennt die Richtlinie und den Freigabenachweis.

Das Vokabular `assessment.csv` steht in der öffentlichen Bibliothek noch aus. Es beschreibt elf zusätzliche Prüfmethoden von Dokumentenprüfung bis Penetrationstest. Sie sind im Vokabular dem Prüffeld `assessment object / Prüfgegenstand` zugeordnet und gehören damit zu `assessment-objects`. Sie stellen keine eigenen Prüfziele (`assessment-objective`) dar. Parts, Properties und die drei Grundmethoden sind keine eigenen Einträge dieser CSV. Die Datei hat folgende Spalten:

| Spalte | Bedeutung |
|---|---|
| `Kürzel` | Stabiler maschinenlesbarer Code der Prüfmethoden-Option. |
| `Begriff` | Deutsche Bezeichnung. |
| `Definition` | Bedeutung und Vorgehensweise. |
| `Beispiel` | Veranschaulichung ohne zusätzliche verbindliche Prüfanforderung. |
| `OSCAL-Prüffelder` | Zugehöriges Prüffeld; für alle elf zusätzlichen Prüfmethoden `assessment object / Prüfgegenstand` (`assessment-objects`). |
| `OSCAL-Methode` | Passende Grundmethoden aus `EXAMINE`, `INTERVIEW` und `TEST`. Mehrere Werte werden mit einem Semikolon getrennt. |
| `UUID` | Eindeutiger, dauerhaft beizubehaltender Bezeichner des Vokabulareintrags. |

Nach Veröffentlichung der CSV steht eine Prüfmethode aus dem Vokabular als Prop am Part `assessment-objects`: Name `assessment-object`, Namespace `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces/assessment.csv`, Wert das `Kürzel`. Schreiben Sie den zugehörigen `Begriff` als eigenen Absatz in die `prose` des Parts. Für mehrere Vokabulareinträge setzen Sie je Eintrag ein Prop und schreiben je Begriff einen Absatz.

Die Spalte `OSCAL-Prüffelder` beschreibt die Zugehörigkeit zum Prüfgegenstand. `OSCAL-Methode` ordnet den Eintrag den passenden Grundmethoden zu. Die konkrete Prüfhandlung und ihre Grundmethode werden in der zugehörigen Prüfanweisung beschrieben. Zusammengesetzte Prüfungen können mehrere getrennt zu beschreibende Prüfhandlungen enthalten. Die CSV legt keine zusätzlichen OSCAL-Felder oder Properties und keine Reihenfolge oder UND-/ODER-Verknüpfung fest.

Der Control Layer beschreibt wiederverwendbare Prüfziele, Prüfanweisungen und geeignete Prüfobjekte. Der Assessment Plan legt die konkrete Prüfung einschließlich Umfang, ausgewählter Systeme, Personen, Stichproben und Ablauf fest. Die Assessment Results dokumentieren die Durchführung, Beobachtungen, tatsächlich genutzten Nachweise und Ergebnisse. Diese konkreten Prüfungsdaten sind keine Vokabulareinträge der CSV.

## 3. Profil

### 3.1 `profile`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Dokumentfassung, neu bei jeder inhaltlichen Änderung, verschieden von der `document-id` |
| `metadata` | O | Siehe [1.4](#14-metadata) |
| `imports` | O | Quellen und Auswahl |
| `merge` | E | Struktur des Ergebnisses |
| `modify` | – | Änderungen |
| `back-matter` | B | Enthält die Quellen der Importe |

### 3.2 `imports[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `href` | O | `#<uuid>` einer Ressource in `back-matter` |
| `include-all` | O, alternativ | `{}`: alle Anforderungen der Quelle |
| `include-controls` | O, alternativ | Auswahl einzelner Anforderungen |
| `exclude-controls` | – | Ausnahmen von der Auswahl |
| `*-controls[].with-ids` | O | Liste der `id`-Werte aus der Quelle |
| `*-controls[].with-child-controls` | E | `no` oder `yes`: Verbesserungen automatisch mit auswählen |

`matching` ist in OSCAL erlaubt, wird von uns aber nicht verwendet.

### 3.3 `merge`

Genau eine der drei Formen:

| Feld | Definition |
|---|---|
| `as-is` | `true`: Gliederung der Quelle bleibt erhalten |
| `flat` | `{}`: flache Liste ohne Gruppen |
| `custom.groups` | Eigene Kapitel |

`combine` ist in OSCAL 1.2.3 ohne `method` definiert und wird nicht verwendet. Weitere Felder unter `custom` sind nicht zulässig.

**`merge.custom.groups[]`:**

| Feld | Pflicht | Definition |
|---|---|---|
| `id` | E | Selbst vergebene OSCAL-`id` in der Form `_<uuid>` |
| `class` | – | Token zur Einordnung |
| `title` | O | Titel des Kapitels |
| `props` | E | `label` mit der lesbaren Kennung und `alt-identifier` mit der UUID aus der `id`. Verwenden Sie an Profilgruppen `ns: https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces`. Ohne Namespace lässt das NIST-Metaschema 1.2.3 beide Namen an Profilgruppen nicht zu. |
| `groups` | – | Unterkapitel |
| `insert-controls[].order` | – | `keep`, `ascending` oder `descending` |
| `insert-controls[].include-controls` | O | Anforderungen dieses Kapitels, Aufbau wie in [3.2](#32-imports) |

### 3.4 `modify.set-parameters[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `param-id` | O | `id` des Parameters in der Quelle |
| `values` | E | Neuer Wert oder neue Werte |
| `label` | – | Neue Bezeichnung des Parameters. Nicht als Kopie des Werts verwenden. |

### 3.5 `modify.alters[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `control-id` | O | `id` der Anforderung in der Quelle |
| `removes[].by-name` | – | Entfernt Parts dieses Namens, z. B. `guidance` |
| `adds[]` | – | Liste von Ergänzungen. Mindestens ein Eintrag, wenn das Feld vorhanden ist. |
| `adds[].position` | E | `ending` oder `starting` |
| `adds[].parts` | – | Neue Parts: `id`, `name`, `prose`, bei Statements auch `props` |
| `adds[].props` | – | Neue Eigenschaften der Anforderung |
| `adds[].links` | – | Neue Verweise |

## 4. Komponentendefinition

### 4.1 `component-definition`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Dokumentfassung, neu bei jeder inhaltlichen Änderung, verschieden von der `document-id` |
| `metadata` | O | Siehe [1.4](#14-metadata). `remarks` und `document-ids` sind Pflicht. |
| `import-component-definitions[].href` | – | `#<uuid>` einer Ressource, die eine andere Definition benennt |
| `components` | E | Komponenten |
| `capabilities` | – | Fähigkeiten |
| `back-matter` | B | Enthält die Bezugskataloge |

### 4.2 `components[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `type` | O | `software`, `hardware`, `service`, `policy`, `process-procedure`, `plan`, `guidance`, `standard`, `validation`, `physical` oder `interconnection` |
| `title` | O | Name (Markup-Zeile) |
| `description` | O | Was die Komponente ist (Markup-Text) |
| `purpose` | – | Zweck (Markup-Zeile) |
| `props` | E | `Taxonomy-L1` bis `Taxonomy-L4` |
| `links` | – | Verweise |
| `responsible-roles[].role-id` | O | Rolle aus `metadata.roles` |
| `responsible-roles[].party-uuids` | – | Parteien aus `metadata.parties` |
| `control-implementations` | B | Mindestens ein Eintrag |
| `remarks` | – | Ergänzung |

### 4.3 `control-implementations[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `source` | O | `#<uuid>` der Ressource des Bezugskatalogs |
| `description` | O | Überblick über die Umsetzung |
| `props` | – | Keine BSI-Eigenschaften zulässig |
| `set-parameters[].param-id` | O | `id` des Parameters im Bezugskatalog |
| `set-parameters[].values` | O | Werte |
| `set-parameters[].remarks` | – | Optionale OSCAL-Erläuterung. |
| `implemented-requirements` | O | Umsetzung je Anforderung |
| `links` | – | Quellen und Verweise |

### 4.4 `implemented-requirements[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `control-id` | O | Für NIST-konformes OSCAL die tatsächliche `id` der Anforderung in der Bezugsquelle. Die BSI-Kriterien für OSCAL-Artefakte akzeptieren auch den eindeutigen Control-Alias `_{alt-identifier}`, wenn das Prop die stabile UUID der Anforderung enthält. Der Alias ist NIST-konform, wenn er zugleich die tatsächliche `id` ist. |
| `description` | O, nicht leer (B) | Beschreibung der Umsetzung im Präsens |
| `props` | – | Nur `config-commands` |
| `links` | E | Belege, `rel: reference` |
| `set-parameters` | – | Wie in [4.3](#43-control-implementations), gilt vorrangig |
| `statements[].statement-id` | O | `id` des Statement-Parts im Bezugskatalog, z. B. `ASST.7.2_stm` im veröffentlichten Kernel |
| `statements[].uuid` | O | Stabile UUID |
| `statements[].description` | O | Umsetzung dieses Teils |
| `statements[].props` | – | Keine BSI-Eigenschaften zulässig |
| `statements[].remarks` | – | Ergänzung |
| `remarks` | – | Grenzen und Verantwortung der Betreibenden |

### 4.5 `capabilities[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `name` | O | Name der Fähigkeit |
| `description` | O | Beschreibung |
| `incorporates-components[].component-uuid` | O | UUID einer Komponente |
| `incorporates-components[].description` | O | Beitrag der Komponente |
| `props` | – | Eigenschaften |
| `control-implementations` | – | Wie in [4.3](#43-control-implementations) |
| `remarks` | – | Ergänzung |

## 5. Mapping Collection

Eine Mapping Collection ordnet Anforderungen eines Katalogs oder Profils denen eines anderen zu. Anleitung: [Mapping Collections erstellen](Anleitung-OSCAL-Mapping-Collections.md).

### 5.1 `mapping-collection`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Dokumentfassung, neu bei jeder inhaltlichen Änderung, verschieden von der `document-id` |
| `metadata` | O | Siehe [1.4](#14-metadata) |
| `provenance` | O | Herkunft der gesamten Sammlung, siehe [5.2](#52-provenance) |
| `mappings` | O | Eine Zuordnung je Paar aus Quelle und Ziel, siehe [5.3](#53-mappings) |
| `back-matter` | B | Enthält die Quellen und Ziele der Zuordnungen |

### 5.2 `provenance`

| Feld | Pflicht | Definition |
|---|---|---|
| `method` | O | Wie die Zuordnungen entstanden sind: `human` (von Hand), `automation` (maschinell) oder `hybrid` (maschinell vorgeschlagen, von Menschen geprüft) |
| `matching-rationale` | O | Worauf der Abgleich beruht: `syntactic` (Wortlaut), `semantic` (Bedeutung) oder `functional` (Wirkung). Kein Freitext. |
| `status` | O | `complete`, `not-complete`, `draft`, `deprecated` oder `superseded` |
| `mapping-description` | O | Zweck, Vorgehen und Leserichtung der Sammlung (Markup-Text) |
| `confidence-score` | – | Wie [5.4](#54-mappingsmaps) |
| `remarks` | – | Ergänzung |

### 5.3 `mappings[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `source-resource.type` | O | `catalog` oder `profile` |
| `source-resource.href` | O | `#<uuid>` der Ressource der Quelle in `back-matter` |
| `target-resource.type`, `target-resource.href` | O | Ebenso für das Ziel |
| `method`, `matching-rationale`, `status` | – | Wie in [5.2](#52-provenance), wenn diese Zuordnung von der Sammlung abweicht |
| `props` | – | `suggestion-mapping` (BSI), siehe [Abschnitt 6](#6-bsi-eigenschaften-im-überblick) |
| `mapping-description` | – | Beschreibung dieser Zuordnung |
| `confidence-score` | – | Wie [5.4](#54-mappingsmaps) |
| `source-gap-summary`, `target-gap-summary` | – | Nicht zugeordnete Anforderungen der Quelle bzw. des Ziels. Enthält `uuid` und `unmapped-controls[].with-ids`. Leiten Sie die Listen bei bekannter Quelle und bekanntem Ziel aus den `maps` ab. |
| `maps` | O | Die einzelnen Zuordnungen |
| `links` | – | Verweise, auch auf andere `mappings` derselben Sammlung (`#<uuid>`) |
| `remarks` | – | Ergänzung |

### 5.4 `mappings[].maps[]`

| Feld | Pflicht | Definition |
|---|---|---|
| `uuid` | O | Stabile UUID |
| `relationship` | O | Beziehung, gelesen als „Quelle [Beziehung] Ziel“: `equal-to`, `equivalent-to`, `subset-of`, `superset-of`, `intersects-with` oder `no-relationship` |
| `sources[]`, `targets[]` | O | Mindestens je ein Eintrag |
| `sources[].type`, `targets[].type` | O | `control` oder `statement` |
| `sources[].id-ref`, `targets[].id-ref` | O | `id` der Anforderung oder des Statement-Parts, exakt wie in der Quelle oder dem Ziel |
| `sources[].props`, `targets[].props` | E | `alt-identifier` mit der stabilen UUID der Anforderung, wenn der Katalog eine trägt |
| `matching-rationale` | – | Wie in [5.2](#52-provenance), für diese eine Zuordnung |
| `confidence-score` | – | Entweder `{"percentage": <0 bis 1>}` oder `{"category": "high"}`; Kategorien `high`, `medium`, `low`, `unspecified` |
| `props` | – | `method` (BSI) mit `human`, `automation` oder `hybrid`, siehe [Abschnitt 6](#6-bsi-eigenschaften-im-überblick) |
| `remarks` | – | Begründung, vor allem bei `subset-of`, `superset-of` und `intersects-with` |

`qualifiers`, `coverage` und `links` an einzelnen `maps` sind in OSCAL erlaubt, werden von uns aber nicht ausgewertet.

## 6. BSI-Eigenschaften im Überblick

Alle Eigenschaften dieser Tabelle stehen im Namespace `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces`. `Taxonomy-L1` bis `Taxonomy-L4` dürfen stattdessen den Namespace ihres Vokabulars tragen, `method` am Part `assessment-method` steht in `http://csrc.nist.gov/ns/rmf`.

| Name | Katalog-Metadaten | Profil-Metadaten | Komponentendefinition | Mapping Collection | Definition |
|---|---|---|---|---|---|
| `scope` | – | – | `metadata` | – | `#<uuid>` der Ressource des Bezugskatalogs |
| `scope_target_audience` | ja | ja | `metadata` | – | Zielgruppe, Freitext, ein Prop. Empfohlene Begriffe: Bundesbehörden, Landesbehörden, KRITIS, KMU, Verbraucher. |
| `scope_implements_norm` | ja | ja | `metadata` | – | Umgesetzte Norm |
| `scope_product` | ja | ja | `metadata` | – | Betrachtete Produkte |
| `scope_security_level` | ja | ja | nicht zulässig | – | Sicherheitsniveau, Freitext |
| `scope-target-objects` | – | ja | nicht zulässig | – | Zielobjekte, kommagetrennt |
| `chapters-structure` | – | ja | nicht zulässig | – | `AS-IS`, `FLAT` oder `CUSTOM` |
| `export-tool` | ja | ja | `metadata` | `metadata` | Technische Herkunftsangabe für die interne Bibliothek. |
| `review-status` | ja | ja | `metadata` | `metadata` | `draft`, `in_review` oder `approved`. Der Status `approved` wird nur vom BSI vergeben. |
| `Taxonomy-L1` bis `Taxonomy-L4` | an Anforderungen | über `alters` | an `components` | – | Einordnung in die Produkttaxonomie, Werte aus den Dateien `L1-` bis `L4-` |
| `config-commands` | – | – | an `implemented-requirements` | – | Befehl oder Konfigurationsausschnitt |
| `catalog_uuid`, `profile_uuid` | an Ressourcen, optional | an Ressourcen, optional | an Ressourcen, optional | an Ressourcen, optional | UUID auf oberster Ebene des tatsächlich referenzierten Katalogs bzw. Profils. Sie identifiziert die konkrete Fassung. Maßgebliche Familienkennung ist die Kennung in `document-ids`. |
| `method` | – | – | – | an `maps` | Herkunft dieser einen Zuordnung: `human`, `automation` oder `hybrid`. OSCAL kennt `method` nur für die ganze Zuordnung, nicht für einzelne `maps`. |
| `suggestion-mapping` | – | – | – | an `mappings` | Nur technisch: `true` kennzeichnet eine maschinell erzeugte Vorschlags-Zuordnung, die noch geprüft wird. Nicht selbst setzen. |
| `threat_id` | an Anforderungen | – | – | – | Altbestand, siehe [2.3](#23-controls). Neue Inhalte verwenden `threats`. |
| `export-completeness` | – | `metadata` | – | – | Nur technisch: `selection-only` kennzeichnet ein Profil ohne Änderungsteil. Nicht selbst setzen. |
| `language` | `metadata` | `metadata` | `metadata` | `metadata` | Sprache des Inhalts als ISO-639-1-Code, z. B. `de` oder `en`. Ohne die Eigenschaft ist die Sprache nicht angegeben. |
| `keywords` | `metadata` | `metadata` | `metadata` | `metadata` | Schlagwörter zur Einordnung des Dokuments, kommagetrennt in **einer** Eigenschaft, z. B. `VPN, IPsec, Fernzugriff`. Die Suche gewichtet sie höher als Titel und Text. |
| `threat-mapping-scope` | an Ressourcen | – | – | – | Nur technisch: kennzeichnet die Ressource, über die ein Gefährdungsmapping im Katalog auf seinen Bezugskatalog verweist. Nicht selbst setzen. |
| `label-normalization` | `metadata`, optional | – | – | – | Interne Angabe. `true` oder `false` bezeichnet, ob die Labels der Untergruppen und Anforderungen nach ihrer Position nummeriert werden. Das Kürzel einer obersten Gruppe bleibt, wie es gesetzt ist. |

Die Gruppen-Properties `label` und `alt-identifier` im BSI-Namespace sind für eigene Profilgruppen und Kataloggruppen zugelassen. Das [Overlay-Schema](../schemas/bsi_oscal_overlay_schema.json) prüft registrierte Namen und Namespace-Formen sowie die Platzierung an bestimmten Ebenen der Komponentendefinition. Die übrigen Platzierungen in dieser Tabelle sind Bibliothekskonventionen. Die Prüfung umfasst weder Vokabulardateien und ihre Werte noch dateiübergreifende Referenzen. Bei Komponentendefinitionen verlangt das Overlay mindestens einen passenden Dokument-ID-Eintrag. Die Bibliothekskonvention sieht genau einen vor.

## 7. Nicht verwenden

| Feld oder Wert | Grund | Stattdessen |
|---|---|---|
| `merge.combine.method` | In OSCAL 1.2.3 ungültig | Weglassen |
| `merge.custom.add-enhancements`, `merge.custom.control` | Nicht OSCAL-konform | Verbesserungen im Quellkatalog pflegen |
| `Keywords` (großgeschrieben), `keywords` ohne `ns` oder mit anderem Namespace | Alte Schreibweisen | `keywords` mit `ns: https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` |
| `norm`, `product`, `scope-audience`, `scope-norm`, `scope-product`, `target-audience` | Alte Schreibweisen | `scope_*` |
| `de-title`, `source-standard` ohne `ns` | Keine OSCAL-Eigenschaften | Nicht verwenden |
| `attachment:`-Links | Kein auflösbarer Verweis | Relativer Pfad oder URL |
| Freitext in `matching-rationale` | In OSCAL 1.2.3 ungültig | `syntactic`, `semantic` oder `functional` |
| `manual`, `auto`, `ai-assisted` als `method` | Keine OSCAL-Werte | `human`, `automation`, `hybrid` |
| Part-Name `objective` | Seit OSCAL 1.0.1 veraltet | `assessment-objective` |
| `label` in `set-parameters` von Komponentendefinitionen | In OSCAL dort nicht vorhanden | Weglassen |
