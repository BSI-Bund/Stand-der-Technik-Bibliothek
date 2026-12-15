# Anleitung: OSCAL-Profile erstellen

Diese Anleitung beschreibt, wie ein OSCAL-Profile erstellt wird, das aus den Katalogen der Stand-der-Technik-Bibliothek eine eigene Auswahl von Anforderungen bildet. Sie richtet sich an Institutionen, die Inhalte beitragen möchten. Eine allgemeine Einführung bietet das [OSCAL Profile-Tutorial von NIST](https://pages.nist.gov/OSCAL/learn/tutorials/control/basic-profile/).

## 1. Was Sie liefern

| Artefakt | Wer erstellt es? |
|---|---|
| OSCAL-Profil (`<Name>-profile.json`) | Sie |
| Aufgelöster Katalog (`<Name>-resolved_catalog.json`) | Das BSI, aus Ihrem Profile (siehe [Abschnitt 9](#9-der-aufgelöste-katalog)) |

Ein Profile enthält keine eigenen Anforderungstexte. Es verweist auf OSCAL Kataloge als Quelle und legt fest:

- welche Anforderungen ausgewählt werden,
- in welcher Struktur sie erscheinen,
- welche Parameterwerte, Hinweise, Eigenschaften und Verweise sich gegenüber dem Quellkatalog ändern.

Für die Einreichung gelten die gemeinsamen Vorgaben aus dem [OSCAL-Feldanhang](OSCAL-Felder-BSI.md) und die Prüfschritte in [Abschnitt 7](#7-prüfen).

## 2. Vorbereitung

Legen Sie bereit:

| Was | Wo |
|---|---|
| NIST-Schema für Profile | [`oscal_profile_schema.json` (1.2.3)](https://github.com/usnistgov/OSCAL/releases/download/v1.2.3/oscal_profile_schema.json) |
| BSI-Overlay-Schema | [`documentation/schemas/bsi_oscal_overlay_schema.json`](../schemas/bsi_oscal_overlay_schema.json) |
| Kontrollierte Vokabulare | [`documentation/namespaces/`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/documentation/namespaces/readme.md) |
| Quellkatalog | [`control_layer/`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/control_layer), z. B. [`Kernel/BSI-Stand-der-Technik-Kernel-catalog.json`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json) |

Klären Sie außerdem den Geltungsbereich: Das Profil muss zum gemeinsamen Geltungsbereich seiner Quellen passen. 

### Drei Regeln für Bezeichner

1. **Übernehmen Sie `id` exakt aus dem Quellkatalog.** Das gilt für `with-ids`, `control-id` und `param-id` in NIST-konformen Profilen. Für Control-Verweise akzeptieren die BSI-Kriterien für OSCAL-Artefakte auch einen eindeutigen Alias aus `_` und der UUID im `alt-identifier`. Ein solcher Alias muss für die NIST-konforme Verarbeitung der tatsächlichen `id` zugeordnet sein.
2. **Verwechseln Sie `id` nicht mit `label`.** `label` ist die Anzeige für Menschen und kann sich je Profil unterscheiden. Im VPN-Profil hat die Anforderung mit der `id` `ARCH.2.2.1` das `label` `VPN.1.1`. Für NIST-konforme Verweise verwenden Sie die `id`.
3. **Rechnen Sie mit beiden ID-Formen.** Das Zielbild für Anforderungen, Gruppen und Parameter ist `_<uuid>` als `id`. Jedes Element hat dabei seine eigene UUID, und diese steht auch im Prop `alt-identifier`. Anforderungen und Gruppen tragen ihre lesbare Kennung im Prop `label`. Bei Parametern bleibt das Feld `label` die Beschreibung des erwarteten Werts. Der heutige Bestand verwendet noch überwiegend lesbare IDs wie `ASST.7.2` oder `asst.7.2-prm1`. Bauen Sie deshalb nie Logik auf die Form einer ID. IDs, die Sie selbst neu vergeben, erhalten die Zielform.

## 3. Aufbau eines Profils

```text
profile
├── uuid            Kennung dieser Dokumentfassung
├── metadata        Titel, Identität, Geltungsbereich, Urheber
├── imports         Quellkataloge und Auswahl
├── merge           Struktur des Ergebnisses
├── modify          Parameterwerte und Änderungen an Anforderungen
└── back-matter     Quellkataloge und weitere Quellen
```

`uuid`, `metadata` und `imports` verlangt OSCAL. Die Abschnitte `merge`, `modify` und `back-matter` sind dort optional, im Bestand aber üblich: `merge` legen Sie immer fest, und `back-matter` brauchen Sie, weil jeder Import darauf verweist.

## 4. Schritt für Schritt

### Schritt 1: Datei anlegen

Legen Sie die Datei nach folgendem Muster ab:

```text
control_layer/<Produkt>/sources/profiles/<Name>-profile.json
```

Die Endung `-profile.json` ist verbindlich und klein zu schreiben. Das Produktverzeichnis stimmen wir bei der Aufnahme mit Ihnen ab ([Abschnitt 8](#8-aufnahme-in-die-bibliothek)).

### Schritt 2: Identität festlegen

Jedes Profil trägt zwei unterschiedliche UUIDs:

| Feld | Bedeutung | Änderung |
|---|---|---|
| `profile.uuid` | Diese konkrete Dokumentfassung | Neu bei **jeder** inhaltlichen Änderung |
| `metadata.document-ids[].identifier` | Das Dokument über alle Fassungen hinweg | **Nie**, auch nicht bei neuen Versionen |

Beide Werte müssen verschieden sein. Verwenden Sie zufällige UUIDs der Version 4 (`uuid4`). Vergeben Sie die neue `uuid` auch bei Änderungen von Hand ([Anhang, 1.7](OSCAL-Felder-BSI.md#17-kennungen-über-fassungen-hinweg)). `document-ids` enthält genau einen Eintrag:

```json
"document-ids": [
  {
    "scheme": "https://www.ietf.org/rfc/rfc9562",
    "identifier": "5d0c7b3e-48a9-4a6f-9b12-e3f6a1c8d702"
  }
]
```

Verwenden Sie diese Schreibweise für neue Dateien.

### Schritt 3: Metadaten füllen

| Feld | Vorgabe |
|---|---|
| `title` | Sprechender Titel, z. B. `Stand der Technik VPN` |
| `last-modified` | Zeitpunkt der letzten Änderung in UTC, ganze Sekunden: `2026-11-04T12:00:00Z` |
| `version` | Wie die Version geführt wird, zeigt ihre Schreibweise: Zeitstempel (gleich `last-modified`), `autosemver-1.0.0` (bei jeder Veröffentlichung automatisch erhöht) oder frei gewählt, z. B. `1.0.0`. Details im [Anhang, Abschnitt 1.4](OSCAL-Felder-BSI.md#14-metadata). |
| `oscal-version` | `1.2.3` |
| `remarks` | Geltungsbereich in Prosa: Was ist erfasst, was ausdrücklich nicht? |
| `roles`, `parties`, `responsible-parties` | Urheber in der Rolle `creator` (siehe unten) |
| `props` | Geltungsbereich und Status (siehe unten) |

**Urheber.** Tragen Sie die urhebende Organisation als `party` vom Typ `organization` mit derselben UUID in allen Dokumenten ein. Für die Einreichung ist das freigegebene externe Funktionspostfach Pflicht. Veröffentlichte Dateien verwenden ausschließlich die externe Adresse. Fehlt sie, bleiben als Autorenangaben UUID und Organisationsname erhalten. [Feldanhang §1.4](OSCAL-Felder-BSI.md#14-metadata)

**Eigenschaften (`props`):**

| Name | `ns` | Inhalt | Status |
|---|---|---|---|
| `scope_target_audience` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Zielgruppe als Freitext, ein Prop | empfohlen |
| `scope_implements_norm` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Umgesetzte Norm | optional |
| `scope_product` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Betrachtete Produkte | empfohlen |
| `scope_security_level` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Sicherheitsniveau | optional |
| `scope-target-objects` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Zielobjekte aus [`target_object_categories.csv`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/documentation/namespaces/target_object_categories.csv), kommagetrennt | wenn zutreffend |
| `chapters-structure` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | `AS-IS`, `FLAT` oder `CUSTOM`, passend zu `merge` | empfohlen |
| `review-status` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | `draft`, oder das Prop weglassen | optional |
| `language` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Sprache des Inhalts als ISO-639-1-Code, z. B. `de` oder `en` | empfohlen |
| `keywords` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Schlagwörter, kommagetrennt in einer Eigenschaft | optional |
| `export-tool` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Interne Herkunftsangabe | optional |

Der Wert `approved` entsteht erst im Review des BSI, setzen Sie ihn nicht selbst.

> [!IMPORTANT]
> Namespaces werden als exakte Zeichenkette verglichen. BSI- und Vokabular-Eigenschaften stehen immer in unseren Namespaces ([Anhang, Abschnitt 1.3](OSCAL-Felder-BSI.md#13-namespaces)). Verwenden Sie für neue Inhalte die aktuellen URLs. Das Overlay akzeptiert alte BSI-Aliasse für Bestandsdaten und weist versionierte OSCAL-Namespaces wie `http://csrc.nist.gov/ns/oscal/1.0` zurück. Ein BSI-Prop ohne `ns` gilt als OSCAL-Prop und führt zu einem Fehler.

### Schritt 4: Quellkatalog einbinden

Ein Import verweist immer auf eine `back-matter`-Ressource, nicht direkt auf eine Datei:

```json
"imports": [
  {
    "href": "#3f0e8a52-6c47-4b19-8d2e-91c7a5e0d3b4",
    "include-controls": [
      { "with-child-controls": "no", "with-ids": ["ASST.7.2"] }
    ]
  }
]
```

Die Ressource beschreibt die Quelle. Tragen Sie die `document-id` des Quellkatalogs ein, damit er auch nach einem Umzug der Datei auffindbar bleibt:

```json
{
  "uuid": "3f0e8a52-6c47-4b19-8d2e-91c7a5e0d3b4",
  "title": "BSI Stand der Technik Kernel",
  "document-ids": [
    {
      "scheme": "https://www.ietf.org/rfc/rfc9562",
      "identifier": "870cdae4-9c16-4e96-a357-40b02c02b34c"
    }
  ],
  "rlinks": [
    {
      "href": "https://raw.githubusercontent.com/BSI-Bund/Stand-der-Technik-Bibliothek/685defc38c3ecbe5534bee922244c4b105c7d218/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json",
      "media-type": "application/oscal.catalog+json"
    }
  ]
}
```

- Das Beispiel verwendet die Rohdatei des öffentlichen Kernels, festgelegt auf einen Commit. In der Bibliothek verwenden Sie einen relativen Pfad. Aus `control_layer/<Produkt>/sources/profiles/` führen `../../../` nach `control_layer/`.
- `hashes` ist optional. Wenn Sie eine Prüfsumme angeben, verwenden Sie `"algorithm": "MD5"` und den Hexwert der exakten Datei.
- Auch ein anderes Profil kann Quelle sein. Dann lautet `media-type` `application/oscal.profile+json`, und das rlink zeigt auf dessen `-profile.json`. Zirkuläre Importe sind nicht erlaubt.

### Schritt 5: Anforderungen auswählen

Listen Sie die Anforderungen mit `with-ids` auf:

```json
"include-controls": [
  {
    "with-child-controls": "no",
    "with-ids": ["ASST.7.2", "ASST.7.2.1", "ASST.7.3", "ASST.7.3.1"]
  }
]
```

Weitere zulässige Formen:

| Ziel | Form |
|---|---|
| Ganzen Katalog übernehmen | `"include-all": {}` statt `include-controls` |
| Einzelne Anforderungen ausschließen | zusätzlich `"exclude-controls": [{ "with-ids": ["ASST.7.3.1"] }]` |

Verwenden Sie `with-ids`, nicht `matching`: Muster hängen von der Form der ID ab und brechen mit dem Wechsel auf `_<uuid>`.

Wählen Sie außerdem keine zurückgezogenen Anforderungen aus (`status` = `withdrawn`). Verweist eine Anforderung mit `rel: "required"` auf eine andere, müssen Sie diese nicht mit auswählen. Prüfen Sie aber bewusst, ob sie für Ihr Profil außerhalb des Geltungsbereichs liegt.

### Schritt 6: Struktur festlegen

| Struktur | `merge` | `chapters-structure` |
|---|---|---|
| Gliederung des Quellkatalogs beibehalten | `{ "as-is": true }` | `AS-IS` |
| Flache Liste ohne Gruppen | `{ "flat": {} }` | `FLAT` |
| Eigene Kapitel | `{ "custom": { "groups": [ ... ] } }` | `CUSTOM` |

Eigene Kapitel sehen so aus:

```json
"merge": {
  "custom": {
    "groups": [
      {
        "id": "_9a4e1f6c-7d32-4b58-8c01-5e2f7a3b6d94",
        "title": "Aufbewahrung",
        "props": [
          {
            "name": "label",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "AUF.1"
          },
          {
            "name": "alt-identifier",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "9a4e1f6c-7d32-4b58-8c01-5e2f7a3b6d94"
          }
        ],
        "insert-controls": [
          {
            "order": "keep",
            "include-controls": [
              {
                "with-child-controls": "no",
                "with-ids": [
                  "ASST.7.2",
                  "ASST.7.2.1"
                ]
              }
            ]
          }
        ]
      },
      {
        "id": "_1c7b3d58-e6a0-4f29-b3d7-8f04c2a96e15",
        "title": "Löschung",
        "props": [
          {
            "name": "label",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "AUF.2"
          },
          {
            "name": "alt-identifier",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "1c7b3d58-e6a0-4f29-b3d7-8f04c2a96e15"
          }
        ],
        "insert-controls": [
          {
            "order": "keep",
            "include-controls": [
              {
                "with-child-controls": "no",
                "with-ids": [
                  "ASST.7.3",
                  "ASST.7.3.1"
                ]
              }
            ]
          }
        ]
      }
    ]
  }
}
```

Jede ausgewählte Anforderung muss in genau einer Gruppe erscheinen. Die `id` einer Gruppe vergeben Sie selbst als `_<uuid>`. Dieselbe UUID steht im Prop `alt-identifier`, die lesbare Kennung im Prop `label`. Verwenden Sie für beide Eigenschaften an Profilgruppen den BSI-Namespace wie im Beispiel. Das BSI-Overlay 1.5.0 akzeptiert diese Eigenschaften auch in Untergruppen und in den daraus erzeugten Kataloggruppen. Ohne `ns` gilt der OSCAL-Namespace. Das NIST-Metaschema 1.2.3 lässt dort an Profilgruppen nur `marking` zu.

> [!WARNING]
> Verwenden Sie `combine` nicht. Die Form `"combine": { "method": "use-first" }` älterer Profile ist in OSCAL 1.2.3 ungültig. Das vollständige Beispiel in [Abschnitt 6](#6-vollständiges-beispiel) dient als Vorlage.

### Schritt 7: Anforderungen anpassen

Alle Änderungen stehen in `modify`. Wenn Sie nichts anpassen, lassen Sie den Abschnitt weg.

**Parameter setzen.** Parameter-IDs finden Sie im Quellkatalog unter `controls[].params[].id`:

```json
"set-parameters": [
  { "param-id": "asst.7.2-prm1", "values": ["zehn Jahre"] }
]
```

Verwenden Sie einen Eintrag je Parameter. Mehrere Werte in `values` sind nur sinnvoll, wenn der Parameter eine Mehrfachauswahl definiert (`select.how-many` = `one-or-more`). `label` und `usage` ergänzen Sie nur, wo der Parameter im Quellkatalog keine hat; ein vorhandener Text bleibt, wie die Autorin oder der Autor des Katalogs ihn geschrieben hat. `constraints` und `guidelines` kommen zu denen des Katalogs hinzu. Mit `select` schränken Sie die erlaubte Auswahl ein: Sie dürfen Auswahlmöglichkeiten weglassen, aber keine hinzufügen, und aus `one` wird kein `one-or-more`.

**Die übrigen Änderungen** stehen je Anforderung in `alters`:

| Ziel | `removes` | `adds` |
|---|---|---|
| Hinweis ersetzen | `{ "by-name": "guidance" }` | Part mit `name: guidance` und `id: <control-id>_gdn` |
| Hinweis ergänzen | keins | Part mit `name: guidance` und neuer `id`, z. B. `<control-id>_gdn2` |
| Verbindlichkeit ändern | `{ "by-name": "statement" }` | Vollständiger Statement-Part mit neuer `prose` und angepasstem `modal_verb`, alle übrigen Props übernommen |
| Eigenschaft ergänzen | keins | `props` |
| Quelle verlinken | keins | `links` mit `rel: reference` und `href: #<ressourcen-uuid>` |
| Beispiel ergänzen | keins | Part mit `name: example`, `title` und/oder `prose`; vorhandene Beispiele bleiben |
| Prüfmethode ergänzen (nur wenn die Anforderung keine Prüfmethode und keine Prüfobjekte hat) | keins | Part mit `name: assessment-method`, eigener `id` und Prop `method` (`EXAMINE`, `INTERVIEW` oder `TEST`, Namespace `http://csrc.nist.gov/ns/rmf`); Prüfobjekte als Unter-Part `name: assessment-objects` |
| Prüfobjekte ergänzen (nur wenn die Anforderung noch keine hat) | keins | `by-id` mit der `id` der vorhandenen Prüfmethode und ein Part mit `name: assessment-objects` |

Beispiel, das einen Hinweis ersetzt, eine Eigenschaft ergänzt und eine Quelle verlinkt:

```json
{
  "control-id": "ASST.7.3",
  "removes": [
    {
      "by-name": "guidance"
    }
  ],
  "adds": [
    {
      "position": "ending",
      "parts": [
        {
          "id": "ASST.7.3_gdn",
          "name": "guidance",
          "prose": "Wählen Sie für SSD-Speicher ein Bereinigungsverfahren, das zum Gerät und zur Vertraulichkeit der Daten passt. Prüfen Sie beim kryptografischen Löschen, ob die Voraussetzungen des Verfahrens erfüllt sind."
        }
      ]
    },
    {
      "position": "ending",
      "props": [
        {
          "name": "Taxonomy-L1",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Protect"
        }
      ]
    },
    {
      "position": "ending",
      "links": [
        {
          "href": "#c8a1d7e6-05f2-4e3a-b6c9-2d4f7e8a1b30",
          "rel": "reference",
          "text": "NIST SP 800-88 Rev. 2"
        }
      ]
    }
  ]
}
```

Beachten Sie dabei:

- `position: ending` belässt den Anforderungstext vor dem Hinweis.
- `Taxonomy-L1` bis `Taxonomy-L4` setzen Sie gemeinsam, mit Werten aus den Taxonomie-Vokabularen. Die Dateien `L1-…csv` bis `L4-…csv` stehen in der öffentlichen Bibliothek noch aus. Das Beispiel zeigt eine Ebene zur Veranschaulichung.
- Zusätzliche Tags setzen Sie mit `adds.props` in einem `tags`-Prop mit kommagetrennten Werten. Tags des Quellkatalogs bleiben dabei erhalten.
- Hinweistexte sollten 100 bis 3000 Zeichen lang sein. In Anforderungstexten (`statement`) sind die Zeichen `! ? * | + \ / &` nicht erlaubt; ausgenommen ist die Bezeichnung `Grundschutz++`. Beide Felder sind Markdown nach dem OSCAL-Markup-Format, HTML ist nicht erlaubt.
- Parameter-Platzhalter wie `{{ insert: param, asst.7.2-prm1 }}` müssen beim Ersetzen eines Statements erhalten bleiben.

### Schritt 8: Weitere Quellen eintragen

Jedes `href` der Form `#<uuid>` braucht eine passende Ressource in `back-matter`.resources`. Eine Ressource braucht `uuid`, `title` und ein `rlinks`-Element:

```json
{
  "uuid": "c8a1d7e6-05f2-4e3a-b6c9-2d4f7e8a1b30",
  "title": "NIST SP 800-88 Rev. 2 Guidelines for Media Sanitization",
  "rlinks": [
    { "href": "https://csrc.nist.gov/pubs/sp/800/88/r2/final" }
  ]
}
```

## 5. Verbesserungen (Enhancements)

Verbesserungen sind Anforderungen, die in OSCAL unter einer anderen Anforderung verschachtelt sind (`controls` in `control`). Im Kernel ist `ASST.7.2.1` eine Verbesserung von `ASST.7.2`. Fehlt eine Verbesserung in der Quelle, schreiben Sie an stand-der-technik@bsi.bund.de.

## 6. Vollständiges Beispiel

Das folgende Profil wurde gegen das NIST-Schema 1.2.3, das BSI-Overlay und den Kernel-Katalog geprüft. Vergeben Sie bei eigener Verwendung eigene Dokument- und Elementkennungen. Übernehmen Sie die Dokumentkennung des Quellkatalogs aus dessen Metadaten.

```json
{
  "profile": {
    "uuid": "b4e2c7a1-93d6-4f08-a1c5-6e7d2f90b8c3",
    "metadata": {
      "title": "Stand der Technik Aufbewahrung und Löschung",
      "last-modified": "2026-11-04T12:00:00Z",
      "version": "1.0.0",
      "oscal-version": "1.2.3",
      "document-ids": [
        {
          "scheme": "https://www.ietf.org/rfc/rfc9562",
          "identifier": "5d0c7b3e-48a9-4a6f-9b12-e3f6a1c8d702"
        }
      ],
      "props": [
        {
          "name": "scope_target_audience",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Betreibende Organisationen und Informationssicherheitsbeauftragte"
        },
        {
          "name": "scope_product",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Datenträger, Archivsysteme und Löschwerkzeuge"
        },
        {
          "name": "scope_security_level",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Stand der Technik für normalen Schutzbedarf"
        },
        {
          "name": "chapters-structure",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "AS-IS"
        },
        {
          "name": "review-status",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "draft"
        },
        {
          "name": "language",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "de"
        },
        {
          "name": "keywords",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Aufbewahrung, Löschung, Datenträger"
        }
      ],
      "roles": [
        {
          "id": "creator",
          "title": "Creator"
        }
      ],
      "parties": [
        {
          "uuid": "7f6d0c54-2a1e-4c3b-9e57-3d1b8a6f4c21",
          "type": "organization",
          "name": "Beispiel-Community e. V.",
          "email-addresses": [
            "oscal@example.org"
          ]
        }
      ],
      "responsible-parties": [
        {
          "role-id": "creator",
          "party-uuids": [
            "7f6d0c54-2a1e-4c3b-9e57-3d1b8a6f4c21"
          ]
        }
      ],
      "remarks": "Dieses Profil wählt die Anforderungen an Aufbewahrung und Löschung von Daten aus dem Kernel aus. Nicht betrachtet werden Archivierungspflichten einzelner Branchen."
    },
    "imports": [
      {
        "href": "#3f0e8a52-6c47-4b19-8d2e-91c7a5e0d3b4",
        "include-controls": [
          {
            "with-child-controls": "no",
            "with-ids": [
              "ASST.7.2",
              "ASST.7.2.1",
              "ASST.7.3",
              "ASST.7.3.1"
            ]
          }
        ]
      }
    ],
    "merge": {
      "as-is": true
    },
    "modify": {
      "set-parameters": [
        {
          "param-id": "asst.7.2-prm1",
          "values": [
            "zehn Jahre"
          ]
        }
      ],
      "alters": [
        {
          "control-id": "ASST.7.3",
          "removes": [
            {
              "by-name": "guidance"
            }
          ],
          "adds": [
            {
              "position": "ending",
              "parts": [
                {
                  "id": "ASST.7.3_gdn",
                  "name": "guidance",
                  "prose": "Wählen Sie für SSD-Speicher ein Bereinigungsverfahren, das zum Gerät und zur Vertraulichkeit der Daten passt. Prüfen Sie beim kryptografischen Löschen, ob die Voraussetzungen des Verfahrens erfüllt sind."
                }
              ]
            },
            {
              "position": "ending",
              "props": [
                {
                  "name": "Taxonomy-L1",
                  "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
                  "value": "Protect"
                }
              ]
            },
            {
              "position": "ending",
              "links": [
                {
                  "href": "#c8a1d7e6-05f2-4e3a-b6c9-2d4f7e8a1b30",
                  "rel": "reference",
                  "text": "NIST SP 800-88 Rev. 2"
                }
              ]
            }
          ]
        },
        {
          "control-id": "ASST.7.2",
          "adds": [
            {
              "position": "ending",
              "parts": [
                {
                  "id": "ASST.7.2_gdn2",
                  "name": "guidance",
                  "prose": "Gesetzliche Aufbewahrungsfristen gehen dem hier gesetzten Wert vor. Prüfen Sie deshalb vor jeder Löschung, ob für die betroffenen Daten eine längere Frist gilt."
                }
              ]
            }
          ]
        }
      ]
    },
    "back-matter": {
      "resources": [
        {
          "uuid": "3f0e8a52-6c47-4b19-8d2e-91c7a5e0d3b4",
          "title": "BSI Stand der Technik Kernel",
          "document-ids": [
            {
              "scheme": "https://www.ietf.org/rfc/rfc9562",
              "identifier": "870cdae4-9c16-4e96-a357-40b02c02b34c"
            }
          ],
          "rlinks": [
            {
              "href": "https://raw.githubusercontent.com/BSI-Bund/Stand-der-Technik-Bibliothek/685defc38c3ecbe5534bee922244c4b105c7d218/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json",
              "media-type": "application/oscal.catalog+json",
              "hashes": [
                {
                  "algorithm": "MD5",
                  "value": "ce27a49609faf56be050cf4957ceb232"
                }
              ]
            }
          ]
        },
        {
          "uuid": "c8a1d7e6-05f2-4e3a-b6c9-2d4f7e8a1b30",
          "title": "NIST SP 800-88 Rev. 2 Guidelines for Media Sanitization",
          "rlinks": [
            {
              "href": "https://csrc.nist.gov/pubs/sp/800/88/r2/final"
            }
          ]
        }
      ]
    }
  }
}
```

## 7. Prüfen

Prüfen Sie Ihre Datei gegen **beide** Schemata, das NIST-Schema und das Overlay. Das Overlay enthält nur die BSI-Regeln und ersetzt die NIST-Prüfung nicht.

Prüfen Sie zusätzlich die Metaschema-Regeln für OSCAL 1.2.3 und die Auflösbarkeit der Referenzen. Bei der Einreichung gelten außerdem die BSI-Kriterien für OSCAL-Artefakte.

- [ ] `profile.uuid` ist neu und unterscheidet sich von der `document-id`.
- [ ] `oscal-version` ist `1.2.3`. `last-modified` ist aktuell und in UTC mit ganzen Sekunden und `Z`. Im Zeitstempelmodus stimmt `version` damit überein.
- [ ] Für die Einreichung ist das freigegebene externe Funktionspostfach der urhebenden Organisation angegeben.
- [ ] `param-id` entspricht der tatsächlichen Parameter-ID. Control-Verweise verwenden die tatsächliche `id` oder sind nach den BSI-Kriterien für OSCAL-Artefakte als Control-Alias eindeutig auflösbar.
- [ ] Jede ausgewählte Anforderung erscheint bei eigenen Kapiteln in genau einer Gruppe.
- [ ] Jedes `#<uuid>` hat eine Ressource in `back-matter`, und jedes rlink führt zu einer vorhandenen Datei oder Adresse.
- [ ] UUIDs und `id`-Werte kommen im Dokument nur einmal vor.
- [ ] `chapters-structure` passt zu `merge`.
- [ ] Alle Namespaces stehen in [Anhang, Abschnitt 1.3](OSCAL-Felder-BSI.md#13-namespaces).

Bei der Aufnahme prüft das BSI zusätzlich die Querbezüge zu den Quellkatalogen und ob der aufgelöste Katalog zum Profil passt.

## 8. Aufnahme in die Bibliothek

Wenden Sie sich an stand-der-technik@bsi.bund.de, um Ihr Profil in die Bibliothek aufnehmen zu lassen. Das genaue Vorgehen stimmen wir dann mit Ihnen ab.

## 9. Der aufgelöste Katalog

Aus Ihrem Profil erzeugt das BSI den aufgelösten Katalog. Sie müssen ihn nicht erstellen. Er ist das Dokument, das Anwendende lesen.

Das Ergebnis liegt hier:

```text
control_layer/<Produkt>/<Name>-resolved_catalog.json
```

| Eigenschaft | Ergebnis |
|---|---|
| `catalog.uuid` | Eigene UUID, verschieden vom Profil |
| `metadata.document-ids` | Dieselbe `document-id` wie das Profil: Beide bilden eine Dokumentfamilie |
| Übrige `metadata` | Titel, Urheber, Geltungsbereich und `remarks` aus dem Profil. `last-modified` enthält die Auflösungszeit. Im Zeitstempelmodus übernimmt `version` denselben Wert. Explizite Versionen folgen ihrer jeweiligen Versionsregel. |
| Inhalt | Genau die ausgewählten Anforderungen, in der Struktur nach `merge`, mit allen Änderungen aus `modify` |
| Eigenschaften der Anforderungen | Unverändert aus dem Quellkatalog übernommen, zuzüglich Ihrer Ergänzungen |
| `id` der Anforderungen | Unverändert aus dem Quellkatalog |
| `label` der Anforderungen | Kann bei eigenen Kapiteln neu vergeben sein, z. B. `VPN.1.1` |
| `back-matter` | Ressourcen der importierten Quellen und des Profils, die im Ergebnis benötigt werden oder nach den NIST-Auflösungsregeln zu erhalten sind. Reine Importressourcen ohne weiteren Verwendungszweck dürfen entfallen. |

Verweise auf erhaltene Ressourcen müssen im aufgelösten Katalog ihr Ziel erreichen. Berücksichtigen Sie auch Referenzen in `merge.custom` und `modify` sowie die Erhaltungsregeln für mehrfach deklarierte Ressourcen. Für eine Quelle, die im Ergebnis erhalten bleiben soll, verwenden Sie einen fachlichen Verweis, etwa `rel: reference` an der belegten Anforderung. Die Ressource braucht einen gültigen Bibliothekspfad oder eine öffentlich referenzierbare URL. [NIST Profile Resolution](https://pages.nist.gov/OSCAL/learn/concepts/processing/profile-resolution/#final-operations)

## 10. Häufige Fehler

| Symptom | Ursache | Behebung |
|---|---|---|
| `merge` passt zu keiner erlaubten Form | `combine` wurde gesetzt | `combine` entfernen |
| Fehler zu `add-enhancements` oder `control` unter `merge.custom` | Eigene Verbesserung im Profil | Entfernen, siehe [Abschnitt 5](#5-verbesserungen-enhancements) |
| Namespace falsch | Alter, falsch geschriebener oder fremder `ns` an einer BSI- oder Vokabular-Eigenschaft | Wert aus [Anhang, Abschnitt 1.3](OSCAL-Felder-BSI.md#13-namespaces) verwenden |
| `scope_*` wird als OSCAL-Prop abgewiesen | `ns` fehlt | `ns` ergänzen |
| Import nicht auflösbar | Keine Ressource zur `#uuid` oder falscher relativer Pfad | `back-matter` und Pfad prüfen |
| Anforderung nicht im Quellkatalog gefunden | `label` statt `id` verwendet | `id` aus dem Katalog übernehmen |
| `oscal-version` ist veraltet | Vorlage aus dem Altbestand | `1.2.3` eintragen |

**Feldreferenz:** [Anhang: OSCAL-Felder](OSCAL-Felder-BSI.md)
